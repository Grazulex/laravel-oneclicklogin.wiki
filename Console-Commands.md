# Console Commands

Laravel OneClickLogin provides several Artisan commands to help you manage magic links in your application.

## Table of Contents

- [magic-link:cleanup](#magic-linkcleanup)
- [magic-link:generate](#magic-linkgenerate)
- [magic-link:stats](#magic-linkstats)
- [magic-link:verify](#magic-linkverify)
- [magic-link:revoke](#magic-linkrevoke)
- [magic-link:extend](#magic-linkextend)

## magic-link:cleanup

Removes expired magic links from the database to keep your table clean and optimize performance.

### Usage

```bash
php artisan magic-link:cleanup
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--force` | Skip confirmation prompt | false |
| `--older-than=DAYS` | Only remove links older than specified days | 0 |
| `--dry-run` | Show what would be deleted without actually deleting | false |
| `--batch-size=SIZE` | Number of records to delete per batch | 1000 |

### Examples

```bash
# Remove all expired links (with confirmation)
php artisan magic-link:cleanup

# Remove without confirmation
php artisan magic-link:cleanup --force

# Remove links expired for more than 7 days
php artisan magic-link:cleanup --older-than=7

# See what would be deleted without actually deleting
php artisan magic-link:cleanup --dry-run

# Process in smaller batches
php artisan magic-link:cleanup --batch-size=500
```

### Output

```
Magic Link Cleanup
==================

Found 150 expired magic links to delete.
Are you sure you want to continue? (yes/no) [no]:
> yes

Deleting expired magic links...
✓ Deleted 150 expired magic links in 3 batches
✓ Cleanup completed in 0.25 seconds
```

### Scheduling

Add this to your `app/Console/Kernel.php` to run cleanup automatically:

```php
protected function schedule(Schedule $schedule)
{
    $schedule->command('magic-link:cleanup --force')
             ->daily()
             ->withoutOverlapping();
}
```

## magic-link:generate

Generates a new magic link for testing or administrative purposes.

### Usage

```bash
php artisan magic-link:generate {email}
```

### Arguments

| Argument | Description | Required |
|----------|-------------|----------|
| `email` | Email address to generate link for | Yes |

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--redirect=URL` | Redirect URL after authentication | `/dashboard` |
| `--expires=MINUTES` | Expiration time in minutes | 15 |
| `--max-uses=COUNT` | Maximum number of uses | 1 |
| `--meta=JSON` | JSON metadata to attach | `{}` |
| `--show-url` | Display the full URL instead of just token | false |
| `--qr-code` | Generate QR code for the link | false |

### Examples

```bash
# Generate basic magic link
php artisan magic-link:generate user@example.com

# Generate with custom redirect and expiration
php artisan magic-link:generate admin@example.com --redirect=/admin --expires=60

# Generate with metadata
php artisan magic-link:generate user@example.com --meta='{"source":"cli","admin_id":123}'

# Show full URL
php artisan magic-link:generate user@example.com --show-url

# Generate multiple-use link
php artisan magic-link:generate support@example.com --max-uses=5 --expires=1440

# Generate QR code (requires simplesoftwareio/simple-qrcode)
php artisan magic-link:generate user@example.com --qr-code
```

### Output

```
Magic Link Generated
====================

Email: user@example.com
Token: abc123def456ghi789jkl012mno345pqr678stu901vwx234yzab567cde890fgh123
Expires: 2024-08-25 15:30:00 (in 15 minutes)
Redirect: /dashboard
Max Uses: 1

Full URL: http://localhost:8000/auth/magic-link/abc123def456ghi789jkl012mno345pqr678stu901vwx234yzab567cde890fgh123

✓ Magic link generated successfully!
```

## magic-link:stats

Displays statistics about magic links in your system.

### Usage

```bash
php artisan magic-link:stats
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--format=FORMAT` | Output format (table, json, csv) | table |
| `--period=DAYS` | Show stats for last N days | 30 |
| `--export=FILE` | Export to file | none |

### Examples

```bash
# Show basic statistics
php artisan magic-link:stats

# Show last 7 days
php artisan magic-link:stats --period=7

# Export as JSON
php artisan magic-link:stats --format=json

# Export to file
php artisan magic-link:stats --export=stats.csv --format=csv
```

### Output

```
Magic Link Statistics
=====================

Period: Last 30 days

┌─────────────────────┬─────────┐
│ Metric              │ Value   │
├─────────────────────┼─────────┤
│ Total Links         │ 1,234   │
│ Active Links        │ 45      │
│ Expired Links       │ 1,089   │
│ Used Links          │ 100     │
│ Success Rate        │ 91.2%   │
│ Avg. Usage Time     │ 8.5 min │
│ Most Active Hour    │ 14:00   │
│ Most Active Day     │ Monday  │
└─────────────────────┴─────────┘

Top Email Domains:
┌─────────────────────┬───────┐
│ Domain              │ Count │
├─────────────────────┼───────┤
│ gmail.com           │ 567   │
│ company.com         │ 234   │
│ yahoo.com           │ 123   │
└─────────────────────┴───────┘
```

## magic-link:verify

Verifies the status of a specific magic link token.

### Usage

```bash
php artisan magic-link:verify {token}
```

### Arguments

| Argument | Description | Required |
|----------|-------------|----------|
| `token` | Magic link token to verify | Yes |

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--show-details` | Show detailed information | false |
| `--format=FORMAT` | Output format (table, json) | table |

### Examples

```bash
# Basic verification
php artisan magic-link:verify abc123def456

# Show detailed information
php artisan magic-link:verify abc123def456 --show-details

# JSON output
php artisan magic-link:verify abc123def456 --format=json
```

### Output

```
Magic Link Verification
=======================

Token: abc123def456ghi789...
Status: ✓ Valid
Email: user@example.com
Expires: 2024-08-25 15:30:00 (in 12 minutes)
Uses: 0/1
Created: 2024-08-25 15:15:00

✓ This magic link is valid and can be used.
```

## magic-link:revoke

Revokes (disables) one or more magic links.

### Usage

```bash
php artisan magic-link:revoke {token?}
```

### Arguments

| Argument | Description | Required |
|----------|-------------|----------|
| `token` | Specific token to revoke (optional) | No |

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--email=EMAIL` | Revoke all links for specific email | none |
| `--all` | Revoke all active links | false |
| `--expired` | Also revoke expired links | false |
| `--force` | Skip confirmation prompt | false |
| `--reason=TEXT` | Reason for revocation | 'Manual revocation' |

### Examples

```bash
# Revoke specific token
php artisan magic-link:revoke abc123def456

# Revoke all links for an email
php artisan magic-link:revoke --email=user@example.com

# Revoke all active links
php artisan magic-link:revoke --all --force

# Revoke with custom reason
php artisan magic-link:revoke abc123def456 --reason="Security breach"
```

### Output

```
Magic Link Revocation
====================

Revoking magic link: abc123def456ghi789...
Email: user@example.com
Reason: Manual revocation

Are you sure you want to revoke this magic link? (yes/no) [no]:
> yes

✓ Magic link revoked successfully!
```

## magic-link:extend

Extends the expiration time of existing magic links.

### Usage

```bash
php artisan magic-link:extend {token}
```

### Arguments

| Argument | Description | Required |
|----------|-------------|----------|
| `token` | Magic link token to extend | Yes |

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `--minutes=MINUTES` | Minutes to add to expiration | 15 |
| `--hours=HOURS` | Hours to add to expiration | none |
| `--until=DATETIME` | Extend until specific datetime | none |
| `--force` | Allow extending expired links | false |

### Examples

```bash
# Extend by 15 minutes (default)
php artisan magic-link:extend abc123def456

# Extend by 2 hours
php artisan magic-link:extend abc123def456 --hours=2

# Extend by specific minutes
php artisan magic-link:extend abc123def456 --minutes=30

# Extend to specific datetime
php artisan magic-link:extend abc123def456 --until="2024-08-25 18:00:00"

# Force extend an expired link
php artisan magic-link:extend abc123def456 --minutes=60 --force
```

### Output

```
Magic Link Extension
===================

Token: abc123def456ghi789...
Email: user@example.com
Current Expiration: 2024-08-25 15:30:00
New Expiration: 2024-08-25 16:30:00

✓ Magic link expiration extended by 60 minutes!
```

## Batch Operations

### Process Multiple Operations

You can combine commands for batch operations:

```bash
# Generate multiple links
php artisan magic-link:generate user1@example.com --redirect=/user
php artisan magic-link:generate user2@example.com --redirect=/user
php artisan magic-link:generate user3@example.com --redirect=/user

# Batch generation with loop
for email in user1@example.com user2@example.com user3@example.com; do
    php artisan magic-link:generate "$email" --redirect=/dashboard
done
```

### Export and Import

```bash
# Export statistics to CSV
php artisan magic-link:stats --format=csv --export=magic_links_stats.csv

# Export active links (custom command)
php artisan magic-link:export --status=active --format=json > active_links.json
```

## Automation Examples

### Daily Maintenance Script

```bash
#!/bin/bash
# daily-magic-link-maintenance.sh

echo "Starting magic link maintenance..."

# Clean up expired links
php artisan magic-link:cleanup --force --older-than=7

# Show current statistics
php artisan magic-link:stats --period=7

# Export daily stats
php artisan magic-link:stats --format=csv --export="stats-$(date +%Y%m%d).csv"

echo "Maintenance completed!"
```

### Monitoring Script

```bash
#!/bin/bash
# monitor-magic-links.sh

# Check for unusual activity
ACTIVE_COUNT=$(php artisan magic-link:stats --format=json | jq '.active_links')

if [ "$ACTIVE_COUNT" -gt 100 ]; then
    echo "WARNING: High number of active magic links ($ACTIVE_COUNT)"
    # Send alert to monitoring system
fi
```

## Integration with Laravel Scheduler

Add these to your `app/Console/Kernel.php`:

```php
protected function schedule(Schedule $schedule)
{
    // Clean up expired links daily at 2 AM
    $schedule->command('magic-link:cleanup --force')
             ->dailyAt('02:00')
             ->withoutOverlapping();

    // Generate statistics weekly
    $schedule->command('magic-link:stats --export=weekly-stats.csv')
             ->weekly()
             ->sundays()
             ->at('01:00');

    // Health check every hour
    $schedule->command('magic-link:stats --format=json')
             ->hourly()
             ->sendOutputTo(storage_path('logs/magic-link-health.log'));
}
```

## Troubleshooting Commands

### Debug Information

```bash
# Check configuration
php artisan config:show oneclicklogin

# Check database connectivity
php artisan migrate:status

# Test basic functionality
php artisan magic-link:generate test@example.com --show-url
```

### Performance Analysis

```bash
# Check database performance
php artisan magic-link:stats --show-queries

# Analyze large datasets
php artisan magic-link:cleanup --dry-run --batch-size=100
```

---

💡 **Quick Links**: [Home](Home) | [Installation](Installation) | [Quick Start](Quick-Start) | [API Reference](API-Reference) | [Examples](Examples-SPA) | [FAQ](FAQ)

🔗 **Version**: v1.0.x | **License**: [MIT](https://github.com/Grazulex/laravel-oneclicklogin/blob/main/LICENSE) | **Maintained by**: [Grazulex](https://github.com/Grazulex)
