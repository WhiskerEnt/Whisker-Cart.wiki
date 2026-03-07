# Configuration & Settings

## Config Files

Whisker uses two config files in the `config/` directory, both created automatically by the installer.

### config/config.php

```php
<?php
return [
    'app_name'  => 'Whisker',
    'base_url'  => 'https://yourdomain.com',   // No trailing slash
    'base_path' => '/',                          // '/' for root, '/shop' for subfolder
    'debug'     => false,                        // Set true to see PHP errors
    'timezone'  => 'Asia/Kolkata',
    'version'   => '1.0.0',
    'salt'      => 'random-string-here',         // Auto-generated, don't change
];
```

**`base_url`** — Must exactly match your domain. If CSS/JS isn't loading, this is usually wrong.

**`debug`** — Set to `true` temporarily when troubleshooting. **Never leave debug on in production** — it exposes file paths and database errors.

### config/database.php

```php
<?php
return [
    'host'    => 'localhost',
    'port'    => 3306,
    'name'    => 'your_database',
    'user'    => 'your_user',
    'pass'    => 'your_password',
    'charset' => 'utf8mb4',
    'prefix'  => 'wk_',
];
```

## Admin Settings

Access via **Admin → Settings** in the sidebar.

### General Tab

| Setting | Description |
|---|---|
| Store Name | Displayed in header, emails, and SEO |
| Store Tagline | Homepage hero subtitle |
| Contact Email | Receives contact form submissions |
| Currency | Default currency (INR, USD, EUR, etc.) |
| Currency Symbol | Display symbol (₹, $, €) |
| Timezone | Used for order dates and timestamps |
| Logo | Upload your store logo |

### Checkout Tab

| Setting | Description |
|---|---|
| Guest Checkout | Allow orders without customer accounts |
| Tax Rate | Percentage applied to order subtotal (e.g. 18 for GST) |
| Shipping Flat Rate | Default shipping charge |

### Email / SMTP Tab

| Setting | Description |
|---|---|
| From Email | Sender address for all store emails |
| From Name | Sender name (usually your store name) |
| SMTP Host | Mail server (e.g. `smtp.gmail.com`) |
| SMTP Port | Usually 587 (TLS) or 465 (SSL) |
| SMTP Username | Your email address |
| SMTP Password | App password (not your regular password) |
| Encryption | TLS (recommended) or SSL |

**Gmail Setup:** Use an App Password — go to Google Account → Security → 2-Step Verification → App Passwords → generate one for "Mail". Use `smtp.gmail.com`, port `587`, TLS.

## Database Settings (wk_settings table)

All settings are stored in the `wk_settings` table with `setting_group` and `setting_key` columns. You can modify them directly in phpMyAdmin if needed, but using the admin panel is recommended.

| Group | Key | Description |
|---|---|---|
| general | site_name | Store name |
| general | site_tagline | Homepage tagline |
| general | currency | Currency code (INR, USD) |
| general | currency_symbol | Display symbol |
| general | timezone | PHP timezone string |
| general | license_type | `free` or `premium` |
| checkout | guest_checkout | `1` = enabled |
| checkout | tax_rate | Tax percentage |
| checkout | shipping_flat_rate | Flat shipping amount |
| email | from_email | SMTP sender email |
| email | from_name | SMTP sender name |

## Session & Security Settings

These are configured in `core/Session.php`:

- **Session Timeout:** 15 minutes of inactivity (constant `TIMEOUT`)
- **Session Name:** `wk_sess`
- **Cookie Flags:** HttpOnly, SameSite=Lax, Secure (when HTTPS)
- **Fingerprinting:** Sessions are bound to IP + User-Agent
- **Login Rate Limiting:** 5 attempts per 15 minutes per IP

---

📧 Need custom configuration? **mail@lohit.me**