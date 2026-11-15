# Installation Guide

## Server Requirements

| Requirement | Minimum |
|---|---|
| PHP | 8.0 or higher |
| MySQL | 5.7+ or MariaDB 10.3+ |
| Web Server | Apache with `mod_rewrite` |
| PHP Extensions | PDO, pdo_mysql, mbstring, curl, openssl, json, GD |
| Disk Space | ~50MB (excluding product images) |

## Step 1: Upload Files

Download the latest release ZIP from the [Releases page](https://github.com/WhiskerEnt/Whisker-Cart/releases).

Extract and upload all files to your web root:
- **cPanel/Shared Hosting:** Upload to `public_html/` (or a subdomain folder)
- **VPS/Dedicated:** Upload to `/var/www/html/` or your Apache DocumentRoot

### Or install with Composer

```bash
composer create-project whiskerent/whisker-cart shop --no-dev
```

This downloads the same files into `shop/`, checks that PHP and the required extensions are present, and tells you to open `/install/`. From there the installer is identical. Inside any shop, `composer require vendor/library` makes a library available to your own code and plugins; Whisker loads `vendor/autoload.php` whenever it exists. An update never writes to `vendor/` or `composer.json`.

## Step 2: Set Permissions

These directories must be writable by the web server:

```
chmod 755 config/
chmod 755 storage/
chmod -R 755 storage/uploads/
chmod -R 755 storage/cache/
chmod -R 755 storage/logs/
```

On some hosts you may need `775` instead of `755`.

## Step 3: Create Database (Shared Hosting)

If you're on shared hosting (cPanel), create the database before running the installer:

1. Go to **cPanel → MySQL Databases**
2. Create a new database (e.g. `youruser_whisker`)
3. Create a new database user with a strong password
4. **Add the user to the database** with "ALL PRIVILEGES"

The installer cannot create databases on shared hosting — cPanel restricts this. On VPS/dedicated servers, the installer handles database creation automatically.

## Step 4: Run the Installer

Visit `https://yourdomain.com/install/` in your browser.

### Step 1 — Requirements Check
The installer verifies PHP version, extensions, and directory permissions. Fix any red items before proceeding.

### Step 2 — Database Connection
Enter your database credentials. Use the **Test Connection** button to verify before proceeding. The installer creates all 25 tables automatically.

### Step 3 — Store Setup
- **Store Name** — Your business name (displayed in header and emails)
- **Tagline** — Shown on the homepage hero section
- **Store URL** — Your exact domain, e.g. `https://yourdomain.com` (no trailing slash). For subfolder installs, include the path: `https://example.com/shop`
- **Currency** — Default display currency
- **Timezone** — For order timestamps and cron jobs

**Cookie banner.** Step 3 also asks whether to show a cookie consent banner. Turn it on if you sell to the EU or UK. Choosing a European timezone switches it on for you. You can change it later under Settings → Privacy — see [[Privacy and Cookie Consent]].

### Step 4 — Admin Account
Create your superadmin login. Password must be at least 8 characters with 1 number and 1 special character.

### Step 5 — Payment Gateway (Optional)
Configure a payment gateway now or skip and set it up later in Admin → Payment Gateways.

### Step 6 — Complete!
Your store is ready. Access the admin panel at `https://yourdomain.com/admin`.

## Subfolder Installation

Whisker works in subfolders. Example: `https://example.com/shop/`

1. Upload files to the `/shop/` directory
2. In Step 3 of the installer, set Store URL to `https://example.com/shop`
3. Everything routes correctly — no additional configuration needed

## Subdomain Installation

For subdomains like `https://store.example.com`:

1. Create the subdomain in cPanel (or your DNS/web server config)
2. Upload files to the subdomain's document root
3. Set Store URL to `https://store.example.com` in the installer

## Re-running the Installer

The installer is locked after installation. To re-run:

1. Delete `storage/.installed` from your server
2. Visit `https://yourdomain.com/install/`

To do a completely fresh install, also delete `config/config.php` and `config/database.php`, and drop all `wk_*` tables in your database.

## Post-Install Checklist

- [ ] Log into admin panel at `/admin`
- [ ] Go to **Settings** → verify store name, email, currency
- [ ] Go to **Payment Gateways** → configure at least one gateway
- [ ] Go to **SEO** → set site meta title and description
- [ ] Go to **SEO** → Generate Sitemap and robots.txt
- [ ] Add your first product with images
- [ ] Test the checkout flow
- [ ] Set up email (Settings → SMTP configuration)
- [ ] Check the dashboard for a warning about private files. On nginx, add the rules from the nginx section of `INSTALL.md`

---

📧 Need deployment help? **mail@lohit.me**