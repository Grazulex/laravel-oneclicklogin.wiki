# FAQ

Frequently asked questions and answers about Laravel OneClickLogin package.

## General Questions

### What is Laravel OneClickLogin?

Laravel OneClickLogin is a Laravel package that provides passwordless authentication using magic links. Users receive a secure, time-limited link via email that automatically logs them in when clicked.

### Is it secure?

Yes, the package implements several security measures:
- Cryptographically secure token generation
- Token hashing in database
- Time-limited links (configurable expiration)
- Rate limiting for link generation
- Optional IP and user agent validation
- Signed URLs for additional security

### Does it work with existing authentication systems?

Yes, OneClickLogin is designed to complement your existing authentication system. It can be used alongside traditional password-based login or as a complete replacement.

### What Laravel versions are supported?

The package supports Laravel 11.0+ and 12.0+. It requires PHP 8.3 or higher.

---

## Installation & Setup

### Do I need to modify my User model?

No modifications to your User model are required. The package works with any model that implements Laravel's `Authenticatable` contract.

### Can I customize the database table?

Yes, you can customize the table name in the configuration:

```php
// config/oneclicklogin.php
'database' => [
    'table_name' => 'custom_magic_links',
],
```

### What if I'm using a custom user provider?

You can configure a custom user provider in the configuration:

```php
// config/oneclicklogin.php
'user_provider' => function ($email) {
    return CustomUserProvider::findByEmail($email);
},
```

### Can I use different authentication guards?

Yes, you can specify which guard to use:

```php
// config/oneclicklogin.php
'guard' => 'api', // or 'web', 'admin', etc.
```

---

## Magic Link Generation

### How long do magic links last?

By default, magic links expire after 15 minutes. You can customize this:

```php
$link = OneClickLogin::for('user@example.com')
    ->expiresInMinutes(30)
    ->generate();
```

### Can I create multi-use magic links?

No. Magic links are single-use: a link is consumed on its first successful use. Generate a new link for each login (the per-email limit is configured with `rate_limit.issue_per_email_per_hour`).

### What happens if a user doesn't exist?

By default, the package will only generate links for existing users. You can configure it to allow unknown users:

```php
// config/oneclicklogin.php
'allow_unknown_users' => true,
```

### Can I add custom data to magic links?

Yes, you can add metadata and context:

```php
$link = OneClickLogin::for('user@example.com')
    ->withMeta(['source' => 'newsletter'])
    ->withContext(['redirect_after_login' => '/special-page'])
    ->generate();
```

---

## Security & Performance

### How does rate limiting work?

Rate limiting prevents abuse by limiting link generation per email address and verification attempts per client:

```php
// config/oneclicklogin.php
'rate_limit' => [
    'issue_per_email_per_hour' => 5, // 0 disables the limit
    'consume_per_ip_per_min' => 20,  // 0 disables the limit
],
```

### Can I bind magic links to IP addresses?

Yes, for additional security. Bind a link explicitly:

```php
$link = OneClickLogin::for('user@example.com')
    ->bindToIp()      // IP address of the current request
    ->bindToDevice()  // user agent of the current request
    ->generate();
```

