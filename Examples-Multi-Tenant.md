# Examples: Multi-Tenant Application

This example shows how to implement Laravel OneClickLogin in a multi-tenant SaaS application where users belong to different organizations and need tenant-aware authentication.

## Project Architecture

- **Multi-tenancy**: Organization-based with subdomain routing
- **User Types**: Owners, Admins, Members, Guests
- **Authentication**: Tenant-aware magic links
- **Database**: Single database with tenant isolation

## Database Setup

### Models

```php
<?php
// app/Models/Organization.php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class Organization extends Model
{
    protected $fillable = [
        'name',
        'slug',
        'domain',
        'subscription_plan',
        'is_active',
        'settings'
    ];

    protected $casts = [
        'settings' => 'array',
        'is_active' => 'boolean'
    ];

    public function users(): BelongsToMany
    {
        return $this->belongsToMany(User::class, 'organization_users')
                    ->withPivot(['role', 'status', 'invited_at', 'joined_at'])
                    ->withTimestamps();
    }

    public function invitations(): HasMany
    {
        return $this->hasMany(Invitation::class);
    }

    public function scopeByDomain($query, string $domain)
    {
        return $query->where('domain', $domain)
                     ->orWhere('slug', $domain);
    }
}
```

```php
<?php
// app/Models/User.php
namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class User extends Authenticatable
{
    protected $fillable = [
        'name',
        'email',
        'email_verified_at',
        'password',
        'avatar',
        'last_login_at'
    ];

    protected $casts = [
        'email_verified_at' => 'datetime',
        'last_login_at' => 'datetime'
    ];

    public function organizations(): BelongsToMany
    {
        return $this->belongsToMany(Organization::class, 'organization_users')
                    ->withPivot(['role', 'status', 'invited_at', 'joined_at'])
                    ->withTimestamps();
    }

    public function currentOrganization()
    {
        return session('current_organization_id') 
            ? $this->organizations()->find(session('current_organization_id'))
            : $this->organizations()->first();
    }

    public function roleInOrganization(Organization $organization): ?string
    {
        $membership = $this->organizations()
                          ->where('organization_id', $organization->id)
                          ->first();
        
        return $membership?->pivot?->role;
    }

    public function hasRoleInOrganization(Organization $organization, string $role): bool
    {
        return $this->roleInOrganization($organization) === $role;
    }
}
```

```php
<?php
// app/Models/Invitation.php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Invitation extends Model
{
    protected $fillable = [
        'organization_id',
        'email',
        'role',
        'invited_by',
        'magic_link_token',
        'accepted_at',
        'expires_at'
    ];

    protected $casts = [
        'accepted_at' => 'datetime',
        'expires_at' => 'datetime'
    ];

    public function organization(): BelongsTo
    {
        return $this->belongsTo(Organization::class);
    }

    public function inviter(): BelongsTo
    {
        return $this->belongsTo(User::class, 'invited_by');
    }
}
```

### Migration Files

```php
<?php
// database/migrations/create_organizations_table.php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up()
    {
        Schema::create('organizations', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('slug')->unique();
            $table->string('domain')->unique()->nullable();
            $table->enum('subscription_plan', ['free', 'pro', 'enterprise'])->default('free');
            $table->boolean('is_active')->default(true);
            $table->json('settings')->nullable();
            $table->timestamps();

            $table->index(['domain', 'is_active']);
        });
    }

    public function down()
    {
        Schema::dropIfExists('organizations');
    }
};
```

```php
<?php
// database/migrations/create_organization_users_table.php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up()
    {
        Schema::create('organization_users', function (Blueprint $table) {
            $table->id();
            $table->foreignId('organization_id')->constrained()->onDelete('cascade');
            $table->foreignId('user_id')->constrained()->onDelete('cascade');
            $table->enum('role', ['owner', 'admin', 'member', 'guest'])->default('member');
            $table->enum('status', ['active', 'pending', 'suspended'])->default('pending');
            $table->timestamp('invited_at')->nullable();
            $table->timestamp('joined_at')->nullable();
            $table->timestamps();

            $table->unique(['organization_id', 'user_id']);
            $table->index(['user_id', 'status']);
        });
    }

    public function down()
    {
        Schema::dropIfExists('organization_users');
    }
};
```

## Tenant Resolution Middleware

