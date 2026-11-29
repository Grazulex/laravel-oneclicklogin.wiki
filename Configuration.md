# Configuration

Laravel OneClickLogin provides configuration options to customize the package behavior for your specific needs.

## Configuration File

The main configuration file is located at `config/oneclicklogin.php`. You can publish it using:

```bash
php artisan vendor:publish --provider="Grazulex\OneClickLogin\OneClickLoginServiceProvider" --tag="oneclicklogin-config"
```

## Available Configuration Options

### Basic Settings

```php
<?php

return [
    // Time-to-live for magic links in minutes
    'ttl_minutes' => (int) env('ONECLICKLOGIN_TTL_MINUTES', 15),

    // Route name used to build magic link URLs.
    // Falls back to the package route 'magic-link.verify' when this route does not exist.
    'signed_route_name' => env('ONECLICKLOGIN_SIGNED_ROUTE_NAME', 'magic-link.verify'),

    // Authentication guard to use
    'guard' => env('ONECLICKLOGIN_GUARD', 'web'),

    // User model class
    'user_model' => env('ONECLICKLOGIN_USER_MODEL', 'App\\Models\\User'),

    // Email field name in the user model
    'email_field' => env('ONECLICKLOGIN_EMAIL_FIELD', 'email'),

    // Allow unknown users (redirect to registration)
    'allow_unknown_users' => env('ONECLICKLOGIN_ALLOW_UNKNOWN_USERS', false),

    // Default redirect URL after successful login
    'default_redirect_url' => env('ONECLICKLOGIN_DEFAULT_REDIRECT_URL', '/dashboard'),

    // Where browsers are sent when a magic link is rejected
    'redirect_on_invalid' => env('ONECLICKLOGIN_REDIRECT_ON_INVALID', '/login?invalid=1'),
];
```

Magic links are **single-use**: a link is consumed on its first successful use.

#### `signed_route_name`

The named route used to build `$link->url`. Point it to your own route if you register a custom verification route. When the configured route does not exist, the package route `magic-link.verify` (`/magic-link/verify/{token}`) is used.

#### `redirect_on_invalid`

Browsers (non-JSON requests) are redirected to this URL, with a `magic_link` validation error in the session, whenever a magic link is rejected: unknown token, expired or already used link, missing/invalid signature, plain HTTP when HTTPS is required, IP/device binding mismatch, or unknown user when `allow_unknown_users` is disabled. JSON requests receive an error response (`400`, `403` or `404`) instead.

### IP & Device Binding

```php
// Tie links generated during an HTTP request to the requester's IP address
'ip_binding' => env('ONECLICKLOGIN_IP_BINDING', false),

// Tie links generated during an HTTP request to the requester's user agent
'device_binding' => env('ONECLICKLOGIN_DEVICE_BINDING', false),
```

When enabled, the IP address (and/or user agent) of the request that generates the link is stored in the link's `ip_address` / `user_agent` columns. The link can then only be consumed by a request coming from the same IP address (and/or with the same user agent); other clients get a `403` (JSON) or are redirected to `redirect_on_invalid`.

Links generated from the console or from queued jobs have no client to bind to and are never bound automatically. You can always bind a link explicitly, whatever the configuration:

```php
$link = OneClickLogin::for('user@example.com')
    ->bindToIp()                // current request IP, or ->bindToIp('203.0.113.10')
    ->bindToDevice()            // current request user agent, or ->bindToDevice($userAgent)
    ->generate();
```

> Both keys are also accepted under `security` (`security.ip_binding`, `security.device_binding`).

### New Device Alert

