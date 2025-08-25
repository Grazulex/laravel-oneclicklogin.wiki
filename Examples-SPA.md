# Examples: Single Page Application

This example demonstrates how to integrate Laravel OneClickLogin with a Single Page Application (SPA) using Vue.js frontend and Laravel API backend.

## Project Architecture

- **Frontend**: Vue.js 3 with Composition API
- **Backend**: Laravel API with Sanctum authentication
- **Authentication**: Magic links via JSON API
- **State Management**: Pinia for authentication state

## Backend Setup

### API Routes

```php
<?php
// routes/api.php

use App\Http\Controllers\Api\AuthController;
use App\Http\Controllers\Api\MagicLinkController;

Route::prefix('auth')->group(function () {
    // Magic link authentication
    Route::post('/magic-link/request', [MagicLinkController::class, 'request']);
    Route::post('/magic-link/verify', [MagicLinkController::class, 'verify']);
    Route::get('/magic-link/status/{token}', [MagicLinkController::class, 'status']);
    
    // User authentication
    Route::post('/logout', [AuthController::class, 'logout'])->middleware('auth:sanctum');
    Route::get('/user', [AuthController::class, 'user'])->middleware('auth:sanctum');
});

// Protected routes
Route::middleware('auth:sanctum')->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
    Route::apiResource('projects', ProjectController::class);
});
```

### Magic Link API Controller

```php
<?php
// app/Http/Controllers/Api/MagicLinkController.php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use Grazulex\OneClickLogin\Facades\OneClickLogin;
use App\Models\User;
use App\Notifications\MagicLinkNotification;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Validation\ValidationException;

class MagicLinkController extends Controller
{
    public function request(Request $request)
    {
        $request->validate([
            'email' => 'required|email|max:255',
            'redirect_url' => 'nullable|url|max:255',
            'context' => 'nullable|array'
        ]);

        // Rate limiting
        $key = 'magic-link-request:' . $request->ip();
        if (RateLimiter::tooManyAttempts($key, 5)) {
            $seconds = RateLimiter::availableIn($key);
            throw ValidationException::withMessages([
                'email' => ["Too many magic link requests. Try again in {$seconds} seconds."]
            ]);
        }

        RateLimiter::hit($key, 300); // 5 minutes

        $user = User::where('email', $request->email)->first();
        
        if (!$user) {
            // For security, don't reveal if user exists
            return response()->json([
                'message' => 'If a user with this email exists, a magic link has been sent.',
                'expires_in' => 900 // 15 minutes
            ]);
        }

        $redirectUrl = $request->input('redirect_url', config('app.frontend_url') . '/dashboard');
        
        $link = OneClickLogin::for($user->email)
            ->redirectTo($redirectUrl)
            ->expiresInMinutes(15)
            ->withMeta([
                'source' => 'spa',
                'user_agent' => $request->userAgent(),
                'ip_address' => $request->ip(),
                'requested_at' => now()->toISOString()
            ])
            ->withContext([
                'spa_auth' => true,
                'return_token' => true,
                ...$request->input('context', [])
            ])
            ->generate();

        // Send notification
        $user->notify(new MagicLinkNotification($link));

        return response()->json([
            'message' => 'Magic link sent successfully',
            'expires_in' => $link->expires_at->diffInSeconds(now()),
            'token_preview' => substr($link->token, 0, 8) . '...', // For debugging
        ]);
    }

    public function verify(Request $request)
    {
        $request->validate([
            'token' => 'required|string|size:64'
        ]);

        $consumer = OneClickLogin::consume($request->token);

        if (!$consumer->isValid()) {
            return response()->json([
                'error' => 'Invalid or expired magic link',
                'code' => 'INVALID_TOKEN'
            ], 400);
        }

        if (!$consumer->canUse()) {
            return response()->json([
                'error' => 'Magic link has already been used',
                'code' => 'TOKEN_ALREADY_USED'
            ], 400);
        }

        $link = $consumer->consume();
        $user = User::where('email', $link->email)->first();

        if (!$user) {
            return response()->json([
                'error' => 'User not found',
                'code' => 'USER_NOT_FOUND'
            ], 404);
        }

        // Create Sanctum token
        $token = $user->createToken('spa-auth', ['*'])->plainTextToken;
        
        // Update user login timestamp
        $user->update(['last_login_at' => now()]);

        return response()->json([
            'message' => 'Authentication successful',
            'token' => $token,
            'user' => [
                'id' => $user->id,
                'name' => $user->name,
                'email' => $user->email,
                'avatar' => $user->avatar,
                'created_at' => $user->created_at,
            ],
            'redirect_url' => $link->redirect_url,
            'context' => $link->context,
            'expires_at' => $user->tokens()->latest()->first()->expires_at ?? null
        ]);
    }

    public function status(Request $request, string $token)
    {
        $consumer = OneClickLogin::consume($token);
        $link = $consumer->getLink();

        if (!$link) {
            return response()->json([
                'valid' => false,
                'error' => 'Token not found',
                'code' => 'TOKEN_NOT_FOUND'
            ], 404);
        }

        return response()->json([
            'valid' => $consumer->isValid(),
            'can_use' => $consumer->canUse(),
            'expired' => $consumer->isExpired(),
            'used_at' => $link->used_at,
            'expires_at' => $link->expires_at,
            'remaining_uses' => $consumer->getRemainingUses(),
            'context' => $link->context,
        ]);
    }
}
```

