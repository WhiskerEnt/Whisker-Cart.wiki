# Performance

Whisker is lightweight by design (~130 files, zero dependencies) and runs well on standard shared hosting. For higher volumes, several optimizations are built in.

## Built-in Optimizations

### Atomic Stock Deduction

Stock is deducted with `WHERE stock_quantity >= ?` to prevent overselling under concurrency. If two customers try to buy the last item simultaneously, only one succeeds. The other gets stock set to 0 instead of going negative.

### Non-Blocking Checkout Emails

On PHP-FPM servers, `fastcgi_finish_request()` sends the redirect to the customer immediately after order creation, then sends the confirmation email after the HTTP response is closed. Customers don't wait for SMTP.

On shared hosting without FPM, emails are sent normally (slight delay but still fast).

### Settings Cache

`Database::setting()` loads all store settings into memory with a single query on the first call. Every subsequent settings read in that request is instant. This replaces 10+ individual `SELECT` queries per page load.

### Currency Cache

Exchange rates from the Frankfurter API are cached in the database for 6 hours. The API is hit ~4 times per day instead of on every page view. An in-memory cache prevents even the database lookup on repeat calls within the same request.

## Recommended Server Configuration

For stores handling 200+ orders/day:

### Enable OPcache

Add to `php.ini` or `.user.ini`:

```ini
opcache.enable=1
opcache.memory_consumption=128
opcache.max_accelerated_files=10000
opcache.revalidate_freq=60
```

### MySQL Query Cache

For MySQL 5.7 (deprecated in 8.0):

```ini
query_cache_type = 1
query_cache_size = 64M
```

For MySQL 8.0+, rely on InnoDB buffer pool instead:

```ini
innodb_buffer_pool_size = 256M
```

### Cloudflare / CDN

Put Cloudflare (free tier works) in front of your domain. It caches static assets (CSS, JS, images) and reduces server load significantly.

### PHP-FPM

If your host supports PHP-FPM (most VPS setups do), use it instead of Apache's mod_php. Benefits: non-blocking emails, better memory management, process pooling.

## Scaling Limits

Whisker is a monolithic PHP application. It works well for:

- Up to a few thousand products
- Several hundred concurrent users
- 500+ orders per day on a decent VPS

For extreme volumes, consider:

- Moving sessions from file to database or Redis
- Adding a reverse proxy cache (Varnish or Nginx)
- Database read replicas for reporting queries
- Background job queue for emails and invoice generation

These are not built into Whisker currently but can be added by a PHP developer without major architectural changes.