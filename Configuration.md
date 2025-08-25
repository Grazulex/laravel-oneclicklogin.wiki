# Configuration

Laravel OneClickLogin provides extensive configuration options to customize the package behavior for your specific needs.

## Configuration File

The main configuration file is located at `config/oneclicklogin.php`. You can publish it using:

```bash
php artisan vendor:publish --provider="Grazulex\OneClickLogin\OneClickLoginServiceProvider" --tag="config"
```

## Available Configuration Options

### Basic Settings

```php
<?php

return [
    // Time-to-live for magic links in minutes
    'ttl_minutes' => env('ONECLICKLOGIN_TTL_MINUTES', 15),

    // Maximum number of uses per magic link
    'max_uses' => env('ONECLICKLOGIN_MAX_USES', 1),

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
];
```

### Database Configuration

```php
// Database settings
'database' => [
    // Table name for magic links
    'table_name' => env('ONECLICKLOGIN_TABLE_NAME', 'magic_links'),
    
    // Connection to use (null for default)
    'connection' => env('ONECLICKLOGIN_DB_CONNECTION', null),
    
    // Prefix for table names
    'prefix' => env('ONECLICKLOGIN_TABLE_PREFIX', ''),
],
```

### Security Configuration

```php
// Security features
'security' => [
    // Bind magic links to IP address
    'ip_binding' => env('ONECLICKLOGIN_IP_BINDING', false),
    
    // Bind magic links to user agent
    'device_binding' => env('ONECLICKLOGIN_DEVICE_BINDING', false),
    
    // Use signed URLs for additional security
    'signed_urls' => env('ONECLICKLOGIN_SIGNED_URLS', true),
    
    // Hash algorithm for tokens
    'hash_algorithm' => env('ONECLICKLOGIN_HASH_ALGORITHM', 'sha256'),
    
    // Token length (characters)
    'token_length' => env('ONECLICKLOGIN_TOKEN_LENGTH', 64),
],
```

### Rate Limiting

```php
// Rate limiting configuration
'rate_limiting' => [
    // Enable rate limiting
    'enabled' => env('ONECLICKLOGIN_RATE_LIMIT_ENABLED', true),
    
    // Maximum attempts per time window
    'max_attempts' => env('ONECLICKLOGIN_MAX_ATTEMPTS', 5),
    
    // Time window in minutes
    'decay_minutes' => env('ONECLICKLOGIN_DECAY_MINUTES', 60),
    
    // Rate limit key (ip, email, or custom)
    'key_generator' => env('ONECLICKLOGIN_RATE_LIMIT_KEY', 'ip'),
    
    // Custom rate limit message
    'message' => 'Too many magic link requests. Please try again later.',
],
```

### Cleanup Configuration

```php
// Automatic cleanup of expired links
'cleanup' => [
    // Enable automatic cleanup
    'enabled' => env('ONECLICKLOGIN_CLEANUP_ENABLED', true),
    
    // Cleanup frequency (hourly, daily, weekly)
    'frequency' => env('ONECLICKLOGIN_CLEANUP_FREQUENCY', 'daily'),
    
    // Delete links after this many days
    'delete_after_days' => env('ONECLICKLOGIN_DELETE_AFTER_DAYS', 7),
    
    // Cleanup batch size
    'batch_size' => env('ONECLICKLOGIN_CLEANUP_BATCH_SIZE', 1000),
],
```

### Logging & Events

```php
// Logging configuration
'logging' => [
    // Enable logging
    'enabled' => env('ONECLICKLOGIN_LOGGING_ENABLED', true),
    
    // Log channel to use
    'channel' => env('ONECLICKLOGIN_LOG_CHANNEL', 'default'),
    
    // Log level (debug, info, warning, error)
    'level' => env('ONECLICKLOGIN_LOG_LEVEL', 'info'),
    
    // Include IP addresses in logs
    'include_ip' => env('ONECLICKLOGIN_LOG_INCLUDE_IP', false),
    
    // Include user agents in logs
    'include_user_agent' => env('ONECLICKLOGIN_LOG_INCLUDE_USER_AGENT', false),
],

// Event configuration
'events' => [
    // Enable event broadcasting
    'enabled' => env('ONECLICKLOGIN_EVENTS_ENABLED', true),
    
    // Events to fire
    'fire' => [
        'link_generated' => true,
        'link_consumed' => true,
        'link_expired' => true,
        'rate_limit_exceeded' => true,
    ],
],
```

### Routes & Middleware

```php
// Route configuration
'routes' => [
    // Route prefix
    'prefix' => env('ONECLICKLOGIN_ROUTE_PREFIX', 'auth'),
    
    // Route name prefix
    'name_prefix' => env('ONECLICKLOGIN_ROUTE_NAME_PREFIX', 'magic-link'),
    
    // Middleware to apply to routes
    'middleware' => ['web', 'throttle:60,1'],
    
    // Custom route parameters
    'parameters' => [
        'token' => '[a-zA-Z0-9]{64}',
    ],
],
```

