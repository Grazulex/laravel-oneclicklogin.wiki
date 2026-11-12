# Installation

## System Requirements

Before installing Laravel OneClickLogin, ensure your system meets these requirements:

- **PHP**: 8.3 or higher
- **Laravel**: 11.0+ or 12.0+
- **Database**: MySQL 5.7+, PostgreSQL 10+, SQLite 3.8+, or SQL Server 2017+
- **Extensions**: BCMath, OpenSSL, PDO, Mbstring, Tokenizer, XML

## Installation Steps

### 1. Install via Composer

```bash
composer require grazulex/laravel-oneclicklogin
```

### 2. Publish Configuration (Optional)

The package auto-discovers in Laravel 11+, but you can publish the configuration file:

```bash
php artisan vendor:publish --provider="Grazulex\OneClickLogin\OneClickLoginServiceProvider" --tag="config"
```

This creates `config/oneclicklogin.php` with all available options.

### 3. Run Migrations

```bash
php artisan migrate
```

This creates the `magic_links` table with the following structure:

```sql
CREATE TABLE magic_links (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    token_hash VARCHAR(255) NOT NULL,
    token_lookup VARCHAR(64) NULL,
    redirect_url VARCHAR(255) NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    used_at TIMESTAMP NULL,
    ip_address VARCHAR(45) NULL,
    user_agent TEXT NULL,
    context JSON NULL,
    meta JSON NULL,
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL,
    INDEX idx_email (email),
    INDEX idx_token_hash (token_hash),
    INDEX idx_token_lookup (token_lookup),
    INDEX idx_expires_at (expires_at)
);
```

`token_lookup` holds the SHA-256 of the token, whatever `security.hash_algorithm` is: a link is found with a single indexed query instead of checking every bcrypt/argon2id hash.

#### Upgrading: adding the `token_lookup` column

If your `magic_links` table was created by an earlier version, publish and run the upgrade migration:

```bash
php artisan vendor:publish --provider="Grazulex\OneClickLogin\OneClickLoginServiceProvider" --tag="oneclicklogin-upgrade-migrations"
php artisan migrate
```

The migration only adds the column when it is missing. Until it is run, the package keeps working as before (the column is detected automatically). Links created before the upgrade remain valid; see `security.legacy_token_scan` in [Configuration](Configuration).

### 4. Environment Configuration

Add these optional environment variables to your `.env` file:

```env
# Magic Link Configuration
ONECLICKLOGIN_TTL_MINUTES=15
ONECLICKLOGIN_DEFAULT_REDIRECT_URL=/dashboard
ONECLICKLOGIN_REDIRECT_ON_INVALID="/login?invalid=1"

# Rate Limiting
ONECLICKLOGIN_RATE_ISSUE_PER_EMAIL_PER_HOUR=5
ONECLICKLOGIN_RATE_CONSUME_PER_IP_PER_MIN=20

# Security Settings
ONECLICKLOGIN_SIGNED_URLS=true
ONECLICKLOGIN_REQUIRE_HTTPS=true
ONECLICKLOGIN_HASH_ALGORITHM=sha256
```

## Post-Installation Setup

### 1. Configure Your User Model

If you're using a custom user model, update your configuration:

```php
// config/oneclicklogin.php
'user' => [
    'model' => App\Models\User::class,
    'email_field' => 'email',
],
```

### 2. Set Up Routes (Optional)

The package includes default routes, but you can customize them:

```php
// routes/web.php
use Grazulex\OneClickLogin\Http\Controllers\MagicLinkController;

Route::get('/auth/magic-link/{token}', [MagicLinkController::class, 'consume'])
    ->name('magic-link.consume');
```

### 3. Configure Rate Limiting

Customize rate limiting in your configuration:

```php
// config/oneclicklogin.php
'rate_limit' => [
    // Magic links generated per email address per hour (0 disables)
    'issue_per_email_per_hour' => 5,
    // Verification attempts per client per minute (0 disables)
    'consume_per_ip_per_min' => 20,
],
```

### 4. Set Up Automatic Cleanup

Enable automatic cleanup of expired links:

```php
// config/oneclicklogin.php
'cleanup' => [
    'enabled' => true,
    'frequency' => 'daily', // hourly, daily, weekly
    'delete_after_days' => 30,
],
```

### 5. Add to Kernel (Laravel 10 and below)

If using Laravel 10 or below, register the middleware:

```php
// app/Http/Kernel.php
protected $routeMiddleware = [
    // ...
    'magic-link' => \Grazulex\OneClickLogin\Http\Middleware\MagicLinkMiddleware::class,
];
```

## Verification

Verify your installation by running:

```bash
# Check configuration
php artisan config:show oneclicklogin

# Test database connection
php artisan migrate:status

# Generate a test magic link
php artisan magic-link:generate test@example.com --redirect=/dashboard
```

## Troubleshooting Installation

### Common Issues

**1. Migration Errors**
```bash
# Clear cache and retry
php artisan config:clear
php artisan cache:clear
php artisan migrate:fresh
```

**2. Service Provider Not Found**
```bash
# Manually register in config/app.php (Laravel 10 and below)
'providers' => [
    // ...
    Grazulex\OneClickLogin\OneClickLoginServiceProvider::class,
],
```

**3. Configuration Not Found**
```bash
# Re-publish configuration
php artisan vendor:publish --provider="Grazulex\OneClickLogin\OneClickLoginServiceProvider" --tag="config" --force
```

### Database Issues

**MySQL UTF8MB4 Support**
```sql
-- Ensure proper charset
ALTER TABLE magic_links CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

**PostgreSQL JSON Support**
Ensure PostgreSQL 9.3+ for JSON column support.

**SQLite Configuration**
```php
// config/database.php
'sqlite' => [
    'foreign_key_constraints' => true,
],
```

## Next Steps

Once installed, proceed to:

- [Quick Start](Quick-Start) - Basic usage examples
- [Configuration](Configuration) - Detailed configuration options
- [API Reference](API-Reference) - Complete API documentation

---

💡 **Quick Links**: [Home](Home) | [Installation](Installation) | [Quick Start](Quick-Start) | [API Reference](API-Reference) | [Examples](Examples-SPA) | [FAQ](FAQ)

🔗 **Version**: v1.0.x | **License**: [MIT](https://github.com/Grazulex/laravel-oneclicklogin/blob/main/LICENSE) | **Maintained by**: [Grazulex](https://github.com/Grazulex)