### Auth Controller

```php
<?php
// app/Http/Controllers/Api/AuthController.php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;

class AuthController extends Controller
{
    public function user(Request $request)
    {
        $user = $request->user();
        
        return response()->json([
            'user' => [
                'id' => $user->id,
                'name' => $user->name,
                'email' => $user->email,
                'avatar' => $user->avatar,
                'email_verified_at' => $user->email_verified_at,
                'created_at' => $user->created_at,
                'last_login_at' => $user->last_login_at,
            ],
            'permissions' => $user->getAllPermissions()->pluck('name'),
            'roles' => $user->getRoleNames(),
        ]);
    }

    public function logout(Request $request)
    {
        $request->user()->currentAccessToken()->delete();

        return response()->json([
            'message' => 'Logged out successfully'
        ]);
    }
}
```

### Magic Link Notification

```php
<?php
// app/Notifications/MagicLinkNotification.php

namespace App\Notifications;

use Illuminate\Notifications\Notification;
use Illuminate\Notifications\Messages\MailMessage;
use Grazulex\OneClickLogin\Models\MagicLink;

class MagicLinkNotification extends Notification
{
    public function __construct(
        public MagicLink $magicLink
    ) {}

    public function via($notifiable)
    {
        return ['mail'];
    }

    public function toMail($notifiable)
    {
        $appName = config('app.name');
        $frontendUrl = config('app.frontend_url');
        $magicUrl = "{$frontendUrl}/auth/magic-link?token={$this->magicLink->token}";

        return (new MailMessage)
            ->subject("Your {$appName} Login Link")
            ->greeting("Hello {$notifiable->name}!")
            ->line('You requested a magic link to sign in to your account.')
            ->action('Sign In Now', $magicUrl)
            ->line('This link will expire in 15 minutes and can only be used once.')
            ->line('If you did not request this link, please ignore this email.')
            ->salutation("Best regards,\nThe {$appName} Team");
    }
}
```

## Frontend Setup (Vue.js)

### Authentication Store (Pinia)