```php
<?php
// app/Http/Middleware/ResolveTenant.php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use App\Models\Organization;

class ResolveTenant
{
    public function handle(Request $request, Closure $next)
    {
        $domain = $this->extractDomain($request);
        
        if (!$domain) {
            return redirect()->to(config('app.main_domain'));
        }

        $organization = Organization::byDomain($domain)
                                  ->where('is_active', true)
                                  ->first();

        if (!$organization) {
            abort(404, 'Organization not found');
        }

        // Store organization in application context
        app()->instance('tenant', $organization);
        config(['app.current_tenant' => $organization]);
        
        // Set organization in session for authenticated users
        if (auth()->check()) {
            session(['current_organization_id' => $organization->id]);
        }

        return $next($request);
    }

    private function extractDomain(Request $request): ?string
    {
        $host = $request->getHost();
        $mainDomain = parse_url(config('app.main_domain'), PHP_URL_HOST);

        // Handle subdomain routing (e.g., acme.app.com)
        if (str_ends_with($host, '.' . $mainDomain)) {
            return str_replace('.' . $mainDomain, '', $host);
        }

        // Handle custom domain routing
        if ($host !== $mainDomain) {
            return $host;
        }

        return null;
    }
}
```

## Multi-Tenant Magic Link Service

```php
<?php
// app/Services/TenantMagicLinkService.php
namespace App\Services;

use App\Models\Organization;
use App\Models\User;
use App\Models\Invitation;
use Grazulex\OneClickLogin\Facades\OneClickLogin;
use Illuminate\Support\Str;

class TenantMagicLinkService
{
    public function generateLoginLink(
        string $email,
        Organization $organization,
        array $options = []
    ) {
        $user = User::where('email', $email)->first();
        
        if (!$user) {
            throw new \Exception('User not found');
        }

        // Check if user belongs to organization
        $membership = $user->organizations()
                          ->where('organization_id', $organization->id)
                          ->first();

        if (!$membership) {
            throw new \Exception('User is not a member of this organization');
        }

        if ($membership->pivot->status !== 'active') {
            throw new \Exception('User membership is not active');
        }

        $role = $membership->pivot->role;
        $redirectUrl = $this->determineRedirectUrl($role, $options['redirect'] ?? null);

        return OneClickLogin::for($email)
            ->redirectTo($redirectUrl)
            ->expiresInMinutes($options['expires_in'] ?? 30)
            ->withMeta([
                'type' => 'tenant_login',
                'organization_id' => $organization->id,
                'organization_name' => $organization->name,
                'user_role' => $role,
                'login_source' => $options['source'] ?? 'direct'
            ])
            ->withContext([
                'tenant_id' => $organization->id,
                'tenant_domain' => $organization->domain ?? $organization->slug,
                'user_role' => $role,
                'requires_onboarding' => $options['requires_onboarding'] ?? false
            ])
            ->generate();
    }

    public function generateInvitationLink(
        string $email,
        Organization $organization,
        string $role,
        User $inviter,
        array $options = []
    ) {
        // Check if user already exists
        $existingUser = User::where('email', $email)->first();
        
        if ($existingUser) {
            // Check if already member of organization
            $membership = $existingUser->organizations()
                                     ->where('organization_id', $organization->id)
                                     ->first();
            
            if ($membership) {
                throw new \Exception('User is already a member of this organization');
            }
        }

        // Create invitation record
        $invitation = Invitation::create([
            'organization_id' => $organization->id,
            'email' => $email,
            'role' => $role,
            'invited_by' => $inviter->id,
            'expires_at' => now()->addDays(7),
            'magic_link_token' => Str::random(64)
        ]);

        $redirectUrl = $existingUser 
            ? $this->determineRedirectUrl($role)
            : '/onboarding/welcome';

        return OneClickLogin::for($email)
            ->redirectTo($redirectUrl)
            ->expiresInDays(7)
            ->maxUses($existingUser ? 1 : 3) // Allow multiple attempts for new users
            ->withMeta([
                'type' => 'tenant_invitation',
                'organization_id' => $organization->id,
                'organization_name' => $organization->name,
                'invitation_id' => $invitation->id,
                'invited_role' => $role,
                'inviter_name' => $inviter->name,
                'is_new_user' => !$existingUser
            ])
            ->withContext([
                'tenant_id' => $organization->id,
                'tenant_domain' => $organization->domain ?? $organization->slug,
                'invitation_id' => $invitation->id,
                'invited_role' => $role,
                'requires_signup' => !$existingUser,
                'requires_onboarding' => true
            ])
            ->generate();
    }

    public function generateOwnerSetupLink(Organization $organization, string $ownerEmail)
    {
        return OneClickLogin::for($ownerEmail)
            ->redirectTo('/setup/organization')
            ->expiresInHours(24)
            ->maxUses(5) // Allow multiple attempts during setup
            ->withMeta([
                'type' => 'owner_setup',
                'organization_id' => $organization->id,
                'organization_name' => $organization->name,
                'setup_stage' => 'initial'
            ])
            ->withContext([
                'tenant_id' => $organization->id,
                'tenant_domain' => $organization->domain ?? $organization->slug,
                'is_owner_setup' => true,
                'requires_organization_setup' => true
            ])
            ->generate();
    }

    private function determineRedirectUrl(string $role, ?string $customRedirect = null): string
    {
        if ($customRedirect) {
            return $customRedirect;
        }

        return match ($role) {
            'owner' => '/dashboard/owner',
            'admin' => '/dashboard/admin',
            'member' => '/dashboard',
            'guest' => '/dashboard/guest',
            default => '/dashboard'
        };
    }
}
```

