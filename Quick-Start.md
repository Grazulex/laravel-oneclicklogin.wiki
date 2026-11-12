# Quick Start

This guide will get you up and running with Laravel OneClickLogin in just a few minutes.

## Prerequisites

- Laravel 11+ project
- User authentication system in place
- Mail configuration (for sending magic links)

## Step 1: Installation

```bash
composer require grazulex/laravel-oneclicklogin
php artisan migrate
```

## Step 2: Basic Implementation

### Create a Magic Link Request Form

```html
<!-- resources/views/auth/magic-link.blade.php -->
<form method="POST" action="{{ route('magic-link.request') }}">
    @csrf
    <div>
        <label for="email">Email Address</label>
        <input type="email" name="email" required>
    </div>
    <button type="submit">Send Magic Link</button>
</form>
```

### Handle Magic Link Requests

```php
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use Grazulex\OneClickLogin\Facades\OneClickLogin;

class MagicLinkController extends Controller
{
    public function showRequestForm()
    {
        return view('auth.magic-link');
    }

    public function sendMagicLink(Request $request)
    {
        $request->validate([
            'email' => 'required|email|exists:users,email'
        ]);

        // Generate the magic link and email it
        OneClickLogin::for($request->email)
            ->redirectTo('/dashboard')
            ->expiresInMinutes(15)
            ->send();

        return back()->with('success', 'Magic link sent! Check your email.');
    }
}
```

`send()` uses the shipped `Grazulex\OneClickLogin\Notifications\MagicLinkMail` notification: a "Log in" button, the link lifetime and a single-use notice. With a user model using the `Notifiable` trait, `OneClickLogin::to($user)->send()` notifies the user directly.

### Customize the Email (optional)

Create your own notification and point `notifications.mail` to it:

```php
<?php

namespace App\Notifications;

use Grazulex\OneClickLogin\Notifications\MagicLinkNotification;
use Illuminate\Notifications\Messages\MailMessage;

class MagicLinkMail extends MagicLinkNotification
{
    public function via(object $notifiable): array
    {
        return ['mail'];
    }

    public function toMail(object $notifiable): MailMessage
    {
        return (new MailMessage())
            ->subject('Your Magic Login Link')
            ->line('Click the button below to log in to your account:')
            ->action('Log In Now', $this->url)
            ->line("This link expires in {$this->minutesRemaining()} minutes and can only be used once.");
    }
}
```

```php
// config/oneclicklogin.php
'notifications' => [
    'mail' => App\Notifications\MagicLinkMail::class,
    // ...
],
```

### Set Up Routes

```php
<?php

// routes/web.php
use App\Http\Controllers\Auth\MagicLinkController;

Route::get('/auth/magic-link', [MagicLinkController::class, 'showRequestForm'])
    ->name('magic-link.show');

Route::post('/auth/magic-link', [MagicLinkController::class, 'sendMagicLink'])
    ->name('magic-link.request');

// The consumption route is automatically registered by the package
// GET /auth/magic-link/{token} -> OneClickLogin handles authentication
```

## Step 3: Advanced Usage

### Custom User Authentication

```php
<?php

use Grazulex\OneClickLogin\Facades\OneClickLogin;
use Grazulex\OneClickLogin\Events\MagicLinkConsumed;

// Listen for successful magic link consumption
Event::listen(MagicLinkConsumed::class, function ($event) {
    // Custom logic after successful authentication
    $user = User::where('email', $event->email)->first();
    
    // Update last login timestamp
    $user->update(['last_login_at' => now()]);
    
    // Log successful login
    Log::info('Magic link login', ['email' => $event->email]);
});
```

### Using with API/SPA

```php
<?php

// API Controller for SPA applications
class ApiMagicLinkController extends Controller
{
    public function generateLink(Request $request)
    {
        $request->validate([
            'email' => 'required|email|exists:users,email'
        ]);

        $link = OneClickLogin::for($request->email)
            ->redirectTo('/dashboard')
            ->expiresInMinutes(15)
            ->withMeta(['source' => 'api'])
            ->generate();

        // Instead of sending email, return the link for testing
        // In production, send via your preferred notification service
        return response()->json([
            'message' => 'Magic link generated',
            'expires_at' => $link->expires_at,
            // Don't return the actual URL in production!
            'url' => config('app.debug') ? $link->getUrl() : null
        ]);
    }

    public function consumeLink(Request $request, string $token)
    {
        $consumer = OneClickLogin::consume($token);

        if (!$consumer->isValid()) {
            return response()->json(['error' => 'Invalid or expired link'], 400);
        }

        if (!$consumer->canUse()) {
            return response()->json(['error' => 'Link already used'], 400);
        }

        $link = $consumer->consume();
        $user = User::where('email', $link->email)->first();

        // Generate API token
        $token = $user->createToken('magic-login')->plainTextToken;

        return response()->json([
            'message' => 'Login successful',
            'token' => $token,
            'user' => $user,
            'redirect_url' => $link->redirect_url
        ]);
    }
}
```

### Rate Limiting Configuration

```php
<?php

// config/oneclicklogin.php
return [
    'rate_limit' => [
        // Magic links generated per email address per hour
        'issue_per_email_per_hour' => 3,
        // Verification attempts per client per minute
        'consume_per_ip_per_min' => 20,
    ],
];
```

## Step 4: Testing

### Feature Test Example

```php
<?php

namespace Tests\Feature;

use Tests\TestCase;
use App\Models\User;
use Grazulex\OneClickLogin\Facades\OneClickLogin;
use Illuminate\Foundation\Testing\RefreshDatabase;

class MagicLinkTest extends TestCase
{
    use RefreshDatabase;

    public function test_user_can_request_magic_link()
    {
        $user = User::factory()->create();

        $response = $this->post('/auth/magic-link', [
            'email' => $user->email
        ]);

        $response->assertSessionHas('success');
    }

    public function test_user_can_login_with_magic_link()
    {
        $user = User::factory()->create();
        
        $link = OneClickLogin::for($user->email)
            ->redirectTo('/dashboard')
            ->generate();

        $response = $this->get($link->getUrl());

        $response->assertRedirect('/dashboard');
        $this->assertAuthenticatedAs($user);
    }
}
```

## Step 5: Production Considerations

### Security Best Practices

```php
<?php

// config/oneclicklogin.php
return [
    // Short expiration times
    'ttl_minutes' => 10,
    
    // Enable rate limiting
    'rate_limit' => [
        'issue_per_email_per_hour' => 3,
        'consume_per_ip_per_min' => 10,
    ],
    
    'security' => [
        // Use signed URLs (share links with $link->url)
        'signed_urls' => true,
        // Only accept magic links over HTTPS
        'require_https' => true,
    ],
];
```

### Performance Optimization

```php
<?php

// Schedule cleanup in app/Console/Kernel.php
protected function schedule(Schedule $schedule)
{
    $schedule->command('magic-link:cleanup')->daily();
}
```

## Next Steps

Now that you have the basics working:

- [Configuration](Configuration) - Detailed configuration options
- [API Reference](API-Reference) - Complete API documentation
- [Examples](Examples-SPA) - More real-world examples
- [Console Commands](Console-Commands) - CLI tools and helpers

---

💡 **Quick Links**: [Home](Home) | [Installation](Installation) | [Quick Start](Quick-Start) | [API Reference](API-Reference) | [Examples](Examples-SPA) | [FAQ](FAQ)

🔗 **Version**: v1.0.x | **License**: [MIT](https://github.com/Grazulex/laravel-oneclicklogin/blob/main/LICENSE) | **Maintained by**: [Grazulex](https://github.com/Grazulex)