```typescript
// stores/auth.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import axios from 'axios'

interface User {
  id: number
  name: string
  email: string
  avatar?: string
  created_at: string
  last_login_at?: string
}

interface MagicLinkResponse {
  message: string
  expires_in: number
  token_preview?: string
}

interface VerifyResponse {
  message: string
  token: string
  user: User
  redirect_url: string
  context?: Record<string, any>
}

export const useAuthStore = defineStore('auth', () => {
  const user = ref<User | null>(null)
  const token = ref<string | null>(localStorage.getItem('auth_token'))
  const loading = ref(false)
  const magicLinkSent = ref(false)
  const magicLinkExpiry = ref<Date | null>(null)

  const isAuthenticated = computed(() => !!user.value && !!token.value)
  const timeUntilExpiry = computed(() => {
    if (!magicLinkExpiry.value) return null
    const now = new Date()
    const diff = magicLinkExpiry.value.getTime() - now.getTime()
    return diff > 0 ? Math.ceil(diff / 1000) : 0
  })

  // Set auth token and configure axios
  const setToken = (newToken: string) => {
    token.value = newToken
    localStorage.setItem('auth_token', newToken)
    axios.defaults.headers.common['Authorization'] = `Bearer ${newToken}`
  }

  // Clear auth data
  const clearAuth = () => {
    user.value = null
    token.value = null
    localStorage.removeItem('auth_token')
    delete axios.defaults.headers.common['Authorization']
  }

  // Initialize auth from stored token
  const initAuth = async () => {
    if (token.value) {
      setToken(token.value)
      try {
        await fetchUser()
      } catch (error) {
        console.error('Failed to fetch user:', error)
        clearAuth()
      }
    }
  }

  // Fetch current user
  const fetchUser = async () => {
    try {
      const response = await axios.get('/api/auth/user')
      user.value = response.data.user
    } catch (error) {
      console.error('Failed to fetch user:', error)
      throw error
    }
  }

  // Request magic link
  const requestMagicLink = async (
    email: string, 
    redirectUrl?: string,
    context?: Record<string, any>
  ): Promise<MagicLinkResponse> => {
    loading.value = true
    magicLinkSent.value = false
    
    try {
      const response = await axios.post('/api/auth/magic-link/request', {
        email,
        redirect_url: redirectUrl,
        context
      })
      
      magicLinkSent.value = true
      magicLinkExpiry.value = new Date(Date.now() + response.data.expires_in * 1000)
      
      return response.data
    } catch (error: any) {
      console.error('Failed to request magic link:', error)
      throw error.response?.data || error
    } finally {
      loading.value = false
    }
  }

  // Verify magic link token
  const verifyMagicLink = async (token: string): Promise<VerifyResponse> => {
    loading.value = true
    
    try {
      const response = await axios.post('/api/auth/magic-link/verify', { token })
      
      setToken(response.data.token)
      user.value = response.data.user
      magicLinkSent.value = false
      magicLinkExpiry.value = null
      
      return response.data
    } catch (error: any) {
      console.error('Failed to verify magic link:', error)
      throw error.response?.data || error
    } finally {
      loading.value = false
    }
  }

  // Check magic link status
  const checkMagicLinkStatus = async (token: string) => {
    try {
      const response = await axios.get(`/api/auth/magic-link/status/${token}`)
      return response.data
    } catch (error: any) {
      console.error('Failed to check magic link status:', error)
      throw error.response?.data || error
    }
  }

  // Logout
  const logout = async () => {
    loading.value = true
    
    try {
      await axios.post('/api/auth/logout')
    } catch (error) {
      console.error('Logout error:', error)
    } finally {
      clearAuth()
      loading.value = false
    }
  }

  return {
    // State
    user: readonly(user),
    token: readonly(token),
    loading: readonly(loading),
    magicLinkSent: readonly(magicLinkSent),
    magicLinkExpiry: readonly(magicLinkExpiry),
    
    // Getters
    isAuthenticated,
    timeUntilExpiry,
    
    // Actions
    initAuth,
    fetchUser,
    requestMagicLink,
    verifyMagicLink,
    checkMagicLinkStatus,
    logout,
    clearAuth
  }
})
```

### Login Component