## Controllers

### Tenant Authentication Controller

```php
<?php
// app/Http/Controllers/TenantAuthController.php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Services\TenantMagicLinkService;
use App\Models\Organization;
use App\Mail\TenantLoginMail;
use Illuminate\Support\Facades\Mail;

class TenantAuthController extends Controller
{
    public function __construct(
        private TenantMagicLinkService $magicLinkService
    ) {}

    public function showLoginForm()
    {
        $organization = app('tenant');
        
        return view('tenant.auth.login', compact('organization'));
    }

    public function sendMagicLink(Request $request)
    {
        $request->validate([
            'email' => 'required|email'
        ]);

        $organization = app('tenant');

        try {
            $link = $this->magicLinkService->generateLoginLink(
                $request->email,
                $organization,
                [
                    'source' => 'login_form',
                    'expires_in' => 15
                ]
            );

            Mail::to($request->email)->send(new TenantLoginMail($link, $organization));

            return back()->with('success', 'Magic link sent! Check your email.');

        } catch (\Exception $e) {
            return back()->withErrors(['email' => $e->getMessage()]);
        }
    }
}
```

### Invitation Controller

```php
<?php
// app/Http/Controllers/InvitationController.php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Organization;
use App\Models\Invitation;
use App\Services\TenantMagicLinkService;
use App\Mail\TenantInvitationMail;
use Illuminate\Support\Facades\Mail;

class InvitationController extends Controller
{
    public function __construct(
        private TenantMagicLinkService $magicLinkService
    ) {}

    public function store(Request $request)
    {
        $request->validate([
            'email' => 'required|email',
            'role' => 'required|in:admin,member,guest'
        ]);

        $organization = app('tenant');
        $inviter = auth()->user();

        // Check permissions
        if (!$inviter->hasRoleInOrganization($organization, 'owner') && 
            !$inviter->hasRoleInOrganization($organization, 'admin')) {
            abort(403, 'Insufficient permissions to invite users');
        }

        try {
            $link = $this->magicLinkService->generateInvitationLink(
                $request->email,
                $organization,
                $request->role,
                $inviter
            );

            Mail::to($request->email)->send(new TenantInvitationMail($link, $organization, $inviter));

            return response()->json([
                'message' => 'Invitation sent successfully',
                'expires_at' => $link->expires_at
            ]);

        } catch (\Exception $e) {
            return response()->json([
                'error' => $e->getMessage()
            ], 400);
        }
    }

    public function accept(Request $request, string $token)
    {
        $invitation = Invitation::where('magic_link_token', $token)
                               ->where('expires_at', '>', now())
                               ->whereNull('accepted_at')
                               ->firstOrFail();

        // Handle the invitation acceptance logic here
        // This will be called by the magic link consumption event
        
        return view('tenant.invitation.accept', compact('invitation'));
    }
}
```

## Event Listeners

### Tenant Authentication Handler

