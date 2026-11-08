# Link Creation Options

This guide covers all available options and configurations for creating magic links with Laravel OneClickLogin.

## Table of Contents

- [Basic Creation](#basic-creation)
- [Expiration Options](#expiration-options)
- [Context Data](#context-data)
- [Redirect Configuration](#redirect-configuration)
- [Security Options](#security-options)
- [Advanced Configuration](#advanced-configuration)
- [Best Practices](#best-practices)

## Basic Creation

### Simple Magic Link

The most basic way to create a magic link:

```php
use Grazulex\OneClickLogin\Facades\OneClickLogin;

$link = OneClickLogin::for('user@example.com')->generate();
```

### With Redirect URL

Specify where users should be redirected after successful authentication:

```php
$link = OneClickLogin::for('user@example.com')
    ->redirectTo('/dashboard')
    ->generate();
```

### Full Example

```php
$link = OneClickLogin::for('user@example.com')
    ->redirectTo('/welcome')
    ->expiresInMinutes(30)
    ->withMeta(['source' => 'registration'])
    ->generate();

echo $link->getUrl(); // Full magic link URL
```

## Expiration Options

### Time-Based Expiration

#### Minutes
```php
$link = OneClickLogin::for('user@example.com')
    ->expiresInMinutes(15)
    ->generate();
```

#### Hours
```php
$link = OneClickLogin::for('user@example.com')
    ->expiresInHours(2)
    ->generate();
```

#### Days
```php
$link = OneClickLogin::for('user@example.com')
    ->expiresInDays(1)
    ->generate();
```

#### Specific Date/Time
```php
use Carbon\Carbon;

$link = OneClickLogin::for('user@example.com')
    ->expiresAt(Carbon::tomorrow()->setTime(12, 0))
    ->generate();
```

### Single Use

Magic links are single-use: a link is consumed on its first successful use and cannot be used again. Generate a new link for each login.

## IP & Device Binding

```php
$link = OneClickLogin::for('user@example.com')
    ->bindToIp()      // only usable from the IP address of the current request
    ->bindToDevice()  // only usable with the user agent of the current request
    ->generate();

// Or bind to explicit values
$link = OneClickLogin::for('user@example.com')
    ->bindToIp('203.0.113.10')
    ->bindToDevice($request->userAgent())
    ->generate();
```

Enable `ip_binding` / `device_binding` in the [configuration](Configuration#ip--device-binding) to bind every link generated during an HTTP request automatically.

## Context Data

### Metadata

Store additional information with your magic link:

```php
$link = OneClickLogin::for('user@example.com')
    ->withMeta([
        'source' => 'newsletter',
        'campaign' => 'summer2024',
        'utm_source' => 'email',
        'utm_medium' => 'magic_link',
        'user_role' => 'premium'
    ])
    ->generate();
```

### Context Information

Add context that can be used during authentication:

```php
$link = OneClickLogin::for('user@example.com')
    ->withContext([
        'intended_url' => '/premium/dashboard',
        'feature_flags' => ['new_ui', 'beta_features'],
        'organization_id' => 123,
        'temporary_permissions' => ['admin', 'billing']
    ])
    ->generate();
```

### Accessing Context Data

Retrieve context data when consuming the link:

```php
$consumer = OneClickLogin::consume($token);
$link = $consumer->consume();

$metadata = $link->meta;
$context = $link->context;

// Use context for conditional logic
if (isset($context['organization_id'])) {
    session(['current_org' => $context['organization_id']]);
}
```

## Redirect Configuration

### Static Redirects

```php
// Simple redirect
$link = OneClickLogin::for('user@example.com')
    ->redirectTo('/dashboard')
    ->generate();

// Role-based redirect
$user = User::where('email', 'admin@example.com')->first();
$redirectUrl = $user->hasRole('admin') ? '/admin' : '/dashboard';

$link = OneClickLogin::for('admin@example.com')
    ->redirectTo($redirectUrl)
    ->generate();
```

### Dynamic Redirects

```php
// Using closure for dynamic redirect
$link = OneClickLogin::for('user@example.com')
    ->redirectTo(function ($user, $link) {
        if ($user->hasRole('admin')) {
            return '/admin/dashboard';
        }
        
        if ($user->isFirstTime()) {
            return '/onboarding';
        }
        
        return $link->context['intended_url'] ?? '/dashboard';
    })
    ->generate();
```

### Query Parameters

```php
$redirectUrl = '/dashboard?' . http_build_query([
    'welcome' => 'true',
    'source' => 'magic_link',
    'timestamp' => time()
]);

$link = OneClickLogin::for('user@example.com')
    ->redirectTo($redirectUrl)
    ->generate();
```

## Security Options

### IP Binding

Bind magic links to specific IP addresses:

```php
// Bind to current IP
$link = OneClickLogin::for('user@example.com')
    ->bindToIp()
    ->generate();

// Bind to specific IP
$link = OneClickLogin::for('user@example.com')
    ->bindToIp('192.168.1.100')
    ->generate();

// Bind to IP range (CIDR notation)
$link = OneClickLogin::for('user@example.com')
    ->bindToIpRange('192.168.1.0/24')
    ->generate();
```

### User Agent Binding

Bind magic links to specific browsers/devices:

```php
$link = OneClickLogin::for('user@example.com')
    ->bindToUserAgent()
    ->generate();

// Custom user agent
$link = OneClickLogin::for('user@example.com')
    ->bindToUserAgent('Mozilla/5.0 (iPhone; CPU iPhone OS...')
    ->generate();
```

### Signed URLs

Enable Laravel's signed URL protection:

```php
$link = OneClickLogin::for('user@example.com')
    ->signed()
    ->generate();

// With custom signature expiration
$link = OneClickLogin::for('user@example.com')
    ->signed(Carbon::now()->addHours(2))
    ->generate();
```

### Rate Limiting

Configure rate limiting per magic link:

```php
$link = OneClickLogin::for('user@example.com')
    ->rateLimit([
        'max_attempts' => 3,
        'decay_minutes' => 60,
        'key' => 'custom_key'
    ])
    ->generate();
```

## Advanced Configuration

### Custom Token Generation

```php
$link = OneClickLogin::for('user@example.com')
    ->withCustomToken(function () {
        return 'custom_' . Str::random(32) . '_' . time();
    })
    ->generate();
```

### Conditional Generation

```php
$user = User::where('email', 'user@example.com')->first();

$builder = OneClickLogin::for('user@example.com')
    ->redirectTo('/dashboard');

// Add conditions based on user properties
if ($user && $user->hasVerifiedEmail()) {
    $builder->expiresInMinutes(15);
} else {
    $builder->expiresInMinutes(60)
           ->withMeta(['verification_required' => true]);
}

if ($user && $user->isAdmin()) {
    $builder->bindToIp()
           ->signed();
}

$link = $builder->generate();
```

### Batch Generation

```php
$emails = ['user1@example.com', 'user2@example.com', 'user3@example.com'];
$links = [];

foreach ($emails as $email) {
    $links[$email] = OneClickLogin::for($email)
        ->redirectTo('/dashboard')
        ->expiresInHours(24)
        ->withMeta(['batch_id' => Str::uuid()])
        ->generate();
}
```

### Template-Based Generation

```php
class MagicLinkTemplate
{
    public static function welcomeLink(string $email): MagicLink
    {
        return OneClickLogin::for($email)
            ->redirectTo('/welcome')
            ->expiresInHours(48)
            ->withMeta([
                'type' => 'welcome',
                'source' => 'registration'
            ])
            ->generate();
    }
    
    public static function passwordResetLink(string $email): MagicLink
    {
        return OneClickLogin::for($email)
            ->redirectTo('/reset-password')
            ->expiresInMinutes(30)
            ->bindToIp()
            ->withMeta([
                'type' => 'password_reset',
                'security_level' => 'high'
            ])
            ->generate();
    }
    
    public static function adminInviteLink(string $email, int $invitedBy): MagicLink
    {
        return OneClickLogin::for($email)
            ->redirectTo('/admin/setup')
            ->expiresInDays(7)
            ->withContext([
                'role' => 'admin',
                'invited_by' => $invitedBy,
                'permissions' => ['admin', 'billing', 'users']
            ])
            ->withMeta([
                'type' => 'admin_invite',
                'priority' => 'high'
            ])
            ->generate();
    }
}

// Usage
$welcomeLink = MagicLinkTemplate::welcomeLink('newuser@example.com');
$resetLink = MagicLinkTemplate::passwordResetLink('user@example.com');
$adminLink = MagicLinkTemplate::adminInviteLink('admin@example.com', auth()->id());
```

## Event-Driven Generation

### Using Events

```php
use Grazulex\OneClickLogin\Events\MagicLinkGenerated;

// Listen for link generation
Event::listen(MagicLinkGenerated::class, function ($event) {
    // Send notification
    if ($event->meta['type'] === 'admin_invite') {
        // Send via SMS for admin invites
        SMS::send($event->email, "Admin access link: {$event->link->getUrl()}");
    } else {
        // Send via email for regular links
        Mail::to($event->email)->send(new MagicLinkEmail($event->link));
    }
    
    // Log generation
    Log::info('Magic link generated', [
        'email' => $event->email,
        'type' => $event->meta['type'] ?? 'default',
        'expires_at' => $event->expiresAt
    ]);
});
```

### Custom Events

```php
// Trigger custom events during generation
$link = OneClickLogin::for('user@example.com')
    ->onGenerated(function ($link) {
        event(new CustomMagicLinkEvent($link));
    })
    ->generate();
```

## Best Practices

### Security Best Practices

```php
// High security setup (links are always single-use)
$link = OneClickLogin::for('sensitive@example.com')
    ->expiresInMinutes(10)     // Short expiration
    ->bindToIp()               // IP binding
    ->bindToDevice()           // Device binding
    ->withMeta([
        'security_level' => 'high',
    ])
    ->generate();

// Signed URLs and HTTPS are enabled in config/oneclicklogin.php:
// 'security' => ['signed_urls' => true, 'require_https' => true]
```

### Performance Optimization

```php
// Batch operations
DB::transaction(function () use ($emails) {
    foreach ($emails as $email) {
        OneClickLogin::for($email)
            ->redirectTo('/dashboard')
            ->generate();
    }
});

// Use queues for large batches
dispatch(new GenerateMagicLinksJob($emails));
```

### User Experience

```php
// Mobile-friendly links
$isMobile = request()->header('User-Agent') && 
           Str::contains(request()->header('User-Agent'), ['Mobile', 'Android', 'iPhone']);

$link = OneClickLogin::for('user@example.com')
    ->redirectTo($isMobile ? '/mobile/dashboard' : '/dashboard')
    ->expiresInMinutes($isMobile ? 60 : 15) // Longer expiration for mobile
    ->withMeta(['device_type' => $isMobile ? 'mobile' : 'desktop'])
    ->generate();
```

### Testing

```php
// Test-friendly generation
if (app()->environment('testing')) {
    $link = OneClickLogin::for('test@example.com')
        ->expiresInMinutes(60)  // Longer for tests
        ->withMeta(['test_mode' => true])
        ->generate();
}
```

## Common Patterns

### Registration Flow

```php
// After user registration
$user = User::create($userData);

$link = OneClickLogin::for($user->email)
    ->redirectTo('/complete-profile')
    ->expiresInHours(24)
    ->withContext([
        'user_id' => $user->id,
        'registration_source' => request()->input('source'),
        'needs_profile_completion' => true
    ])
    ->generate();

Mail::to($user->email)->send(new WelcomeEmail($link));
```

### Password Reset Alternative

```php
// Instead of traditional password reset
$link = OneClickLogin::for($email)
    ->redirectTo('/change-password')
    ->expiresInMinutes(30)
    ->bindToIp()
    ->withMeta(['type' => 'password_reset'])
    ->generate();
```

### Temporary Access

```php
// Temporary access for support
$link = OneClickLogin::for($email)
    ->redirectTo('/support/dashboard')
    ->expiresInHours(2)
    ->withContext([
        'support_session_id' => Str::uuid(),
        'restricted_access' => true
    ])
    ->generate();
```

---

💡 **Quick Links**: [Home](Home) | [Installation](Installation) | [Quick Start](Quick-Start) | [API Reference](API-Reference) | [Examples](Examples-SPA) | [FAQ](FAQ)

🔗 **Version**: v1.0.x | **License**: [MIT](https://github.com/Grazulex/laravel-oneclicklogin/blob/main/LICENSE) | **Maintained by**: [Grazulex](https://github.com/Grazulex)
