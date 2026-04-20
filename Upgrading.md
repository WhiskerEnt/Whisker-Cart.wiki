# Upgrading

## v1.0.0 → v1.1.0

### Steps

1. Replace all files on your server with v1.1.0 files.
2. Update `'version' => '1.1.0'` in `config/config.php`.
3. Make sure `storage/cache/ratelimit/` directory exists and is writable.
4. Run this SQL in phpMyAdmin (adds columns for abandoned cart reminders):

```sql
ALTER TABLE wk_carts
    ADD COLUMN IF NOT EXISTS email VARCHAR(255) DEFAULT NULL AFTER session_id,
    ADD COLUMN IF NOT EXISTS reminder_sent_at DATETIME DEFAULT NULL,
    ADD COLUMN IF NOT EXISTS reminder_count INT UNSIGNED DEFAULT 0;
```

### What's new in v1.1.0

**Security (45 fixes)**
- Fixed critical account takeover via guest checkout
- Fixed unlimited coupon usage
- Rate limiting on all public forms (login, registration, forgot password, contact, chatbot, coupons)
- CSRF verification on all admin actions (41 checks total)
- Payment webhook signature verification (Razorpay, Stripe, NOWPayments) with replay protection
- Image re-encoding via GD to prevent polyglot upload attacks
- Content-Security-Policy and HSTS headers
- Email header injection prevention, session hardening, IP spoofing fix
- Order number entropy increased, error message redaction, CSV injection prevention

**New Features**
- `/shop` page with pagination, category filters, and sorting
- Auto-updater with backup, SHA256 verification, and rollback
- `Database::setting()` in-memory settings cache
- `core/RateLimiter.php` file-based rate limiting utility

**Performance**
- Atomic stock deduction (prevents overselling under concurrency)
- Non-blocking checkout emails via `fastcgi_finish_request()`
- Currency cache TTL increased to 6 hours
- Settings loaded once per request instead of 11+ individual queries

### Future upgrades

Starting with v1.1.0, updates can be applied from the admin dashboard. See [[Auto-Updater](https://claude.ai/chat/Auto-Updater)](Auto-Updater).