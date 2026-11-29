# API Reference

This document provides a comprehensive reference for the Laravel OneClickLogin package API.

## Table of Contents

- [Facades](#facades)
- [Services](#services)
- [Notifications](#notifications)
- [Models](#models)
- [Events](#events)
- [HTTP Endpoints](#http-endpoints)
- [Console Commands](#console-commands)

## Facades

### OneClickLogin Facade

The main facade for interacting with the magic link system.

```php
use Grazulex\OneClickLogin\Facades\OneClickLogin;
```

#### Methods

##### `for(string $email): MagicLinkBuilder`

Creates a new magic link builder for the specified email address.

**Parameters:**
- `$email` (string): The email address to create the magic link for

**Returns:** `MagicLinkBuilder` instance

**Example:**
```php
$builder = OneClickLogin::for('user@example.com');
```

##### `to(object $notifiable): MagicLinkBuilder`

Creates a builder for a recipient (typically a user using the `Notifiable` trait). The link email is the recipient mail route (`routeNotificationFor('mail')`), or its `email_field` attribute. `send()` then notifies the recipient.

**Parameters:**
- `$notifiable` (object): The recipient of the link

**Returns:** `MagicLinkBuilder` instance

**Throws:** `InvalidArgumentException` when no email address can be resolved

**Example:**
```php
$link = OneClickLogin::to($user)->via('mail')->send();
```

##### `consume(string $token): MagicLinkConsumer`

Creates a consumer for verifying and consuming magic links.

**Parameters:**
- `$token` (string): The magic link token to consume

**Returns:** `MagicLinkConsumer` instance

**Example:**
```php
$consumer = OneClickLogin::consume($token);
```

##### `cleanup(): int`

Removes all expired magic links from the database.

**Returns:** `int` - Number of deleted records

**Example:**
```php
$deletedCount = OneClickLogin::cleanup();
```

##### `stats(): array`

Returns statistics about magic links.

**Returns:** `array` - Statistics data

**Example:**
```php
$stats = OneClickLogin::stats();
// Returns: ['total' => 150, 'active' => 25, 'expired' => 125]
```

## MagicLinkBuilder

The builder class for creating and configuring magic links.

### Methods

##### `redirectTo(string $url): self`

Sets the redirect URL after successful authentication.

**Parameters:**
- `$url` (string): The URL to redirect to

**Returns:** `MagicLinkBuilder` instance for chaining

**Example:**
```php
$link = OneClickLogin::for('user@example.com')
    ->redirectTo('/dashboard')
    ->generate();
```

##### `expiresInMinutes(int $minutes): self`

Sets the expiration time in minutes.

**Parameters:**
- `$minutes` (int): Number of minutes until expiration

**Returns:** `MagicLinkBuilder` instance for chaining

**Example:**
```php
$link = OneClickLogin::for('user@example.com')
    ->expiresInMinutes(30)
    ->generate();
```

##### `expiresInHours(int $hours): self`

Sets the expiration time in hours.

**Parameters:**
- `$hours` (int): Number of hours until expiration

**Returns:** `MagicLinkBuilder` instance for chaining

##### `expiresAt(Carbon $dateTime): self`

Sets the exact expiration date and time.

**Parameters:**
- `$dateTime` (Carbon): Exact expiration timestamp

**Returns:** `MagicLinkBuilder` instance for chaining

##### `withMeta(array $meta): self`

Adds metadata to the magic link.

**Parameters:**
- `$meta` (array): Metadata array

**Returns:** `MagicLinkBuilder` instance for chaining

**Example:**
```php
$link = OneClickLogin::for('user@example.com')
    ->withMeta(['source' => 'mobile_app', 'campaign' => 'summer2024'])
    ->generate();
```

##### `withContext(array $context): self`

Adds context data to the magic link.

**Parameters:**
- `$context` (array): Context data array

**Returns:** `MagicLinkBuilder` instance for chaining

##### `bindToIp(?string $ip = null): self`

Binds the magic link to a specific IP address. The link can then only be consumed from that IP address. Links generated during an HTTP request are bound automatically when `ip_binding` is enabled.

**Parameters:**
- `$ip` (string|null): IP address to bind to (null for current request IP)

**Returns:** `MagicLinkBuilder` instance for chaining

##### `bindToDevice(?string $userAgent = null): self`

Binds the magic link to a device (user agent). The link can then only be consumed with the same user agent. Links generated during an HTTP request are bound automatically when `device_binding` is enabled.

**Parameters:**
- `$userAgent` (string|null): User agent to bind to (null for current request user agent)

**Returns:** `MagicLinkBuilder` instance for chaining

##### `skipRateLimit(): self`

Bypasses the `rate_limit.issue_per_email_per_hour` limit for this link.

**Returns:** `MagicLinkBuilder` instance for chaining

##### `generate(): MagicLink`

Generates and saves the magic link.

**Returns:** `MagicLink` model instance

**Throws:** `Exception` when `rate_limit.issue_per_email_per_hour` is exceeded, `InvalidArgumentException` when `security.hash_algorithm` is not supported

**Example:**
```php
$link = OneClickLogin::for('user@example.com')
    ->redirectTo('/dashboard')
    ->expiresInMinutes(15)
    ->generate();
```

##### `to(object $notifiable): self`

Sets the recipient notified by `send()`. Without a recipient, `send()` emails the link to the builder email address (on-demand notification).

**Returns:** `MagicLinkBuilder` instance for chaining

##### `via(string|array ...$channels): self`

Sets the delivery channels used by `send()`: `mail` (default), `sms`, or any other key of the `notifications` configuration.

**Returns:** `MagicLinkBuilder` instance for chaining

**Throws:** `InvalidArgumentException` when no channel is given

```php
OneClickLogin::to($user)->via('mail', 'sms')->send();
OneClickLogin::to($user)->via(['mail', 'sms'])->send();
```

##### `send(): MagicLink`

Generates the magic link (like `generate()`) and delivers it through each selected channel, using the notification class configured under `notifications.<channel>`. The delivery configuration is checked before the link is created, so a misconfiguration never leaves an unsent link behind.

**Returns:** `MagicLink` model instance

**Throws:**
- `InvalidArgumentException` when a channel has no notification class, the configured class does not extend `Illuminate\Notifications\Notification`, or a channel other than `mail` is used without a notifiable recipient (`to($user)`)
- `Exception` when `rate_limit.issue_per_email_per_hour` is exceeded (nothing is sent)

**Example:**
```php
// Email to a plain address
OneClickLogin::for('user@example.com')
    ->redirectTo('/dashboard')
    ->send();

// SMS to a user (requires an SMS notification channel)
OneClickLogin::to($user)
    ->via('sms')
    ->expiresInMinutes(10)
    ->send();
```

## Notifications

The package ships the notifications used by `send()`. Each one receives the `MagicLink` as constructor argument and exposes `$link`, `$url` (captured at creation, since the plain token is never stored) and `$expiresAt`.

### `Grazulex\OneClickLogin\Notifications\MagicLinkMail`

Default class of `notifications.mail`. Sends a mail message with a "Log in" button, the link lifetime in minutes and a single-use notice. Its texts go through `__()`, so they can be translated with JSON translation files. `toArray()` (database channel) returns the email and the expiration only, never the URL.

### `Grazulex\OneClickLogin\Notifications\MagicLinkSms`

Default class of `notifications.sms`. Sends a short text containing the link through the channel set in `sms_channel` (`vonage` by default). The SMS channel package is not included: install the one you use (e.g. `laravel/vonage-notification-channel` or `laravel-notification-channels/twilio`) and give your notifiable the matching route (`routeNotificationForVonage()`, `routeNotificationForTwilio()`...). The text is available from `toSms()`, `toVonage()` and `toTwilio()`.

### Custom notifications

Point `notifications.mail`, `notifications.sms`, or a new key, to your own class. Extending `Grazulex\OneClickLogin\Notifications\MagicLinkNotification` gives you `$url`, `$expiresAt` and `minutesRemaining()`:

```php
namespace App\Notifications;

use Grazulex\OneClickLogin\Notifications\MagicLinkNotification;
use Illuminate\Notifications\Messages\MailMessage;

class BrandedMagicLink extends MagicLinkNotification
{
    public function via(object $notifiable): array
    {
        return ['mail'];
    }

    public function toMail(object $notifiable): MailMessage
    {
        return (new MailMessage())
            ->subject('Sign in to Acme')
            ->action('Sign in', $this->url);
    }
}
```

```php
// config/oneclicklogin.php
'notifications' => [
    'mail' => App\Notifications\BrandedMagicLink::class,
    'sms' => Grazulex\OneClickLogin\Notifications\MagicLinkSms::class,
    'slack' => App\Notifications\SlackMagicLink::class, // ->via('slack')
],
```

When a configured class does not exist (for instance the former `App\Notifications\MagicLinkMail` default left in a published configuration), the package notification of that channel is used.

> Queued notifications: the URL is stored in the notification when it is created, so a subclass implementing `ShouldQueue` still delivers a working link.

### New device alert

When `new_device_alert.enabled` is `true` (see [Configuration › New Device Alert](Configuration#new-device-alert)), the `Grazulex\OneClickLogin\Listeners\NotifyNewDeviceLogin` listener handles the `Grazulex\OneClickLogin\Events\MagicLinkUsed` event (`$magicLink`, `$ipAddress`, `$userAgent`) and sends a notification when the link was consumed from an IP address or a user agent never seen for its email address. The listener is registered by the package: do not register it again in your application.

#### `Grazulex\OneClickLogin\Notifications\NewDeviceLogin`

Default class of `new_device_alert.notification`. Sends a mail message with the time of the login, the IP address and the user agent (stripped of markup characters and shortened, since it is chosen by the client). Its texts go through `__()`.

| Property | Type | Description |
|----------|------|-------------|
| `$link` | `MagicLink` | The consumed link |
| `$ipAddress` | `string\|null` | IP address the link was consumed from |
| `$userAgent` | `string\|null` | User agent the link was consumed with |
| `$unknown` | `array` | What was not recognized: `['ip']`, `['user_agent']` or both |
| `$loggedInAt` | `CarbonInterface` | When the link was consumed |

`toArray()` (database channel) returns `email`, `ip_address`, `user_agent`, `unknown` and `logged_in_at`.

To customize the alert, extend the class (or write any notification with the same constructor arguments) and set it in the configuration:

```php
namespace App\Notifications;

use Grazulex\OneClickLogin\Notifications\NewDeviceLogin;

class SuspiciousLogin extends NewDeviceLogin
{
    public function via(object $notifiable): array
    {
        return ['mail', 'database'];
    }
}
```

```php
// config/oneclicklogin.php
'new_device_alert' => [
    'enabled' => true,
    'notification' => App\Notifications\SuspiciousLogin::class,
],
```

## MagicLinkConsumer

The consumer class for verifying and consuming magic links.

### Methods

##### `isValid(): bool`

Checks if the magic link is valid (exists and not expired).

**Returns:** `bool` - True if valid

**Example:**
```php
$consumer = OneClickLogin::consume($token);
if ($consumer->isValid()) {
    // Link is valid
}
```

##### `canUse(): bool`

Checks if the magic link can be used (valid and not already consumed).

**Returns:** `bool` - True if can be used

##### `allowsClient(?string $ip, ?string $userAgent): bool`

Checks if the given client satisfies the IP and device bindings of the link. `consume()` returns `null` when it does not.

**Returns:** `bool` - True if the client may use the link

##### `isExpired(): bool`

Checks if the magic link has expired.

**Returns:** `bool` - True if expired

##### `getRemainingUses(): int`

Gets the number of remaining uses for the magic link.

**Returns:** `int` - Number of remaining uses

##### `getLink(): MagicLink|null`

Gets the underlying magic link model.

**Returns:** `MagicLink|null` - The magic link model or null if not found

##### `consume(): MagicLink`

Consumes the magic link and marks it as used.

**Returns:** `MagicLink` - The consumed magic link

**Throws:** `MagicLinkException` if link cannot be consumed

**Example:**
```php
$consumer = OneClickLogin::consume($token);
if ($consumer->isValid() && $consumer->canUse()) {
    $link = $consumer->consume();
    // Authenticate the user
    Auth::loginUsingId($link->user_id);
}
```

## Models

### MagicLink

The Eloquent model representing a magic link.

#### Properties

- `id` (int): Primary key
- `email` (string): Email address associated with the link
- `token_hash` (string): Hashed token (see `security.hash_algorithm`)
- `token_lookup` (string|null): Indexed SHA-256 of the token, used to find the link in a single query (`null` for links created before the column existed)
- `redirect_url` (string): URL to redirect after authentication
- `expires_at` (Carbon): Expiration timestamp
- `used_at` (Carbon|null): Timestamp when link was used (links are single-use)
- `ip_address` (string|null): Bound IP address before use, IP address of the consuming request after use
- `user_agent` (string|null): Bound user agent before use, user agent of the consuming request after use
- `context` (array|null): Context data (JSON)
- `meta` (array|null): Metadata (JSON)
- `created_at` (Carbon): Creation timestamp
- `updated_at` (Carbon): Last update timestamp

#### Methods

##### `$link->url` (string attribute)

The full URL for the magic link, available right after `generate()` (the plain token is not stored). Built from the `signed_route_name` route, signed when `security.signed_urls` is enabled and using `https://` when `security.require_https` is enabled.

**Returns:** `string` - The complete magic link URL

##### `MagicLink::findByToken(string $token, ?Builder $query = null): ?MagicLink` (static)

Finds the link matching a plain token, optionally within a query (e.g. active links only). The link is located with one indexed query on `token_lookup`, then its hash is verified once. Links created before `token_lookup` existed are still found when `security.legacy_token_scan` is enabled.

##### `MagicLink::lookupFor(string $token): string` (static)

Returns the lookup identifier (SHA-256) stored in `token_lookup` for a plain token.

##### `MagicLink::supportsTokenLookup(): bool` (static)

Whether the `magic_links` table has the `token_lookup` column (i.e. the upgrade migration has been run). `MagicLink::flushTokenLookupCache()` forgets the cached detection.

##### `isExpired(): bool`

Checks if the magic link has expired.

**Returns:** `bool` - True if expired

##### `canUse(): bool`

Checks if the magic link can still be used.

**Returns:** `bool` - True if can be used

##### `use(): self`

Marks the magic link as used.

**Returns:** `MagicLink` - The updated model

##### `getUser(): User|null`

Gets the associated user model.

**Returns:** `User|null` - The user or null if not found

## Events

### MagicLinkGenerated

Fired when a magic link is generated.

**Properties:**
- `email` (string): Email address
- `token` (string): Plain token
- `expiresAt` (Carbon): Expiration time
- `redirectUrl` (string): Redirect URL
- `meta` (array): Metadata

### MagicLinkConsumed

Fired when a magic link is successfully consumed.

**Properties:**
- `email` (string): Email address
- `link` (MagicLink): The consumed link
- `user` (User|null): The authenticated user
- `ipAddress` (string): IP address of consumption

### MagicLinkExpired

Fired when an expired magic link is accessed.

**Properties:**
- `email` (string): Email address
- `token` (string): Token that was expired
- `expiredAt` (Carbon): When it expired

### RateLimitExceeded

Fired when rate limiting is triggered.

**Properties:**
- `email` (string): Email address
- `ipAddress` (string): IP address
- `attempts` (int): Number of attempts

## HTTP Endpoints

### GET /auth/magic-link/{token}

Consumes a magic link and authenticates the user.

**Parameters:**
- `token` (string): The magic link token

**Responses:**
- `302`: Redirect to success URL if valid
- `400`: Bad request if invalid token
- `410`: Gone if expired token
- `429`: Too many requests if rate limited

**Example:**
```
GET /auth/magic-link/abc123def456ghi789...
```

## Services

### MagicLinkService

The core service class for magic link operations.

#### Methods

##### `generate(string $email, array $options = []): MagicLink`

Generates a new magic link.

##### `consume(string $token): MagicLinkConsumer`

Creates a consumer for the given token.

##### `cleanup(): int`

Removes expired magic links.

##### `getStats(): array`

Returns usage statistics.

### RateLimitService

Handles rate limiting for magic link requests.

#### Methods

##### `attempt(string $key): bool`

Attempts to perform an action within rate limits.

##### `remaining(string $key): int`

Gets remaining attempts for a key.

##### `reset(string $key): void`

Resets the rate limit for a key.

## Exception Classes

### MagicLinkException

Base exception class for magic link operations.

### TokenNotFoundException

Thrown when a token is not found.

### TokenExpiredException

Thrown when a token has expired.

### TokenAlreadyUsedException

Thrown when a token has already been consumed.

### RateLimitExceededException

Thrown when rate limits are exceeded.

## Usage Examples

### Basic Link Generation

```php
use Grazulex\OneClickLogin\Facades\OneClickLogin;

$link = OneClickLogin::for('user@example.com')
    ->redirectTo('/dashboard')
    ->expiresInMinutes(15)
    ->generate();

$url = $link->getUrl();
```

### Advanced Link with Metadata

```php
$link = OneClickLogin::for('admin@example.com')
    ->redirectTo('/admin/panel')
    ->expiresInHours(1)
    ->withMeta([
        'source' => 'admin_invitation',
        'invited_by' => auth()->id(),
        'role' => 'admin'
    ])
    ->bindToIp()
    ->generate();
```

### Consuming a Link

```php
$consumer = OneClickLogin::consume($token);

if (!$consumer->isValid()) {
    abort(400, 'Invalid magic link');
}

if (!$consumer->canUse()) {
    abort(410, 'Magic link already used');
}

$link = $consumer->consume();
$user = $link->getUser();

Auth::login($user);
return redirect($link->redirect_url);
```

### Event Listeners

```php
use Grazulex\OneClickLogin\Events\MagicLinkConsumed;

Event::listen(MagicLinkConsumed::class, function ($event) {
    Log::info('Magic link used', [
        'email' => $event->email,
        'ip' => $event->ipAddress,
        'timestamp' => now()
    ]);
});
```

---

💡 **Quick Links**: [Home](Home) | [Installation](Installation) | [Quick Start](Quick-Start) | [API Reference](API-Reference) | [Examples](Examples-SPA) | [FAQ](FAQ)

🔗 **Version**: v1.0.x | **License**: [MIT](https://github.com/Grazulex/laravel-oneclicklogin/blob/main/LICENSE) | **Maintained by**: [Grazulex](https://github.com/Grazulex)