### Multi-Tenant Support

```php
// Multi-tenant configuration
'multi_tenant' => [
    // Enable multi-tenant support
    'enabled' => env('ONECLICKLOGIN_MULTI_TENANT_ENABLED', false),
    
    // Tenant identifier field
    'tenant_field' => env('ONECLICKLOGIN_TENANT_FIELD', 'tenant_id'),
    
    // Tenant scope callback
    'scope_callback' => null,
],
```

## Environment Variables

You can customize behavior using environment variables in your `.env` file:

```env
# Basic Configuration
ONECLICKLOGIN_TTL_MINUTES=15
ONECLICKLOGIN_MAX_USES=1
ONECLICKLOGIN_GUARD=web
ONECLICKLOGIN_USER_MODEL="App\Models\User"
ONECLICKLOGIN_EMAIL_FIELD=email
ONECLICKLOGIN_DEFAULT_REDIRECT_URL=/dashboard

# Security
ONECLICKLOGIN_IP_BINDING=false
ONECLICKLOGIN_DEVICE_BINDING=false
ONECLICKLOGIN_SIGNED_URLS=true
ONECLICKLOGIN_HASH_ALGORITHM=sha256
ONECLICKLOGIN_TOKEN_LENGTH=64

# Rate Limiting
ONECLICKLOGIN_RATE_LIMIT_ENABLED=true
ONECLICKLOGIN_MAX_ATTEMPTS=5
ONECLICKLOGIN_DECAY_MINUTES=60
ONECLICKLOGIN_RATE_LIMIT_KEY=ip

# Cleanup
ONECLICKLOGIN_CLEANUP_ENABLED=true
ONECLICKLOGIN_CLEANUP_FREQUENCY=daily
ONECLICKLOGIN_DELETE_AFTER_DAYS=7

# Logging
ONECLICKLOGIN_LOGGING_ENABLED=true
ONECLICKLOGIN_LOG_CHANNEL=default
ONECLICKLOGIN_LOG_LEVEL=info
```

## Advanced Configuration Examples

### Custom User Provider

```php
<?php

// config/oneclicklogin.php
return [
    'user_provider' => function ($email) {
        // Custom logic to find user
        return User::where('email', $email)
            ->where('status', 'active')
            ->first();
    },
];
```

### Custom Rate Limit Key Generator

```php
<?php

// config/oneclicklogin.php
return [
    'rate_limiting' => [
        'key_generator' => function ($request) {
            // Custom rate limiting key
            return 'magic-link:' . $request->input('email');
        },
    ],
];
```

### Custom Redirect Logic

```php
<?php

// config/oneclicklogin.php
return [
    'redirect_callback' => function ($user, $link) {
        // Custom redirect logic based on user role
        if ($user->hasRole('admin')) {
            return '/admin/dashboard';
        }
        
        return $link->redirect_url ?: '/dashboard';
    },
];
```

### Custom Token Generator

```php
<?php

// config/oneclicklogin.php
return [
    'token_generator' => function () {
        // Custom token generation
        return Str::random(128);
    },
];
```

## Configuration Validation

The package validates configuration on boot. You can also manually validate:

```bash
# Validate configuration
php artisan config:show oneclicklogin

# Clear and rebuild configuration cache
php artisan config:clear
php artisan config:cache
```

## Performance Considerations

### Database Optimization

```php
// config/oneclicklogin.php
return [
    'database' => [
        // Use read replicas for checking tokens
        'read_connection' => 'mysql_read',
        
        // Use write connection for creating/updating
        'write_connection' => 'mysql_write',
        
        // Index configuration
        'indexes' => [
            'token_hash' => true,
            'email' => true,
            'expires_at' => true,
            'composite' => ['email', 'expires_at'],
        ],
    ],
];
```

### Caching Configuration

```php
// config/oneclicklogin.php
return [
    'cache' => [
        // Enable configuration caching
        'enabled' => env('ONECLICKLOGIN_CACHE_ENABLED', true),
        
        // Cache store to use
        'store' => env('ONECLICKLOGIN_CACHE_STORE', 'redis'),
        
        // Cache TTL in minutes
        'ttl' => env('ONECLICKLOGIN_CACHE_TTL', 60),
        
        // Cache key prefix
        'prefix' => 'oneclicklogin:',
    ],
];
```

## Next Steps

- [API Reference](API-Reference) - Complete API documentation
- [Console Commands](Console-Commands) - CLI tools and helpers
- [Link Creation Options](Link-Creation-Options) - Advanced link generation
- [Examples](Examples-SPA) - Real-world usage examples

---

💡 **Quick Links**: [Home](Home) | [Installation](Installation) | [Quick Start](Quick-Start) | [API Reference](API-Reference) | [Examples](Examples-SPA) | [FAQ](FAQ)

🔗 **Version**: v1.0.x | **License**: [MIT](https://github.com/Grazulex/laravel-oneclicklogin/blob/main/LICENSE) | **Maintained by**: [Grazulex](https://github.com/Grazulex)