```vue
<!-- components/AuthLogin.vue -->
<template>
  <div class="max-w-md mx-auto bg-white rounded-lg shadow-md p-6">
    <h2 class="text-2xl font-bold text-center mb-6">Sign In</h2>
    
    <!-- Magic Link Request Form -->
    <form v-if="!authStore.magicLinkSent" @submit.prevent="handleSubmit" class="space-y-4">
      <div>
        <label for="email" class="block text-sm font-medium text-gray-700 mb-1">
          Email Address
        </label>
        <input
          id="email"
          v-model="form.email"
          type="email"
          required
          class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          :disabled="authStore.loading"
          placeholder="Enter your email"
        />
      </div>
      
      <div>
        <label for="redirectUrl" class="block text-sm font-medium text-gray-700 mb-1">
          Redirect After Login (Optional)
        </label>
        <input
          id="redirectUrl"
          v-model="form.redirectUrl"
          type="text"
          class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          :disabled="authStore.loading"
          placeholder="/dashboard"
        />
      </div>
      
      <button
        type="submit"
        :disabled="authStore.loading || !form.email"
        class="w-full bg-blue-600 text-white py-2 px-4 rounded-md hover:bg-blue-700 disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center"
      >
        <svg v-if="authStore.loading" class="animate-spin -ml-1 mr-3 h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
          <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
          <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
        </svg>
        {{ authStore.loading ? 'Sending...' : 'Send Magic Link' }}
      </button>
    </form>
    
    <!-- Magic Link Sent Confirmation -->
    <div v-else class="text-center space-y-4">
      <div class="bg-green-100 border border-green-400 text-green-700 px-4 py-3 rounded">
        <h3 class="font-medium">Magic Link Sent! ✨</h3>
        <p class="text-sm mt-1">Check your email and click the link to sign in.</p>
      </div>
      
      <div v-if="authStore.timeUntilExpiry" class="text-sm text-gray-600">
        Link expires in: {{ formatTime(authStore.timeUntilExpiry) }}
      </div>
      
      <button
        @click="reset"
        class="text-blue-600 hover:text-blue-800 text-sm underline"
      >
        Send to a different email
      </button>
    </div>
    
    <!-- Error Display -->
    <div v-if="error" class="mt-4 bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded">
      {{ error }}
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, onUnmounted } from 'vue'
import { useAuthStore } from '@/stores/auth'

const authStore = useAuthStore()

const form = reactive({
  email: '',
  redirectUrl: ''
})

const error = ref('')
const timer = ref<NodeJS.Timeout | null>(null)

const handleSubmit = async () => {
  error.value = ''
  
  try {
    await authStore.requestMagicLink(
      form.email,
      form.redirectUrl || undefined,
      {
        source: 'login_form',
        timestamp: new Date().toISOString()
      }
    )
    
    // Start countdown timer
    startCountdown()
  } catch (err: any) {
    error.value = err.message || 'Failed to send magic link'
  }
}

const reset = () => {
  authStore.magicLinkSent = false
  authStore.magicLinkExpiry = null
  form.email = ''
  form.redirectUrl = ''
  error.value = ''
  
  if (timer.value) {
    clearInterval(timer.value)
    timer.value = null
  }
}

const startCountdown = () => {
  timer.value = setInterval(() => {
    if (!authStore.timeUntilExpiry || authStore.timeUntilExpiry <= 0) {
      if (timer.value) {
        clearInterval(timer.value)
        timer.value = null
      }
      // Optionally reset the form when expired
      // reset()
    }
  }, 1000)
}

const formatTime = (seconds: number): string => {
  const mins = Math.floor(seconds / 60)
  const secs = seconds % 60
  return `${mins}:${secs.toString().padStart(2, '0')}`
}

onUnmounted(() => {
  if (timer.value) {
    clearInterval(timer.value)
  }
})
</script>
```

### Magic Link Handler Component

```vue
<!-- components/MagicLinkHandler.vue -->
<template>
  <div class="max-w-md mx-auto bg-white rounded-lg shadow-md p-6">
    <div class="text-center">
      <!-- Loading State -->
      <div v-if="loading" class="space-y-4">
        <div class="animate-spin mx-auto h-12 w-12 border-4 border-blue-500 border-t-transparent rounded-full"></div>
        <h2 class="text-xl font-semibold">Verifying your magic link...</h2>
        <p class="text-gray-600">Please wait while we sign you in.</p>
      </div>
      
      <!-- Success State -->
      <div v-else-if="success" class="space-y-4">
        <div class="text-green-500 mx-auto h-12 w-12">✓</div>
        <h2 class="text-xl font-semibold text-green-600">Welcome back!</h2>
        <p class="text-gray-600">You've been successfully signed in.</p>
        <div v-if="redirecting" class="text-sm text-gray-500">
          Redirecting in {{ countdown }} seconds...
        </div>
      </div>
      
      <!-- Error State -->
      <div v-else-if="error" class="space-y-4">
        <div class="text-red-500 mx-auto h-12 w-12">✗</div>
        <h2 class="text-xl font-semibold text-red-600">Authentication Failed</h2>
        <p class="text-gray-600">{{ error }}</p>
        <button
          @click="$router.push('/login')"
          class="bg-blue-600 text-white py-2 px-4 rounded-md hover:bg-blue-700"
        >
          Back to Login
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth'

const route = useRoute()
const router = useRouter()
const authStore = useAuthStore()

const loading = ref(true)
const success = ref(false)
const error = ref('')
const redirecting = ref(false)
const countdown = ref(3)

onMounted(async () => {
  const token = route.query.token as string
  
  if (!token) {
    error.value = 'No authentication token provided'
    loading.value = false
    return
  }
  
  try {
    // First check the token status
    const status = await authStore.checkMagicLinkStatus(token)
    
    if (!status.valid) {
      throw new Error(status.error || 'Invalid magic link')
    }
    
    if (!status.can_use) {
      throw new Error('This magic link has already been used')
    }
    
    // Verify and authenticate
    const response = await authStore.verifyMagicLink(token)
    
    loading.value = false
    success.value = true
    
    // Start redirect countdown
    redirecting.value = true
    const redirectUrl = response.redirect_url || '/dashboard'
    
    const timer = setInterval(() => {
      countdown.value--
      if (countdown.value <= 0) {
        clearInterval(timer)
        router.push(redirectUrl)
      }
    }, 1000)
    
  } catch (err: any) {
    loading.value = false
    error.value = err.error || err.message || 'Authentication failed'
    
    // Log error for debugging
    console.error('Magic link verification failed:', err)
  }
})
</script>
```

