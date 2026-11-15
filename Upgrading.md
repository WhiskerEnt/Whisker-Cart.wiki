# Upgrading

## → v1.4.2

Released 15 November 2026. Recommended for all installs.

### Steps

Use the built-in updater: **Admin → Settings → System Update → Check for Updates**. It takes a backup, verifies the download, replaces the files and runs the migrations for you. See [[Auto-Updater]].

To upgrade by hand:

1. Back up your database and your `config/` and `storage/` directories.
2. Replace all files **except** `config/`, `storage/` and any custom files of your own.
3. Load any admin page. Migrations run automatically when the version changes.

### What's new

**The homepage slider is never empty.** It fills its places from what the shop already has: products you chose, then best-sellers, then products added in the last 60 days, then products on sale, then a pick that changes once a day. Products with a photo come first, and nothing out of stock is picked automatically. The Featured tick box is now **Show in homepage slider** and comes first on the product form. See [[Product Management]].

**Shops choose what signup asks for.** A new screen, **Admin → Signup & Sign-in**, sets which fields the signup form asks for, adds fields of your own, and lets customers sign in with a username. A mistake on the form no longer wipes what was typed or uses up the signup allowance. See [[Customer Accounts]].

**Registered customers can change their password.** Every account made through the signup form was told it had been created at checkout and offered a form that could never succeed.

**Large photos upload.** Photos of 10 to 15 MB are made ready in the browser before they are sent, kept at up to 2400 pixels instead of 1600, turned the right way up, and shown whole instead of cropped. See [[Product Management]].

**The contact button moved to a bottom corner** and was redesigned. See [[Theming and Customization]].

**Gateways are asked for the exact total.** Stripe and Razorpay sent about one total in twenty a cent short, and charged currencies with no minor unit, such as yen, a hundred times over.

**Money is worked out in whole cents** across the cart, checkout, tax, shipping and refunds, so a total is always the sum of the parts as printed.

**Composer install.** `composer create-project whiskerent/whisker-cart` installs the same files the zip does. See [[Installation Guide]].

**The dashboard warns when private files are readable from the internet**, which happens on nginx and on Apache with `AllowOverride None`. See [[Security]].

**Icons are drawn, not typed**, across the storefront, the admin and the installer.

### Notes

- **Two migrations run.** One adds the username column and the tables for your own signup fields; the other clears rows that are no longer read. Both are quick.
- **Your signup form stays as it was** until you change it: names required, phone optional, no username.
- **The homepage slider starts showing products** if you had none ticked before. To show only products you choose, tick six or more.
- **Product pictures now show whole**, with a plain border around photos that are not the shape of their frame. To fill the frame as before, choose *Fill the frame, cropping the edges* under **Settings → Appearance → Product Pictures**.
- **Existing pictures are not reprocessed.** They look as they did; new uploads get the higher resolution and the smaller copy for product cards.
- **If you styled the old contact bar** in your own CSS, its `.wk-social` classes are gone. The new button uses `.wk-contact`.
- **On nginx**, if the dashboard shows the private files warning after upgrading, add the rules in the nginx section of `INSTALL.md`.

## → v1.4.1

Released 10 September 2026. Recommended for all installs.

### Steps

Use the built-in updater: **Admin → Settings → System Update → Check for Updates**. It takes a backup, verifies the download, replaces the files and runs the migrations for you. See [[Auto-Updater]].

To upgrade by hand:

1. Back up your database and your `config/` and `storage/` directories.
2. Replace all files **except** `config/`, `storage/` and any custom files of your own.
3. Load any admin page. Migrations run automatically when the version changes.

### What's new

**The cart has a page** at `/cart`, alongside the drawer. Recovery emails now link to it. A signed-in customer's cart follows them between devices instead of belonging to one browser session. See [[Cart and Checkout]].

**Pressing Pay twice no longer places two orders.** Each checkout form carries a token, and the order records it under a unique index, so a double tap, a retried request or the back button all resolve to the order that was already placed.

**Delivery notes and terms acceptance** were added to checkout. The terms tick box appears only when you have published a page whose slug contains "terms".