```php
'new_device_alert' => [
    // Notify the user when a link is consumed from an unknown IP address or user agent
    'enabled' => env('ONECLICKLOGIN_NEW_DEVICE_ALERT', false),

    // Notification class of the alert
    'notification' => env('ONECLICKLOGIN_NEW_DEVICE_NOTIFICATION', 'Grazulex\OneClickLogin\Notifications\NewDeviceLogin'),

    // What is compared with previous logins: 'ip' and/or 'user_agent'
    'check' => ['ip', 'user_agent'],

    // Also alert on the first login of an email address
    'alert_on_first_login' => env('ONECLICKLOGIN_NEW_DEVICE_ALERT_ON_FIRST_LOGIN', false),

    // Days an IP address / user agent stays known after its last login (0 = forever)
    'remember_days' => (int) env('ONECLICKLOGIN_NEW_DEVICE_REMEMBER_DAYS', 90),

    // Cache store holding the known devices (null = default store)
    'cache_store' => env('ONECLICKLOGIN_NEW_DEVICE_CACHE_STORE'),
],
```

A magic link opened from an unexpected place may have been forwarded or intercepted. When `enabled` is `true`, the package listens to the `MagicLinkUsed` event and notifies the owner of the link whenever it is consumed from an IP address **or** a user agent that was never seen for their email address. The feature is disabled by default; nothing has to be registered in your application.

