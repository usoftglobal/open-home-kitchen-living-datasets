---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- question-answering
pretty_name: "FurnishScope — Furniture & Home Furnishings Product Specs & Buying Guides Dataset"
tags:
- open-data
- product-specifications
- buying-guides
- price-benchmarks
- furniture-home-furnishings
- furnishscope
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# FurnishScope — Furniture & Home Furnishings Open Specs & Buying Guides Dataset

Structured open dataset of verified product entities, observed USD market price bands, technical attributes, and buyer-intent Q&A guides for **Furniture & Home Furnishings**, curated from [FurnishScope](https://furnishscope.com/en).

- **Canonical Source:** [furnishscope.com](https://furnishscope.com/en)
- **Live Buying Guides Hub:** [https://furnishscope.com/en/guides](https://furnishscope.com/en/guides)
- **Live Reviews Index:** [https://furnishscope.com/en/reviews](https://furnishscope.com/en/reviews)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Vertical Domain | Furniture & Home Furnishings |
| Active Taxonomy Categories | 14 |
| Product Entities Exported (`products.csv`) | 572 (of 572 active in source) |
| Buying Guides Exported (`buying_guides.json`) | 250 (of 2,429 live in source) |
| Observed Median Price Span | $16.82 – $5,570.00 USD (median $169.99) |

## Category Coverage

| Category | Live Buying Guides | Active Product Entities |
| :--- | ---: | ---: |
| [Cabinets, Sideboards & TV Stands](https://furnishscope.com/en/guides/cabinets-sideboards-tv-stands) | 326 | 67 |
| [Beds, Headboards & Bedroom Sets](https://furnishscope.com/en/guides/beds-headboards-bedroom-sets) | 282 | 44 |
| [Desks, Office Chairs & Filing Furniture](https://furnishscope.com/en/guides/desks-office-chairs-filing-furniture) | 268 | 78 |
| [Bookcases, Shelving & Home Organization](https://furnishscope.com/en/guides/bookcases-shelving-home-organization) | 238 | 17 |
| [Sofas, Sectionals & Armchairs](https://furnishscope.com/en/guides/sofas-sectionals-armchairs) | 208 | 20 |
| [Wardrobes, Dressers & Bedroom Storage](https://furnishscope.com/en/guides/wardrobes-dressers-bedroom-storage) | 171 | 85 |
| [Dining Tables, Chairs & Sets](https://furnishscope.com/en/guides/dining-tables-chairs-sets) | 170 | 29 |
| [Furniture Parts & Hardware](https://furnishscope.com/en/guides/furniture-parts-hardware) | 165 | 14 |
| [Bathroom Furniture & Storage](https://furnishscope.com/en/guides/bathroom-furniture-storage) | 131 | 43 |
| [Mattresses, Toppers & Bed Bases](https://furnishscope.com/en/guides/mattresses-toppers-bed-bases) | 109 | 86 |
| [Kids' & Nursery Furniture](https://furnishscope.com/en/guides/kids-nursery-furniture) | 105 | 19 |
| [Benches, Stools, Ottomans & Entryway Furniture](https://furnishscope.com/en/guides/benches-stools-ottomans-entryway) | 97 | 23 |

## Sample Benchmarked Products (`products.csv`)

| Product | Category | Observed Price Band (USD) | Active Offers | Key Specifications |
| :--- | :--- | :---: | ---: | :--- |
| RoyalCraft Buffet Cabinet | Cabinets, Sideboards & TV Stands | $109.99–$564.99 | 17 | MPN: B0D28Z6Q9R; ASIN: B0D28Z6Q9R; Coupon: $10; PartnerBoost Commission: 10% |
| RoyalCraft Sideboard Buffet Cabinet | Cabinets, Sideboards & TV Stands | $146.86–$259.99 | 13 | MPN: B0DR8Q75V9; ASIN: B0DR8Q75V9; Coupon: $20; PartnerBoost Commission: 10% |
| Aosom HOMCOM Narrow End Table | Coffee, Side & Living Room Tables | $49.49–$91.99 | 10 | MPN: B09GM5MRW8; ASIN: B09GM5MRW8; Coupon: 10%; PartnerBoost Commission: 12% |
| Aosom HOMCOM Room Divider | Bookcases, Shelving & Home Organization | $98.79–$159.99 | 9 | MPN: B09GVL97G1; ASIN: B09GVL97G1; PartnerBoost Commission: 12% |
| Aosom HOMCOM Under Sink Bathroom Cabinet | Bathroom Furniture & Storage | $56.99–$73.99 | 7 | MPN: B07JQPGRT3; ASIN: B07JQPGRT3; PartnerBoost Commission: 12% |
| Sleep Number Select Comfort | Mattresses, Toppers & Bed Bases | $44.99–$320.00 | 6 | MPN: 118885L; Type: Air Bed; Color: Beige; Country/Region of Manufacture: United States; Department: Adults; Features: Adjustable Firmness / Dual Chamber / Inflatable |
| Aosom HOMCOM Hall Tree | Benches, Stools, Ottomans & Entryway Furniture | $140.99–$176.99 | 6 | MPN: B07JGKPDQ3; ASIN: B07JGKPDQ3; PartnerBoost Commission: 12% |
| Aosom HOMCOM 63 Kitchen Pantry Cabinet | Cabinets, Sideboards & TV Stands | $157.92–$164.99 | 6 | MPN: B09KKVKMNQ; ASIN: B09KKVKMNQ; PartnerBoost Commission: 12% |
| Aosom HOMCOM Executive Office Chair Comfy | Desks, Office Chairs & Filing Furniture | $159.02–$189.99 | 5 | MPN: B0G6K1JHYD; ASIN: B0G6K1JHYD; Coupon: 10%; PartnerBoost Commission: 12% |
| RoyalCraft Large Nightstand | Wardrobes, Dressers & Bedroom Storage | $89.99–$109.99 | 5 | MPN: B0DXV82NFG; ASIN: B0DXV82NFG; Coupon: $15; PartnerBoost Commission: 10% |

## Top Buying Guides by Search Demand (`buying_guides.json`)

| Buying Guide | Category | Monthly Search Demand | Active Offers |
| :--- | :--- | ---: | ---: |
| [TV Stand](https://furnishscope.com/en/guides/cabinets-sideboards-tv-stands/tv-stand) | Cabinets, Sideboards & TV Stands | 498,410 | 199 |
| [Coffee Table](https://furnishscope.com/en/guides/coffee-side-living-room-tables/coffee-table) | Coffee, Side & Living Room Tables | 332,900 | 269 |
| [Bed Frame](https://furnishscope.com/en/guides/beds-headboards-bedroom-sets/bed-frame) | Beds, Headboards & Bedroom Sets | 316,010 | 297 |
| [Bathroom Vanity](https://furnishscope.com/en/guides/bathroom-furniture-storage/bathroom-vanity) | Bathroom Furniture & Storage | 258,570 | 472 |
| [Office Chair](https://furnishscope.com/en/guides/desks-office-chairs-filing-furniture/office-chair) | Desks, Office Chairs & Filing Furniture | 258,020 | 275 |
| [Dining Table](https://furnishscope.com/en/guides/dining-tables-chairs-sets/dining-table) | Dining Tables, Chairs & Sets | 195,130 | 264 |
| [Bookshelf](https://furnishscope.com/en/guides/bookcases-shelving-home-organization/bookshelf) | Bookcases, Shelving & Home Organization | 159,360 | 235 |
| [Standing Desk](https://furnishscope.com/en/guides/desks-office-chairs-filing-furniture/standing-desk) | Desks, Office Chairs & Filing Furniture | 158,310 | 33 |
| [Desk](https://furnishscope.com/en/guides/desks-office-chairs-filing-furniture/desk) | Desks, Office Chairs & Filing Furniture | 151,690 | 433 |
| [Accent Chair](https://furnishscope.com/en/guides/sofas-sectionals-armchairs/accent-chair) | Sofas, Sectionals & Armchairs | 131,110 | 68 |

## Files & Schema

### `products.csv`
Tabular benchmark of verified product entities (`572` rows):
- `entity_key`, `brand`, `model`, `canonical_name`: normalized product identity
- `category_key`, `category_name`: authoritative leaf category
- `offer_count`, `min_price_usd`, `median_price_usd`, `max_price_usd`, `currency`: real observed market offer statistics (empty when no active USD offer was recorded)
- `key_specs`: semicolon-delimited extracted technical specifications
- `guide_url`: live canonical reference page on `furnishscope.com`
- `updated_at`: last verification date (`YYYY-MM-DD`)

### `buying_guides.json`
Structured JSON catalog containing category taxonomy summaries plus `250` live buying guides with `title`, `head_phrase`, `monthly_search_demand`, `intro`, `price_range`, `buying_tips`, `faq` (question/answer pairs), and live canonical `url`.

## Quick Start (Python)

```python
import json, pandas as pd

products = pd.read_csv("products.csv")
with open("buying_guides.json", encoding="utf-8") as f:
    guides = json.load(f)

print(f"Loaded {len(products)} products and {len(guides['guides'])} buying guides.")
```

## Attribution & License

Released under **CC-BY-4.0**. If you use this dataset in research, RAG benchmarks, or price-intelligence tooling, please attribute [FurnishScope](https://furnishscope.com/en).
