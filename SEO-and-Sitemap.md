# SEO & Sitemap

Go to **Admin → SEO** for site-wide SEO settings.

## How Auto-Generation Works

When you leave SEO fields empty on products and categories, Whisker automatically generates:

- **Meta Title** — from product/category name using your title format (e.g. "Product Name — Store Name")
- **Meta Description** — from short description or first 155 characters of the description, truncated at a word boundary
- **Meta Keywords** — extracted from product name and description, filtered for stop words
- **Open Graph Tags** — for Facebook, WhatsApp, LinkedIn sharing (uses product image + title + description)
- **Twitter Cards** — for Twitter/X sharing
- **JSON-LD Schema** — structured product data for Google rich snippets (shows price, availability in search results)

You only need to write custom SEO fields if you want to override the auto-generated content.

## Site-Wide SEO Settings

### Meta Tags

| Setting | Description |
|---|---|
| Site Meta Title | Homepage title in search results (defaults to Store Name) |
| Site Meta Description | Homepage description in Google (max 160 characters) |
| Site Meta Keywords | Comma-separated keywords for homepage |
| Default OG Image | Social share image when no product image exists (1200×630px recommended) |

### Title Format

Controls how page titles are structured across the entire site:

| Format | Example |
|---|---|
| Page — Site Name | "White Cotton Tee — My Store" |
| Site Name — Page | "My Store — White Cotton Tee" |
| Page Title Only | "White Cotton Tee" |

**Separator options:** — (em dash), | (pipe), - (hyphen), · (dot), » (chevron)

The live Google preview on the settings page shows exactly how it'll look.

### Social & Verification

| Setting | Description |
|---|---|
| Twitter / X Handle | Your @handle for Twitter Cards |
| Google Verification | Verification code from Google Search Console |
| Bing Verification | Verification code from Bing Webmaster Tools |

### Crawling & Indexing Toggles

| Toggle | What it does |
|---|---|
| Allow Search Engine Indexing | Adds `index` to robots meta tag |
| Allow Link Following | Adds `follow` to robots meta tag |
| Auto-Generate Meta Tags | Enables auto-generation for products/categories |
| Schema.org Structured Data | Adds JSON-LD product schema to product pages |
| Sitemap Generation | Enables sitemap.xml generation |

## Per-Product SEO

On every product create/edit page, there's an **SEO Settings** section with a live Google preview.

As you type the product name and description, the preview updates in real-time showing exactly how it'll appear in Google search results — with your store's favicon, site name, breadcrumb URL, title, description, and product image thumbnail.

Fields you can customize per product:
- Meta Title (overrides auto-generated)
- Meta Description (overrides auto-generated)
- Meta Keywords
- Social Share Image (OG Image — defaults to primary product image)

## Per-Category SEO

Same fields available on category edit pages. Categories show in search results with their own meta tags.

## Sitemap

Go to **Admin → SEO → Generate Sitemap**.

The sitemap includes:
- Homepage (priority 1.0, daily)
- All active categories (priority 0.8, weekly)
- All active products (priority 0.7, weekly, with last-modified date)
- All active pages (priority 0.5, monthly)

The file is saved as `sitemap.xml` in your site root. Submit it to Google Search Console at: `https://yourdomain.com/sitemap.xml`

**Regenerate** after adding new products or categories to keep it current.

## robots.txt

Go to **Admin → SEO → Generate robots.txt**.

The generated robots.txt:
- Allows all search engine crawlers
- Blocks `/admin/`, `/install/`, `/cart/`, `/checkout/`, `/account/`, `/api/`
- Links to your sitemap URL

## Google Search Console Setup

1. Go to [search.google.com/search-console](https://search.google.com/search-console)
2. Add your property (URL prefix method)
3. Choose **HTML tag** verification
4. Copy the `content` value from the meta tag
5. Paste it in **Admin → SEO → Google Verification**
6. Save, then verify in Search Console
7. Submit your sitemap URL: `https://yourdomain.com/sitemap.xml`

## JSON-LD Product Schema

When enabled, every product page includes structured data that tells Google:
- Product name, description, SKU
- Price and currency
- Availability (InStock / OutOfStock)
- Product image URL

This enables **rich results** in Google — your products can appear with price, availability badges, and star ratings directly in search results, which significantly increases click-through rates.

---

📧 Need advanced SEO features? **mail@lohit.me**