```php
<?php
// app/Listeners/HandleTenantMagicLinkAuth.php
namespace App\Listeners;

use Grazulex\OneClickLogin\Events\MagicLinkConsumed;
use App\Models\User;
use App\Models\Organization;
use App\Models\Invitation;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\DB;

class HandleTenantMagicLinkAuth
{
    public function handle(MagicLinkConsumed $event)
    {
        $link = $event->link;
        $meta = $link->meta ?? [];
        $context = $link->context ?? [];

        // Only handle tenant-related magic links
        if (!isset($meta['type']) || !str_starts_with($meta['type'], 'tenant_')) {
            return;
        }

        $organization = Organization::find($context['tenant_id']);
        if (!$organization) {
            throw new \Exception('Organization not found');
        }

        // Set current tenant context
        app()->instance('tenant', $organization);
        config(['app.current_tenant' => $organization]);

        $user = User::where('email', $link->email)->first();

        switch ($meta['type']) {
            case 'tenant_login':
                $this->handleTenantLogin($user, $organization, $link);
                break;
                
            case 'tenant_invitation':
                $this->handleTenantInvitation($user, $organization, $link);
                break;
                
            case 'owner_setup':
                $this->handleOwnerSetup($user, $organization, $link);
                break;
        }
    }

    private function handleTenantLogin(User $user, Organization $organization, $link)
    {
        // Verify user membership
        $membership = $user->organizations()
                          ->where('organization_id', $organization->id)
                          ->where('status', 'active')
                          ->first();

        if (!$membership) {
            throw new \Exception('Invalid user membership');
        }

        Auth::login($user);
        session(['current_organization_id' => $organization->id]);
        
        // Update last login
        $user->update(['last_login_at' => now()]);
        
        // Log tenant login
        \Log::info('Tenant login successful', [
            'user_id' => $user->id,
            'organization_id' => $organization->id,
            'role' => $membership->pivot->role
        ]);
    }

    private function handleTenantInvitation(?User $user, Organization $organization, $link)
    {
        $invitationId = $link->context['invitation_id'];
        $invitation = Invitation::find($invitationId);

        if (!$invitation || $invitation->accepted_at) {
            throw new \Exception('Invalid or already accepted invitation');
        }

        DB::transaction(function () use ($user, $organization, $invitation, $link) {
            // Create user if doesn't exist
            if (!$user) {
                $user = User::create([
                    'email' => $link->email,
                    'name' => '', // Will be filled during onboarding
                    'email_verified_at' => now()
                ]);
            }

            // Add user to organization
            $user->organizations()->attach($organization->id, [
                'role' => $invitation->role,
                'status' => 'active',
                'invited_at' => $invitation->created_at,
                'joined_at' => now()
            ]);

            // Mark invitation as accepted
            $invitation->update(['accepted_at' => now()]);

            Auth::login($user);
            session(['current_organization_id' => $organization->id]);
            
            // Set onboarding flags
            if ($link->context['requires_onboarding']) {
                session(['requires_onboarding' => true]);
                session(['invited_role' => $invitation->role]);
            }
        });

        \Log::info('Tenant invitation accepted', [
            'user_id' => $user->id,
            'organization_id' => $organization->id,
            'invitation_id' => $invitation->id,
            'role' => $invitation->role
        ]);
    }

    private function handleOwnerSetup(?User $user, Organization $organization, $link)
    {
        if (!$user) {
            // Create owner user
            $user = User::create([
                'email' => $link->email,
                'name' => '',
                'email_verified_at' => now()
            ]);

            // Attach as owner
            $user->organizations()->attach($organization->id, [
                'role' => 'owner',
                'status' => 'active',
                'joined_at' => now()
            ]);
        }

        Auth::login($user);
        session(['current_organization_id' => $organization->id]);
        session(['requires_organization_setup' => true]);

        \Log::info('Owner setup initiated', [
            'user_id' => $user->id,
            'organization_id' => $organization->id
        ]);
    }
}
```

## Email Templates

### Tenant Login Email

```php
<?php
// app/Mail/TenantLoginMail.php
namespace App\Mail;

use Illuminate\Mail\Mailable;
use Grazulex\OneClickLogin\Models\MagicLink;
use App\Models\Organization;

class TenantLoginMail extends Mailable
{
    public function __construct(
        public MagicLink $magicLink,
        public Organization $organization
    ) {}

    public function build()
    {
        $tenantUrl = $this->organization->domain 
            ? "https://{$this->organization->domain}" 
            : "https://{$this->organization->slug}." . config('app.domain');

        return $this->subject("Sign in to {$this->organization->name}")
                    ->view('emails.tenant.login')
                    ->with([
                        'magicUrl' => $this->magicLink->getUrl(),
                        'organizationName' => $this->organization->name,
                        'tenantUrl' => $tenantUrl,
                        'userRole' => $this->magicLink->meta['user_role'] ?? 'member',
                        'expiresAt' => $this->magicLink->expires_at
                    ]);
    }
}
```

### Tenant Invitation Email

