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

### Compression and Caching

Whisker ships two `.htaccess` files that turn these on. On Apache they work with no setup.

- The root `.htaccess` compresses HTML, CSS, JavaScript, JSON, XML and SVG, and caches uploaded images for a week.
- `assets/.htaccess` caches Whisker's own CSS, JavaScript and images for a year.

Caching assets that hard is safe because every link to them carries `?v=<modification time>`. An edited file is a different URL, so browsers pick up changes on the next page load and there is no cache to clear.

A storefront page measured 111 KB uncompressed and 19 KB compressed.

To check it is working:

```bash
curl -s -o /dev/null -D - -H "Accept-Encoding: gzip" https://yourdomain.com/ | grep -i content-encoding
```

`content-encoding: gzip` means it is on. Use `-D -` rather than `curl -I`: a HEAD request has no body to compress, so a working server looks broken.

If you are on nginx, or on Apache with `AllowOverride None`, `.htaccess` is ignored. See the Compression & Caching section of `INSTALL.md` for the equivalent configuration.

### Images

Uploads are resized to at most 2400px on the longest edge and given a WebP copy alongside the original, plus an 800px WebP copy that product cards and thumbnails are offered through `srcset`. Browsers that support WebP get the smaller file; the rest get exactly what they got before.

Image dimensions are recorded at upload and written into the page, so the browser reserves the right space before the picture arrives instead of shifting the page as it loads.

Only the images visible when a page opens are fetched immediately. The rest wait until they are scrolled towards.

Existing images are not converted when you upgrade. Only new uploads go through this.

### Fonts

The web font is requested from the page head without blocking the first paint. The page draws in a fallback face and swaps when the real one arrives. The fallback stack is chosen to be close in proportion, so the swap moves text as little as possible.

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