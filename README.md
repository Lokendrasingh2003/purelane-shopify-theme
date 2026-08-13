# Purelane — Shopify Theme (Assignment)

This repo contains a Dawn-based Shopify theme with five production-ready sections implemented for the Purelane homepage prototype:
- Hero (`purelane-hero`)
- Shop / product grid (`purelane-shop`)
- Best-selling combos (`purelane-combos`)
- Bundles (`purelane-bundles`)
- Reviews rail (`purelane-reviews`)

Quick preview

- Option A — Theme Editor (recommended for final QA):
  1. Upload or publish this theme to your Shopify dev store (Online Store → Themes).
 2. Open the Theme Editor and add/inspect the five `Purelane` sections on the home template.

- Option B — Shopify CLI (local preview):
```bash
shopify login --store your-store.myshopify.com
shopify theme serve
```

Seeding products (manual via Admin)

- Go to Shopify Admin → Products → Add product or use CSV import (Products → Import).
- Required test cases: at least 8 products including:
  - one Sold out (Inventory = 0)
  - one with no image
  - one with a very long title (test wrapping/clamping)

Example minimal CSV header (Shopify format):
```csv
Title,Body (HTML),Vendor,Type,Tags,Published,Option1 Name,Option1 Value,Variant SKU,Variant Inventory Qty,Variant Price,Variant Compare At Price,Image Src,Image Alt Text
```

Testing checklist

- [ ] Theme loads and sections appear on the homepage template.
- [ ] Hero matches prototype at breakpoints (375px+, tablet, desktop).
- [ ] Product grid shows 8 products; sold-out badge displays for unavailable product.
- [ ] Card handles missing image (placeholder shown).
- [ ] Long product title wraps or clamps without breaking layout.
- [ ] Combos & Bundles sections show correct collection products and "View all" links.
- [ ] Reviews rail renders editor blocks and is keyboard accessible; rating stars are announced.
- [ ] Theme Editor: adding/removing/reordering sections does not break layout or animations.
- [ ] Reduced-motion preference works (transitions disabled).

Submission checklist (what to send to Troopod)

- Dev store URL and password (temporary credentials or collaborator invite).
- GitHub repo URL (with full commit history).
- Any metafield or metaobject definitions (JSON or screenshots of Admin schema).
- Short notes on the build: what you changed from the prototype and why.
- Short notes on AI workflow: what was delegated, where it failed, and what you'd systematise.

Notes & recommendations

- The sections are implemented as reusable, merchant-editable blocks and use `product`/`collection` settings.
- Consider adding a `line-clamp` rule for very long product titles if you notice overflow during QA.
- If you want, I can generate a sample `products.csv` with 8 test products and a small commit adding it.

---
Generated for the Troopod assignment — let me know which next step you'd like me to run (seed CSV, CSS tweak, or deploy instructions).
