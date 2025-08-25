# Laravel OneClickLogin

Laravel OneClickLogin is a modern, production-ready package that provides seamless magic link authentication for Laravel applications. Send secure, time-limited authentication links via email and authenticate users without passwords.

## 🌟 Key Features

### 🔐 Secure Magic Links
• Time-limited, single-use authentication tokens
• Cryptographically secure token generation
• Built-in protection against replay attacks
• Optional signed URL validation
• Configurable expiration policies

### ⚙️ Highly Configurable
• Custom user models and providers
• Flexible TTL configuration (minutes, hours, days)
• Configurable redirect destinations
• Custom routes and middleware
• Environment-specific settings

### 🛡️ Rate Limiting & Security
• Built-in protection against brute force attacks
• Per-IP and per-user rate limiting
• Token usage tracking and monitoring
• Automatic cleanup of expired links
• Secure token hashing and storage

### 📊 Observability & Events
• Comprehensive logging system
• Real-time event broadcasting
• Usage analytics and metrics
• Audit trails and security monitoring
• Performance tracking and optimization

## 💻 Compatibility

• **Laravel**: 11.x, 12.x
• **PHP**: 8.3+
• **Database**: MySQL, PostgreSQL, SQLite, SQL Server
• **Testing**: PHPUnit/Pest with 100% test coverage

## 🚀 Quick Installation

```bash
composer require grazulex/laravel-oneclicklogin
php artisan vendor:publish --provider="Grazulex\OneClickLogin\OneClickLoginServiceProvider" --tag="config"
php artisan migrate
```

See [Installation](Installation) to get started or [Quick Start](Quick-Start) for quick examples.

---

### 🚀 Getting Started

• [Home](Home) - Package overview and features  
• [Installation](Installation) - Installation and setup  
• [Quick Start](Quick-Start) - Basic usage examples  
• [Configuration](Configuration) - Detailed configuration  
• [Link Creation Options](Link-Creation-Options) - Advanced link generation

### 📚 Usage Guide

• [API Reference](API-Reference) - Complete API reference  
• [Console Commands](Console-Commands) - Command-line interface  
• [Troubleshooting](Troubleshooting) - Common issues and solutions  
• [FAQ](FAQ) - Frequently asked questions

### 📖 Examples

• [E-commerce Platform](Examples-E-commerce) - Online store integration  
• [Single Page Application](Examples-SPA) - SPA and API usage  
• [Multi-Tenant Application](Examples-Multi-Tenant) - Multi-tenant scenarios

### 📖 Resources

• [GitHub Repository](https://github.com/Grazulex/laravel-oneclicklogin)  
• [Packagist](https://packagist.org/packages/grazulex/laravel-oneclicklogin)  
• [Issue Tracker](https://github.com/Grazulex/laravel-oneclicklogin/issues)  
• [Discussions](https://github.com/Grazulex/laravel-oneclicklogin/discussions)

**Current Version**: v1.0.x | **Laravel**: 11.x, 12.x | **PHP**: 8.3+

---

💡 **Quick Links**: [Home](Home) | [Installation](Installation) | [Quick Start](Quick-Start) | [API Reference](API-Reference) | [Examples](Examples-SPA) | [FAQ](FAQ)

🔗 **Version**: v1.0.x | **License**: [MIT](https://github.com/Grazulex/laravel-oneclicklogin/blob/main/LICENSE) | **Maintained by**: [Grazulex](https://github.com/Grazulex)
