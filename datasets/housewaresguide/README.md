---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- question-answering
pretty_name: "Housewares Guide — Home Gear & Housewares Product Specs & Buying Guides Dataset"
tags:
- open-data
- product-specifications
- buying-guides
- price-benchmarks
- home-gear-housewares
- housewaresguide
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# Housewares Guide — Home Gear & Housewares Open Specs & Buying Guides Dataset

Structured open dataset of verified product entities, observed USD market price bands, technical attributes, and buyer-intent Q&A guides for **Home Gear & Housewares**, curated from [Housewares Guide](https://housewaresguide.com/en).

- **Canonical Source:** [housewaresguide.com](https://housewaresguide.com/en)
- **Live Buying Guides Hub:** [https://housewaresguide.com/en/guides](https://housewaresguide.com/en/guides)
- **Live Reviews Index:** [https://housewaresguide.com/en/reviews](https://housewaresguide.com/en/reviews)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Vertical Domain | Home Gear & Housewares |
| Active Taxonomy Categories | 21 |
| Product Entities Exported (`products.csv`) | 1,177 (of 1,177 active in source) |
| Buying Guides Exported (`buying_guides.json`) | 250 (of 3,745 live in source) |
| Observed Median Price Span | $1.99 – $6,999.99 USD (median $60.99) |

## Category Coverage

| Category | Live Buying Guides | Active Product Entities |
| :--- | ---: | ---: |
| [Bedding, Linens & Home Textiles](https://housewaresguide.com/en/guides/bedding-linens-home-textiles) | 395 | 120 |
| [Home Appliances](https://housewaresguide.com/en/guides/home-appliances) | 340 | 277 |
| [Laundry & Garment Care](https://housewaresguide.com/en/guides/laundry-garment-care) | 309 | 102 |
| [Household Cleaning & Paper Supplies](https://housewaresguide.com/en/guides/paper-laundry-cleaning) | 271 | 116 |
| [Bathroom Accessories](https://housewaresguide.com/en/guides/bath-fixtures-accessories) | 231 | 3 |
| [Mirrors, Wall Decor & Decorative Accessories](https://housewaresguide.com/en/guides/mirrors-wall-decor-accessories) | 223 | 16 |
| [Figurines, Statues & Ornaments](https://housewaresguide.com/en/guides/figurines-statues-ornaments) | 193 | 2 |
| [Home Security](https://housewaresguide.com/en/guides/home-security) | 190 | 237 |
| [Fans, Heaters & Humidifiers](https://housewaresguide.com/en/guides/air-comfort) | 180 | 42 |
| [Picture Frames & Photo Displays](https://housewaresguide.com/en/guides/picture-frames-photo-displays) | 177 | 3 |
| [Home & Desk Clocks](https://housewaresguide.com/en/guides/home-clocks) | 148 | 2 |
| [Wallpaper & Wall Stickers](https://housewaresguide.com/en/guides/wallpaper-wall-stickers) | 146 | 1 |

## Sample Benchmarked Products (`products.csv`)

| Product | Category | Observed Price Band (USD) | Active Offers | Key Specifications |
| :--- | :--- | :---: | ---: | :--- |
| GroundLuxe Grounding Sheet | Bedding, Linens & Home Textiles | $129.95–$189.95 | 31 | — |
| OGHom Steamer for Clothes | Laundry & Garment Care | $22.98–$39.99 | 14 | MPN: B0B9BKQ8S9; ASIN: B0B9BKQ8S9; Coupon: $64; PartnerBoost Commission: 15% |
| ZOSI C220 16CH 4K NVR | Home Security | $539.99–$899.99 | 12 | MPN: B0CKVXTHC4; ASIN: B0CKVXTHC4; PartnerBoost Commission: 8% |
| Angel Soft Toilet Paper | Household Cleaning & Paper Supplies | $6.05–$46.99 | 12 | Type: Paper Towels; GTIN: 030400793912; Color: White; Material: Paper; Size: 320 sheet (Pack of 4); Style: 12 Mega Rolls (320 Sheets Each) |
| GANZ Z8-D2V | Home Security | $49.90–$275.90 | 11 | Type: Dome; Color: As Photos |
| FLXXIE 6 Pack Microfiber Queen Pillowcases | Bedding, Linens & Home Textiles | $23.99–$23.99 | 10 | MPN: B0HVNNXDLX; ASIN: B0HVNNXDLX; PartnerBoost Commission: 15% |
| Tide Power PODS | Laundry & Garment Care | $27.49–$41.64 | 9 | Type: Laundry Detergent Pods; Color: Multicolor; Capacity: 45 Count; Country/Region of Manufacture: United States; Dimensions (L x W x H in.): 11.19 x 9.3 x 4.65 in.; Features: Wi… |
| FLXXIE Satin Bed Sheets | Bedding, Linens & Home Textiles | $26.99–$29.99 | 9 | MPN: B0F8VMVFZ8; ASIN: B0F8VMVFZ8; PartnerBoost Commission: 15% |
| Pelco IMS0DN10-1V | Home Security | $27.90–$58.90 | 7 | Type: Dome; Color: As Photos |
| Dyson V15 Detect | Smart Cleaning | $210.00–$629.00 | 7 | MPN: 368340-01; Type: Stick; Color: Yellow; Bagged/Bagless: Bagless; Capacity: 0.7 L; Charge Time: 4.5 hrs |

## Top Buying Guides by Search Demand (`buying_guides.json`)

| Buying Guide | Category | Monthly Search Demand | Active Offers |
| :--- | :--- | ---: | ---: |
| [Picture Frame](https://housewaresguide.com/en/guides/picture-frames-photo-displays/picture-frame) | Picture Frames & Photo Displays | 252,250 | 10 |
| [Ceiling Fan](https://housewaresguide.com/en/guides/air-comfort/ceiling-fan) | Fans, Heaters & Humidifiers | 220,450 | 158 |
| [Custom Picture Frame](https://housewaresguide.com/en/guides/picture-frames-photo-displays/custom-picture-frame) | Picture Frames & Photo Displays | 201,000 | 0 |
| [Duvet Cover](https://housewaresguide.com/en/guides/bedding-linens-home-textiles/duvet-cover) | Bedding, Linens & Home Textiles | 181,400 | 105 |
| [Laundry Detergent](https://housewaresguide.com/en/guides/paper-laundry-cleaning/laundry-detergent) | Household Cleaning & Paper Supplies | 179,380 | 19 |
| [Area Rug](https://housewaresguide.com/en/guides/rugs-curtains-blinds-window-treatments/area-rug) | Rugs, Curtains, Blinds & Window Treatments | 169,670 | 209 |
| [Storage Box](https://housewaresguide.com/en/guides/home-storage-organization/storage-box) | Home Storage & Organization | 135,200 | 216 |
| [Trash Bag](https://housewaresguide.com/en/guides/paper-laundry-cleaning/trash-bag) | Household Cleaning & Paper Supplies | 126,340 | 50 |
| [Wall Decor](https://housewaresguide.com/en/guides/mirrors-wall-decor-accessories/wall-decor) | Mirrors, Wall Decor & Decorative Accessories | 96,420 | 209 |
| [Table Lamp](https://housewaresguide.com/en/guides/lamps-indoor-lighting/table-lamp) | Lamps & Indoor Lighting | 96,000 | 63 |

## Files & Schema

### `products.csv`
Tabular benchmark of verified product entities (`1,177` rows):
- `entity_key`, `brand`, `model`, `canonical_name`: normalized product identity
- `category_key`, `category_name`: authoritative leaf category
- `offer_count`, `min_price_usd`, `median_price_usd`, `max_price_usd`, `currency`: real observed market offer statistics (empty when no active USD offer was recorded)
- `key_specs`: semicolon-delimited extracted technical specifications
- `guide_url`: live canonical reference page on `housewaresguide.com`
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

Released under **CC-BY-4.0**. If you use this dataset in research, RAG benchmarks, or price-intelligence tooling, please attribute [Housewares Guide](https://housewaresguide.com/en).
