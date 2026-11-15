# Product Management

## Creating Products

Go to **Admin → Products → + Add Product**.

### Required Fields

- **Product Name** — displayed on storefront and in search results
- **Price** — base price in your store currency
- **SKU** — unique stock keeping unit (e.g. `TSH-001`, barcode numbers, etc.)

### Optional Fields

| Field | Description |
|---|---|
| Description | Full product description (shown on product page) |
| Short Description | Brief text for product cards and SEO auto-generation |
| Sale Price | Strikethrough pricing — original price shows crossed out |
| Stock Quantity | Inventory count. Shows "Out of Stock" when 0 |
| Category | Assign to a category for navigation and filtering |
| Weight | Used for shipping calculations |
| Show in homepage slider | Puts the product in the homepage slider. See [Homepage slider](#homepage-slider) |
| Active | Inactive products are hidden from the storefront |

### Product Images

Drag and drop images or click the upload zone. Supported formats: JPG, PNG, WebP, GIF.

Photos straight from a phone or camera, 10 to 15 MB, upload as they are. Your browser makes them ready before sending: the longest side is brought down to 2400 pixels and the photo is saved as WebP at a quality the eye cannot tell from the original, so a 16 MB photo arrives as about 1 MB. If a picture still cannot be accepted, the page says why and what your server's limit is.

On the server, every picture is:

- **Kept at up to 2400 pixels** on its longest side, so zooming in on a product shows detail
- **Turned the right way up.** Phones save portrait photos sideways and record the turn separately; Whisker applies it
- **Given a WebP copy**, and an 800 pixel copy for product cards and thumbnails, so pages stay light. PNG graphics such as logos become lossless WebP, which keeps every pixel
- **Shown whole.** Product cards and the product page show the entire picture, with a plain border if it is not the shape of its frame. To crop pictures to fill the frame instead, change **Settings → Appearance → Product Pictures**


- The **first image** uploaded becomes the primary image (shown in product cards and search results)
- Click the **★** button on any image to make it primary
- Click **✕** to delete an image
- Images are stored in `storage/uploads/products/`. Deleting a picture deletes its copies too

## Homepage slider

The slider at the top of the homepage always has products in it. It takes up to six, in this order:

1. Products you chose, by ticking **Show in homepage slider** on the product form
2. Best-sellers, from paid orders
3. Products added in the last 60 days
4. Products on sale
5. A pick from the rest of the shop that changes once a day

Products with a photo come first at every step, and the automatic steps never pick a product that is out of stock. Tick six or more products yourself and only your choices appear.

The product list and **Settings → Appearance** say where the slider's products are coming from. When you are signed in to the admin, the storefront shows the same in a note only you can see.

## Categories

Go to **Admin → Categories**.

### Nested Categories

Whisker supports parent-child category nesting. Example:

```
Clothing (parent)
├── T-Shirts (child)
├── Jeans (child)
└── Jackets (child)
```

When creating a category, select a **Parent Category** to make it a subcategory. Leave parent empty for top-level categories.

### Category Fields

| Field | Description |
|---|---|
| Name | Category name |
| Description | Shown on category page |
| Image | Category thumbnail |
| Sort Order | Display order (lower = first) |
| Active | Hide/show category |
| SEO Fields | Meta title, description, keywords (auto-generated if empty) |

## Product Variants

Whisker supports two variant systems:

### Simple Variants (wk_product_variants)

Basic name-value pairs with price modifiers. Example: Size → Large (+₹100).

### Advanced Variants (Variant Groups + Combos)

For products with multiple variant dimensions. Example:

```
T-Shirt
├── Size: S, M, L, XL
└── Color: White, Black, Navy

Generates combos:
S/White, S/Black, S/Navy, M/White, M/Black, M/Navy...
```

Each combo can have its own:
- **SKU** — unique identifier for the combination
- **Price Override** — different price per combo
- **Stock Quantity** — individual stock tracking per combo
- **Image** — variant-specific product image

### Setting Up Variants

1. Go to **Products → Edit** on any product
2. Scroll to the **Variants** section
3. Add a **Variant Group** (e.g. "Size")
4. Enter **Options** as comma-separated values (e.g. "S, M, L, XL")
5. Add another group if needed (e.g. "Color" with "Red, Blue, Black")
6. Click **Generate Combos** — Whisker creates all combinations automatically
7. Set individual SKU, price, and stock for each combo

### Variant Stock Behavior

When variants exist, the product's total stock is the sum of all variant combo stocks. Adding to cart checks the specific combo's stock, not the product-level stock.

## CSV Import

Go to **Admin → CSV Import** for bulk product creation.

### All-in-One Import (Recommended)

A single CSV file with a `row_type` column that tells Whisker what each row is:

| row_type | Purpose | Key columns |
|---|---|---|
| `category` | Create categories | name, parent, description |
| `product` | Create products | sku, name, category, price, stock_quantity, description |
| `variant` | Add variant groups | sku (product), variant_group, options |
| `combo` | Override combo details | sku (product), combo_sku, combo_price, combo_stock |

**Import order matters:** categories first, then products, then variants, then combos. Put them in this order in your CSV.

### Example All-in-One CSV

```
row_type,name,parent,sku,category,price,sale_price,stock_quantity,description,variant_group,options,combo_sku,combo_price,combo_stock
category,Clothing,,,,,,,,,,,,
category,T-Shirts,Clothing,,,,,,,,,,
product,White Tee,,TSH-001,T-Shirts,999,,50,Premium cotton tee,,,,
variant,,,TSH-001,,,,,,Size,"S,M,L,XL",,,
variant,,,TSH-001,,,,,,Color,"White,Black",,,
combo,,,TSH-001,,,,,,,TSH-S-WHT,799,10
combo,,,TSH-001,,,,,,,TSH-M-WHT,799,15
```

### Individual Imports

You can also import categories, products, and variants separately with dedicated CSV formats. Download sample CSVs from the import page.

### Import Tips

- Save as **UTF-8 CSV** from Excel or Google Sheets
- First row must be **column headers**
- Category and product names are matched **exactly** (case-sensitive)
- **"Skip existing"** checkbox: when checked, existing SKUs are skipped; when unchecked, they're updated
- Leave SEO fields empty — they auto-generate from product name and description

## Coupons

Go to **Admin → Coupons**.

| Field | Description |
|---|---|
| Code | Customer enters this at checkout (e.g. WELCOME10) |
| Type | Percentage or Fixed amount |
| Value | Discount amount (10 for 10% or 200 for ₹200) |
| Min Order Amount | Minimum cart total to apply |
| Max Discount | Cap on percentage discounts |
| Usage Limit | Total times this code can be used |
| Start/Expiry Date | Active date range |

---

📧 Need help with bulk product setup? **mail@lohit.me**