### Router Setup

```typescript
// router/index.ts
import { createRouter, createWebHistory } from 'vue-router'
import { useAuthStore } from '@/stores/auth'

const routes = [
  {
    path: '/',
    redirect: '/dashboard'
  },
  {
    path: '/login',
    name: 'Login',
    component: () => import('@/views/Login.vue'),
    meta: { requiresGuest: true }
  },
  {
    path: '/auth/magic-link',
    name: 'MagicLinkHandler',
    component: () => import('@/views/MagicLinkHandler.vue'),
    meta: { requiresGuest: true }
  },
  {
    path: '/dashboard',
    name: 'Dashboard',
    component: () => import('@/views/Dashboard.vue'),
    meta: { requiresAuth: true }
  }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

router.beforeEach(async (to) => {
  const authStore = useAuthStore()
  
  // Initialize auth if not already done
  if (!authStore.isAuthenticated && authStore.token) {
    try {
      await authStore.initAuth()
    } catch {
      authStore.clearAuth()
    }
  }
  
  // Check authentication requirements
  if (to.meta.requiresAuth && !authStore.isAuthenticated) {
    return { name: 'Login' }
  }
  
  if (to.meta.requiresGuest && authStore.isAuthenticated) {
    return { name: 'Dashboard' }
  }
})

export default router
```

### Axios Configuration

```typescript
// plugins/axios.ts
import axios from 'axios'
import { useAuthStore } from '@/stores/auth'

// Set base URL
axios.defaults.baseURL = import.meta.env.VITE_API_URL || 'http://localhost:8000'

// Request interceptor to add auth token
axios.interceptors.request.use((config) => {
  const authStore = useAuthStore()
  
  if (authStore.token) {
    config.headers.Authorization = `Bearer ${authStore.token}`
  }
  
  return config
})

// Response interceptor to handle auth errors
axios.interceptors.response.use(
  (response) => response,
  (error) => {
    const authStore = useAuthStore()
    
    if (error.response?.status === 401 && authStore.isAuthenticated) {
      // Token expired or invalid
      authStore.clearAuth()
      window.location.href = '/login'
    }
    
    return Promise.reject(error)
  }
)

export default axios
```

### App Component

```vue
<!-- App.vue -->
<template>
  <div id="app">
    <nav v-if="authStore.isAuthenticated" class="bg-white shadow-sm border-b">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between h-16">
          <div class="flex items-center">
            <h1 class="text-xl font-semibold">My App</h1>
          </div>
          
          <div class="flex items-center space-x-4">
            <span class="text-gray-700">{{ authStore.user?.name }}</span>
            <button
              @click="handleLogout"
              class="text-red-600 hover:text-red-800"
            >
              Logout
            </button>
          </div>
        </div>
      </div>
    </nav>
    
    <main class="min-h-screen bg-gray-50">
      <router-view />
    </main>
  </div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'
import { useAuthStore } from '@/stores/auth'

const authStore = useAuthStore()

onMounted(async () => {
  await authStore.initAuth()
})

const handleLogout = async () => {
  await authStore.logout()
}
</script>
```

This SPA example demonstrates:

1. **Complete API integration** with Laravel backend
2. **Reactive state management** using Pinia
3. **Token-based authentication** with Sanctum
4. **Magic link request/verification flow**
5. **Real-time status checking** of magic links
6. **Error handling** and user feedback
7. **Route protection** based on authentication state
8. **Automatic token refresh** and error handling

The setup provides a modern, secure, and user-friendly authentication experience for SPAs while maintaining the simplicity of magic links.

---

💡 **Quick Links**: [Home](Home) | [Installation](Installation) | [Quick Start](Quick-Start) | [API Reference](API-Reference) | [Examples](Examples-SPA) | [FAQ](FAQ)

🔗 **Version**: v1.0.x | **License**: [MIT](https://github.com/Grazulex/laravel-oneclicklogin/blob/main/LICENSE) | **Maintained by**: [Grazulex](https://github.com/Grazulex)