```php
<?php
// app/Mail/TenantInvitationMail.php
namespace App\Mail;

use Illuminate\Mail\Mailable;
use Grazulex\OneClickLogin\Models\MagicLink;
use App\Models\Organization;
use App\Models\User;

class TenantInvitationMail extends Mailable
{
    public function __construct(
        public MagicLink $magicLink,
        public Organization $organization,
        public User $inviter
    ) {}

    public function build()
    {
        $isNewUser = $this->magicLink->meta['is_new_user'] ?? false;
        $role = $this->magicLink->meta['invited_role'] ?? 'member';

        return $this->subject("You're invited to join {$this->organization->name}")
                    ->view('emails.tenant.invitation')
                    ->with([
                        'magicUrl' => $this->magicLink->getUrl(),
                        'organizationName' => $this->organization->name,
                        'inviterName' => $this->inviter->name,
                        'role' => $role,
                        'isNewUser' => $isNewUser,
                        'expiresAt' => $this->magicLink->expires_at
                    ]);
    }
}
```

## Views

### Tenant Login Form

```blade
{{-- resources/views/tenant/auth/login.blade.php --}}
@extends('layouts.tenant')

@section('content')
<div class="min-h-screen flex items-center justify-center bg-gray-50 py-12 px-4 sm:px-6 lg:px-8">
    <div class="max-w-md w-full space-y-8">
        <div>
            <div class="mx-auto h-12 w-12 bg-blue-600 rounded-lg flex items-center justify-center">
                <span class="text-white font-bold text-xl">{{ substr($organization->name, 0, 1) }}</span>
            </div>
            <h2 class="mt-6 text-center text-3xl font-extrabold text-gray-900">
                Sign in to {{ $organization->name }}
            </h2>
            <p class="mt-2 text-center text-sm text-gray-600">
                Enter your email to receive a secure sign-in link
            </p>
        </div>

        @if(session('success'))
            <div class="bg-green-100 border border-green-400 text-green-700 px-4 py-3 rounded">
                {{ session('success') }}
            </div>
        @endif

        @if($errors->any())
            <div class="bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded">
                {{ $errors->first() }}
            </div>
        @endif

        <form class="mt-8 space-y-6" method="POST" action="{{ route('tenant.auth.magic-link') }}">
            @csrf
            <div>
                <label for="email" class="sr-only">Email address</label>
                <input 
                    id="email" 
                    name="email" 
                    type="email" 
                    required 
                    class="relative block w-full px-3 py-3 border border-gray-300 placeholder-gray-500 text-gray-900 rounded-md focus:outline-none focus:ring-blue-500 focus:border-blue-500 focus:z-10 sm:text-sm"
                    placeholder="Enter your email address"
                    value="{{ old('email') }}"
                >
            </div>

            <div>
                <button 
                    type="submit" 
                    class="group relative w-full flex justify-center py-3 px-4 border border-transparent text-sm font-medium rounded-md text-white bg-blue-600 hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500"
                >
                    Send Magic Link
                </button>
            </div>
        </form>

        <div class="text-center">
            <a href="{{ config('app.main_domain') }}" class="text-blue-600 hover:text-blue-500 text-sm">
                ← Back to main site
            </a>
        </div>
    </div>
</div>
@endsection
```

### Invitation Acceptance View

```blade
{{-- resources/views/tenant/invitation/accept.blade.php --}}
@extends('layouts.tenant')

@section('content')
<div class="min-h-screen flex items-center justify-center bg-gray-50 py-12 px-4 sm:px-6 lg:px-8">
    <div class="max-w-md w-full space-y-8">
        <div class="text-center">
            <div class="mx-auto h-12 w-12 bg-green-600 rounded-full flex items-center justify-center">
                <svg class="h-6 w-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                </svg>
            </div>
            <h2 class="mt-6 text-3xl font-extrabold text-gray-900">
                Welcome to {{ $invitation->organization->name }}!
            </h2>
            <p class="mt-2 text-gray-600">
                You've been invited by {{ $invitation->inviter->name }} to join as a {{ ucfirst($invitation->role) }}.
            </p>
        </div>

        @if(session('requires_onboarding'))
            <div class="bg-blue-50 border border-blue-200 rounded-md p-4">
                <div class="flex">
                    <div class="flex-shrink-0">
                        <svg class="h-5 w-5 text-blue-400" viewBox="0 0 20 20" fill="currentColor">
                            <path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-7-4a1 1 0 11-2 0 1 1 0 012 0zM9 9a1 1 0 000 2v3a1 1 0 001 1h1a1 1 0 100-2v-3a1 1 0 00-1-1H9z" clip-rule="evenodd" />
                        </svg>
                    </div>
                    <div class="ml-3">
                        <h3 class="text-sm font-medium text-blue-800">Complete Your Profile</h3>
                        <div class="mt-2 text-sm text-blue-700">
                            Let's set up your account and get you started with {{ $invitation->organization->name }}.
                        </div>
                        <div class="mt-4">
                            <a href="{{ route('tenant.onboarding') }}" class="bg-blue-600 text-white px-4 py-2 rounded-md text-sm hover:bg-blue-700">
                                Continue Setup
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        @else
            <div class="text-center">
                <a href="{{ route('tenant.dashboard') }}" class="bg-blue-600 text-white px-6 py-3 rounded-md hover:bg-blue-700">
                    Go to Dashboard
                </a>
            </div>
        @endif
    </div>
</div>
@endsection
```