**Uploaded images are resized and converted.** Every upload is brought down to at most 1600px and given a WebP copy alongside the original. Their dimensions are recorded, so pages stop shifting as pictures load.

**Compression and caching are on by default.** See [[Performance]].

**Every page collapses properly on a phone.** Eighteen layouts previously kept their desktop column count at any width.

**Customers can download their own invoice** and reorder a past order.

**The Pages screen lists what a shop is expected to have** and what each page is for.

### Notes

- **Eight migrations run.** The slowest adds a unique index to `wk_orders`. On a shop with a very large order table, expect the first admin page load after upgrading to take a few seconds.
- **Existing images are not converted retroactively.** Only new uploads are resized and given a WebP copy. If you want the whole catalogue converted, re-upload or ask for a backfill script.
- **If you have customised `.htaccess`**, the shipped one now carries compression and caching rules. Compare yours against it rather than overwriting, so you keep your own additions.
- **The terms tick box will appear** the moment you publish a terms page, and blocks checkout until it is ticked. Expected, but worth knowing before you publish one.

## → v1.4.0

Released 22 August 2026. Recommended for all installs.

### Steps

Use the built-in updater: **Admin → Settings → System Update → Check for Updates**. It takes a backup, verifies the download, replaces the files and runs the migrations for you. See [[Auto-Updater]].

To upgrade by hand:

1. Back up your database and your `config/` and `storage/` directories.
2. Replace all files **except** `config/`, `storage/` and any custom files of your own.
3. Load any admin page. Migrations run automatically when the version changes.

### What's new

**Money**

- **Refunds from the admin panel**, full or partial, issued through Stripe or Razorpay, with a `RFN-…` reference, the gateway's own refund id, and an email to the customer. See [[Refunds]].
- Two amount-conversion bugs fixed. Gateways rounded amounts by truncation, so some refunds came out a cent short; and currencies with no minor unit (yen, won, and others) were multiplied by 100 anyway, which would have sent a hundred times too much.
- Marking an order **Paid**, **Shipped** or **Delivered** in the admin now records that the payment arrived. It previously wrote only the order status, so an order paid by bank transfer stayed "unpaid" to the rest of the system.

**Selling**

- **Ratings and reviews**, with verified-purchase badges, moderation, public replies, and a choice of who may review. See [[Reviews and Questions]].
- **Customer questions and answers** on product pages, published only together with your answer.
- **Shipping zones** — different rates for different countries. See [[Shipping and Delivery]].
- **Shipping destinations** — domestic only, a chosen list, or everywhere, enforced at checkout rather than only in the dropdown.
- **Guest order tracking** at `/track` — order number plus email, no account needed.
- **Instant product search** in the header.
- **Pickup point / locker delivery**.

**Compliance and comms**

- **Cookie consent** with per-category choices, off by default. See [[Privacy and Cookie Consent]].
- **Email templates are now seeded on install.** They previously only appeared if the templates table happened to be missing, which never happened on a real install — so shipping and welcome emails went out with an empty body. Existing templates you have edited are not touched. See [[Email and Templates]].
- Order confirmation emails send reliably on PHP-FPM servers.
- The order confirmation page was rebuilt: animated status, a full receipt with product images and variants, the complete address, and contact details.

**Fixes worth knowing about**

- Database errors are no longer shown to shoppers. A failure previously printed the raw message, including table and constraint names, into the storefront.
- Assets are cache-busted on file modification time rather than the release version, so an edited stylesheet reaches browsers immediately.
- The currency switcher converts correctly again — the exchange rate host had moved, and only kept working on servers that follow redirects.
- Full address second lines are stored and shown throughout.

### Notes

- Four new tables: `wk_refunds`, `wk_reviews`, `wk_questions`, `wk_shipping_zones`.
- Nothing about your existing shipping, tax or payment configuration is changed by upgrading. Reviews, questions and zones are all inert until you use them; cookie consent is off until you turn it on.
- **Plugin authors:** `PaymentGatewayInterface::refund()` now takes a third argument, `array $options = []`, carrying `currency`, `idempotency_key` and `reason`. All four bundled gateways are updated; a third-party gateway plugin needs the same signature.

---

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

Starting with v1.1.0, updates can be applied from the admin dashboard. See [[Auto-Updater]].