- **What is "known"**: the IP addresses and user agents of previous successful logins of the same email address. They are stored hashed (SHA-256) in the cache, per email address, for `remember_days` after their last use (the 20 most recent values of each are kept). The store must be persistent (`redis`, `database`, `file`...): with the `array` store nothing is remembered between requests and no alert is ever sent. Flushing the cache resets the history.
- **First login**: with no history to compare with, the first login of an email address is recorded silently. Set `alert_on_first_login` to `true` to be alerted for it too.
- **One alert per new device**: the new IP address / user agent becomes known as soon as it is used, so the next login from it does not alert again.
- **`check`**: limit the comparison to `['ip']` (ignore browser updates) or `['user_agent']` (ignore changing networks, e.g. mobile users). A missing value (link consumed without IP address or user agent) is ignored.
- **Recipient**: the user found through `user_model` / `email_field` when that model uses the `Notifiable` trait; otherwise the alert is emailed to the address of the link.
- **`notification`**: any notification class; it receives the `MagicLink`, the IP address, the user agent and the list of unknown attributes (`['ip']`, `['user_agent']` or both). When the configured class does not exist, the package notification is used. See [API Reference › New device alert](API-Reference#new-device-alert).
- A failure while sending the alert is reported to your exception handler and never blocks the login.

> Links bound with `ip_binding` / `device_binding` can only be consumed by the client that requested them; the alert is complementary and compares with the *previous logins* instead.

### Security Settings

```php
'security' => [
    // Hash algorithm for stored tokens (sha256, bcrypt, argon2id)
    'hash_algorithm' => env('ONECLICKLOGIN_HASH_ALGORITHM', 'sha256'),

    // Verify links created before the token_lookup column one by one
    'legacy_token_scan' => env('ONECLICKLOGIN_LEGACY_TOKEN_SCAN', true),

    // Token length in bytes (minimum 32 for security)
    'token_length' => (int) env('ONECLICKLOGIN_TOKEN_LENGTH', 32),

    // Sign magic link URLs and reject unsigned or tampered URLs
    'signed_urls' => env('ONECLICKLOGIN_SIGNED_URLS', false),

    // Generate https:// URLs and reject verification over plain HTTP
    'require_https' => env('ONECLICKLOGIN_REQUIRE_HTTPS', false),
],
```

#### `security.hash_algorithm`

Algorithm used to hash the token stored in `token_hash`:

| Value | Notes |
|-------|-------|
| `sha256` (default) | Fast. Recommended: tokens are 64 random characters. |
| `bcrypt` | Uses your application's bcrypt hasher settings. |
| `argon2id` | Requires PHP built with Argon2 support. |

Any other value throws an `InvalidArgumentException` when a link is generated (`php artisan oneclicklogin:validate` reports it too). Changing the algorithm does not invalidate existing links: links hashed with bcrypt/argon2 (including links created by previous versions of the package) are still verified.

Whatever the algorithm, every link also stores the SHA-256 of its token in the indexed `token_lookup` column. Verifying a token is a single indexed query followed by one hash check, so its cost does not grow with the number of links in the table (bcrypt/argon2id hashes are no longer checked one by one).

#### `security.legacy_token_scan`

Links hashed with bcrypt/argon2id **before** the `token_lookup` column existed have no lookup value, so they can only be found by verifying them one by one. This option (enabled by default) keeps them working. When verifying a link, only active (unexpired, unused) legacy links are checked, so this fallback becomes free once they have expired. Disable it after they have all expired or been pruned (`php artisan oneclicklogin:prune`) to remove the fallback entirely.

#### `security.signed_urls`

When enabled, `$link->url` is a Laravel temporary signed URL that expires together with the link, and the verification route rejects requests without a valid signature (`403` for JSON requests, redirect to `redirect_on_invalid` otherwise). The signature is relative (it does not include the host or scheme), so it keeps working behind proxies and with `require_https`.

> Links must then be shared using `$link->url`; a bare `/magic-link/verify/{token}` URL is rejected.

#### `security.require_https`

When enabled, `$link->url` always uses `https://` and the verification route rejects requests that are not made over HTTPS. Behind a load balancer or reverse proxy, make sure Laravel's `TrustProxies` middleware is configured so HTTPS requests are detected.

### Rate Limiting

```php
// Set a value to 0 to disable that limit
'rate_limit' => [
    // Magic links generated per email address per hour
    'issue_per_email_per_hour' => (int) env('ONECLICKLOGIN_RATE_ISSUE_PER_EMAIL_PER_HOUR', 5),

    // Verification attempts per client (IP address + user agent) per minute
    'consume_per_ip_per_min' => (int) env('ONECLICKLOGIN_RATE_CONSUME_PER_IP_PER_MIN', 20),
],
```

- `issue_per_email_per_hour` is applied by `OneClickLogin::for(...)->generate()`. Exceeding it throws an exception (`Rate limit exceeded for email: ...`). Use `->skipRateLimit()` to bypass it for a single link.
- `consume_per_ip_per_min` is applied by the `RateLimitMagicLinks` middleware on the verification route. Exceeding it returns a `429` JSON response with a `retry_after` value. The counter is reset after a successful login.

When you use the `RateLimitMagicLinks` middleware on your own routes, you can still pass explicit values (`RateLimitMagicLinks::class.':10,5'` = 10 attempts per 5 minutes); without parameters it uses `consume_per_ip_per_min`.

### Delivery (Notifications)

```php
// Notification class used by send() for each delivery channel
'notifications' => [
    'mail' => env('ONECLICKLOGIN_MAIL_NOTIFICATION', 'Grazulex\OneClickLogin\Notifications\MagicLinkMail'),
    'sms' => env('ONECLICKLOGIN_SMS_NOTIFICATION', 'Grazulex\OneClickLogin\Notifications\MagicLinkSms'),
],

// Notification channel used by the package SMS notification
'sms_channel' => env('ONECLICKLOGIN_SMS_CHANNEL', 'vonage'),
```

- Each key of `notifications` is a channel name accepted by `->via(...)`; its value is a notification class receiving the `MagicLink` as constructor argument. You can add your own keys (e.g. `'slack' => App\Notifications\SlackMagicLink::class`).
- When a configured class does not exist, the package notification of that channel is used. Configurations published by earlier versions point to `App\Notifications\MagicLinkMail` / `App\Notifications\MagicLinkSms`: they keep working with the shipped notifications until you create those classes.
- `sms_channel` is the channel returned by `MagicLinkSms::via()` (`vonage`, `twilio`, or a custom channel class). The SMS channel package is not included with OneClickLogin: install it separately.

See [API Reference › Notifications](API-Reference#notifications) for details.

## Environment Variables

```env
# Basic Configuration
ONECLICKLOGIN_TTL_MINUTES=15
ONECLICKLOGIN_SIGNED_ROUTE_NAME=magic-link.verify
ONECLICKLOGIN_GUARD=web
ONECLICKLOGIN_USER_MODEL="App\Models\User"
ONECLICKLOGIN_EMAIL_FIELD=email
ONECLICKLOGIN_DEFAULT_REDIRECT_URL=/dashboard
ONECLICKLOGIN_REDIRECT_ON_INVALID="/login?invalid=1"

# Binding
ONECLICKLOGIN_IP_BINDING=false
ONECLICKLOGIN_DEVICE_BINDING=false

# New device alert
ONECLICKLOGIN_NEW_DEVICE_ALERT=false
ONECLICKLOGIN_NEW_DEVICE_NOTIFICATION="Grazulex\OneClickLogin\Notifications\NewDeviceLogin"
ONECLICKLOGIN_NEW_DEVICE_ALERT_ON_FIRST_LOGIN=false
ONECLICKLOGIN_NEW_DEVICE_REMEMBER_DAYS=90
ONECLICKLOGIN_NEW_DEVICE_CACHE_STORE=

# Security
ONECLICKLOGIN_HASH_ALGORITHM=sha256
ONECLICKLOGIN_LEGACY_TOKEN_SCAN=true
ONECLICKLOGIN_TOKEN_LENGTH=32
ONECLICKLOGIN_SIGNED_URLS=false
ONECLICKLOGIN_REQUIRE_HTTPS=false

# Rate Limiting (0 disables a limit)
ONECLICKLOGIN_RATE_ISSUE_PER_EMAIL_PER_HOUR=5
ONECLICKLOGIN_RATE_CONSUME_PER_IP_PER_MIN=20

# Delivery
ONECLICKLOGIN_MAIL_NOTIFICATION="Grazulex\OneClickLogin\Notifications\MagicLinkMail"
ONECLICKLOGIN_SMS_NOTIFICATION="Grazulex\OneClickLogin\Notifications\MagicLinkSms"
ONECLICKLOGIN_SMS_CHANNEL=vonage
```

## Upgrade Notes: Renamed and Removed Keys

Some keys were documented but not (or wrongly) read by earlier versions. They are now wired as described above.

| Key | Status |
|-----|--------|
| `rate_limiting.enabled`, `rate_limiting.max_attempts`, `rate_limiting.decay_minutes` | **Deprecated**, replaced by `rate_limit.issue_per_email_per_hour`. Still honored when present in your configuration (`enabled => false` disables link generation rate limiting). |
| `route_name` | **Deprecated**, replaced by `signed_route_name`. Still honored when set and the route exists. |
| `login_redirect_url` | **Deprecated**, replaced by `redirect_on_invalid`. Still honored when set. |
| `max_uses` | **Removed**: links are single-use. The key was never applied. |
| `enable_otp_step_up`, `otp_provider` | **Removed**: OTP step-up is not provided by the package. The keys were never applied. |

Behavior changes to review when upgrading:

- Rejected links now redirect to `redirect_on_invalid` (default `/login?invalid=1`) instead of the `login` named route.
- The verification route is limited to `rate_limit.consume_per_ip_per_min` attempts per minute (previously a fixed 10 attempts per 5 minutes).
- New links are hashed with `security.hash_algorithm` (`sha256` by default) instead of the application's default hasher. Existing links remain valid.
- Links are now found through the indexed `token_lookup` column. Existing installations should publish and run the upgrade migration (see [Installation](Installation#upgrading-adding-the-token_lookup-column)); until then the package keeps working with the previous lookup.
- If your published configuration file sets `security.signed_urls` or `security.require_https` to `true`, these protections are now enforced.

## Configuration Validation

You can validate your configuration (user model, email field, TTL, token length, redirect URLs, hash algorithm, database):

```bash
php artisan oneclicklogin:validate
```

## Next Steps

- [API Reference](API-Reference) - Complete API documentation
- [Console Commands](Console-Commands) - CLI tools and helpers
- [Link Creation Options](Link-Creation-Options) - Advanced link generation
- [Examples](Examples-SPA) - Real-world usage examples

---

💡 **Quick Links**: [Home](Home) | [Installation](Installation) | [Quick Start](Quick-Start) | [API Reference](API-Reference) | [Examples](Examples-SPA) | [FAQ](FAQ)

🔗 **Version**: v1.0.x | **License**: [MIT](https://github.com/Grazulex/laravel-oneclicklogin/blob/main/LICENSE) | **Maintained by**: [Grazulex](https://github.com/Grazulex)