Or enable `ip_binding` / `device_binding` in the configuration to bind every link generated during an HTTP request. A bound link can only be consumed from the same IP address / device. See [Configuration](Configuration#ip--device-binding).

### How do I clean up expired links?

The package includes automatic cleanup:

```php
// Manual cleanup
php artisan magic-link:cleanup

// Automatic cleanup (in app/Console/Kernel.php)
$schedule->command('magic-link:cleanup')->daily();
```

### What about database performance?

The package includes proper indexing for performance. For high-traffic applications, consider:

- Using database read replicas
- Implementing caching
- Regular cleanup of expired links

---

## Email & Notifications

### How do I send magic links via email?

Use `send()` instead of `generate()`: the link is created and emailed with the shipped `MagicLinkMail` notification.

```php
// To an address
OneClickLogin::for('user@example.com')->redirectTo('/dashboard')->send();

// To a user using the Notifiable trait
OneClickLogin::to($user)->send();
```

From the command line: `php artisan oneclicklogin:generate user@example.com --send`.

To customize the email, point `notifications.mail` to your own notification class (see [API Reference › Notifications](API-Reference#notifications)). You can still call `generate()` and deliver `$link->url` yourself.

### Can I send magic links by SMS?

Yes, with `->via('sms')` and a notifiable recipient. The shipped `MagicLinkSms` notification uses the channel set in `sms_channel` (`vonage` by default); install the matching channel package (e.g. `laravel/vonage-notification-channel`) and define the route on your model (`routeNotificationForVonage()`).

```php
OneClickLogin::to($user)->via('sms')->send();
```

### Can I use custom notification channels?

Yes. Add a key to the `notifications` configuration with your notification class, then select it with `via()`:

```php
// config/oneclicklogin.php: 'notifications' => [..., 'slack' => App\Notifications\SlackMagicLink::class]
OneClickLogin::to($user)->via('mail', 'slack')->send();
```

### What if email delivery fails?

Consider implementing:
- Queue-based email sending
- Retry mechanisms
- Alternative notification channels
- Email delivery monitoring

---

## API & SPA Integration

### Does it work with SPAs?

Yes, the package supports API-based authentication for SPAs:

```php
// API endpoint for verification
Route::post('/auth/magic-link/verify', function (Request $request) {
    $consumer = OneClickLogin::consume($request->token);
    
    if ($consumer->isValid() && $consumer->canUse()) {
        $link = $consumer->consume();
        $user = User::where('email', $link->email)->first();
        
        return response()->json([
            'token' => $user->createToken('spa')->plainTextToken,
            'user' => $user
        ]);
    }
    
    return response()->json(['error' => 'Invalid token'], 400);
});
```

### Can I use it with mobile apps?

Yes, mobile apps can use the API endpoints to verify magic links and receive authentication tokens.

### How do I handle CORS for SPAs?

Configure CORS in your `config/cors.php`:

```php
'paths' => ['api/*', 'auth/magic-link/*'],
'allowed_methods' => ['*'],
'allowed_origins' => ['https://yourfrontend.com'],
```

---

## Multi-Tenancy

### Does it support multi-tenant applications?

Yes, you can implement tenant-aware magic links:

```php
$link = OneClickLogin::for('user@example.com')
    ->withContext(['tenant_id' => $tenant->id])
    ->redirectTo("/tenant/{$tenant->slug}/dashboard")
    ->generate();
```

### How do I ensure tenant isolation?

Implement tenant scoping in your authentication logic:

```php
Event::listen(MagicLinkConsumed::class, function ($event) {
    $tenantId = $event->link->context['tenant_id'] ?? null;
    
    if ($tenantId) {
        app()->instance('tenant', Tenant::find($tenantId));
    }
});
```

---

## Troubleshooting

### Magic links aren't working

Check these common issues:

1. **Route conflicts**: Ensure magic link routes don't conflict with existing routes
2. **Middleware**: Check if middleware is blocking the magic link routes
3. **URL generation**: Verify that `APP_URL` is set correctly
4. **Database**: Ensure migrations have run successfully

### Users not being authenticated

Common causes:

1. **Guard mismatch**: Ensure you're using the correct authentication guard
2. **User not found**: Verify the user exists in the database
3. **Session issues**: Check session configuration and storage

### Performance issues

Optimize by:

1. **Regular cleanup**: Schedule automatic cleanup of expired links
2. **Database indexing**: Ensure proper indexes are in place
3. **Caching**: Implement caching for frequently accessed data
4. **Queue jobs**: Use queues for email sending

### Rate limiting errors

If users hit rate limits:

1. **Adjust limits**: Increase the rate limit thresholds
2. **Custom logic**: Implement custom rate limiting logic
3. **User feedback**: Provide clear error messages

---

## Advanced Usage

### Can I create custom token generators?

Yes, you can implement custom token generation:

```php
// config/oneclicklogin.php
'token_generator' => function () {
    return 'custom_' . Str::random(32);
},
```

### How do I implement step-up authentication?

Combine magic links with additional verification:

```php
$link = OneClickLogin::for('user@example.com')
    ->withContext(['requires_2fa' => true])
    ->generate();

// In your authentication handler
if ($link->context['requires_2fa']) {
    return redirect()->route('2fa.verify');
}
```

### Can I customize the redirect logic?

Yes, implement custom redirect logic:

```php
// config/oneclicklogin.php
'redirect_callback' => function ($user, $link) {
    if ($user->isAdmin()) {
        return '/admin/dashboard';
    }
    
    return $link->redirect_url ?: '/dashboard';
},
```

---

## Testing

### How do I test magic link functionality?

Use the testing helpers:

```php
// Feature test
public function test_magic_link_authentication()
{
    $user = User::factory()->create();
    
    $link = OneClickLogin::for($user->email)->generate();
    
    $response = $this->get($link->getUrl());
    
    $response->assertRedirect('/dashboard');
    $this->assertAuthenticatedAs($user);
}
```

### Can I disable magic links in testing?

Yes, you can mock the facade:

```php
OneClickLogin::shouldReceive('for')
    ->andReturn(Mockery::mock(MagicLinkBuilder::class));
```

---

## Best Practices

### What are the security best practices?

1. **Short expiration times**: Use 5-15 minute expiration for sensitive operations
2. **Rate limiting**: Always enable rate limiting
3. **HTTPS only**: Ensure your application uses HTTPS
4. **IP binding**: Consider IP binding for high-security environments
5. **Monitoring**: Log and monitor magic link usage

### How should I handle errors?

Implement comprehensive error handling:

```php
try {
    $link = OneClickLogin::for($email)->generate();
} catch (RateLimitExceededException $e) {
    return back()->withErrors(['email' => 'Too many attempts. Try again later.']);
} catch (UserNotFoundException $e) {
    return back()->withErrors(['email' => 'User not found.']);
}
```

### What about user experience?

- Provide clear instructions in emails
- Show countdown timers for expiration
- Offer alternative authentication methods
- Handle expired links gracefully

---

## Migration & Upgrades

### How do I migrate from password-based auth?

Gradual migration approach:

1. Install OneClickLogin alongside existing auth
2. Offer magic links as an option
3. Encourage adoption through UX
4. Eventually phase out passwords

### Can I migrate existing sessions?

Yes, you can implement session migration logic in your authentication handlers.

### How do I handle version upgrades?

Follow semantic versioning and:

1. Read upgrade guides carefully
2. Test in staging environment
3. Backup your database
4. Update configuration as needed

---

## Getting Help

### Where can I get support?

- **Documentation**: This wiki
- **Issues**: [GitHub Issues](https://github.com/Grazulex/laravel-oneclicklogin/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Grazulex/laravel-oneclicklogin/discussions)
- **Email**: Contact the maintainer

### How do I report bugs?

When reporting bugs, include:

1. Laravel version
2. PHP version
3. Package version
4. Detailed error messages
5. Steps to reproduce
6. Expected vs actual behavior

### Can I contribute?

Yes! Contributions are welcome:

1. Fork the repository
2. Create a feature branch
3. Write tests for your changes
4. Submit a pull request

---

💡 **Quick Links**: [Home](Home) | [Installation](Installation) | [Quick Start](Quick-Start) | [API Reference](API-Reference) | [Examples](Examples-SPA) | [FAQ](FAQ)

🔗 **Version**: v1.0.x | **License**: [MIT](https://github.com/Grazulex/laravel-oneclicklogin/blob/main/LICENSE) | **Maintained by**: [Grazulex](https://github.com/Grazulex)