## Testing

```php
<?php
// tests/Feature/TenantMagicLinkTest.php
namespace Tests\Feature;

use Tests\TestCase;
use App\Models\User;
use App\Models\Organization;
use App\Services\TenantMagicLinkService;
use Illuminate\Foundation\Testing\RefreshDatabase;

class TenantMagicLinkTest extends TestCase
{
    use RefreshDatabase;

    private TenantMagicLinkService $service;

    protected function setUp(): void
    {
        parent::setUp();
        $this->service = app(TenantMagicLinkService::class);
    }

    public function test_tenant_login_link_works()
    {
        $organization = Organization::factory()->create();
        $user = User::factory()->create();
        
        // Add user to organization
        $user->organizations()->attach($organization->id, [
            'role' => 'member',
            'status' => 'active',
            'joined_at' => now()
        ]);

        $link = $this->service->generateLoginLink($user->email, $organization);

        // Simulate tenant resolution
        app()->instance('tenant', $organization);

        $response = $this->get($link->getUrl());

        $response->assertRedirect('/dashboard');
        $this->assertAuthenticatedAs($user);
        $this->assertEquals($organization->id, session('current_organization_id'));
    }

    public function test_tenant_invitation_link_creates_membership()
    {
        $organization = Organization::factory()->create();
        $inviter = User::factory()->create();
        $inviterEmail = 'newuser@example.com';

        // Add inviter to organization as admin
        $inviter->organizations()->attach($organization->id, [
            'role' => 'admin',
            'status' => 'active'
        ]);

        $link = $this->service->generateInvitationLink(
            $inviterEmail,
            $organization,
            'member',
            $inviter
        );

        app()->instance('tenant', $organization);

        $response = $this->get($link->getUrl());

        // Check that user was created and added to organization
        $newUser = User::where('email', $inviterEmail)->first();
        $this->assertNotNull($newUser);
        $this->assertTrue($newUser->organizations->contains($organization));
        
        $membership = $newUser->organizations()
                             ->where('organization_id', $organization->id)
                             ->first();
        $this->assertEquals('member', $membership->pivot->role);
        $this->assertEquals('active', $membership->pivot->status);
    }

    public function test_user_cannot_login_to_wrong_organization()
    {
        $organization1 = Organization::factory()->create();
        $organization2 = Organization::factory()->create();
        $user = User::factory()->create();

        // User belongs to organization1
        $user->organizations()->attach($organization1->id, [
            'role' => 'member',
            'status' => 'active'
        ]);

        $this->expectException(\Exception::class);
        $this->expectExceptionMessage('User is not a member of this organization');

        // Try to generate login link for organization2
        $this->service->generateLoginLink($user->email, $organization2);
    }
}
```

This multi-tenant example demonstrates:

1. **Organization-based tenancy** with subdomain/domain routing
2. **Tenant-aware magic links** that respect organizational boundaries
3. **Role-based access control** within organizations
4. **Invitation system** for adding users to organizations
5. **Owner setup flow** for new organizations
6. **Context-aware authentication** that sets proper tenant state
7. **Email templates** customized for each organization
8. **Comprehensive testing** for multi-tenant scenarios

The system ensures that users can only access organizations they belong to while providing a seamless magic link authentication experience within each tenant context.

---

💡 **Quick Links**: [Home](Home) | [Installation](Installation) | [Quick Start](Quick-Start) | [API Reference](API-Reference) | [Examples](Examples-SPA) | [FAQ](FAQ)

🔗 **Version**: v1.0.x | **License**: [MIT](https://github.com/Grazulex/laravel-oneclicklogin/blob/main/LICENSE) | **Maintained by**: [Grazulex](https://github.com/Grazulex)
