---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- question-answering
pretty_name: "GardenPulse Guide — Garden, Yard & Outdoor Living Product Specs & Buying Guides Dataset"
tags:
- open-data
- product-specifications
- buying-guides
- price-benchmarks
- garden-yard-outdoor-living
- gardenpulseguide
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# GardenPulse Guide — Garden, Yard & Outdoor Living Open Specs & Buying Guides Dataset

Structured open dataset of verified product entities, observed USD market price bands, technical attributes, and buyer-intent Q&A guides for **Garden, Yard & Outdoor Living**, curated from [GardenPulse Guide](https://gardenpulseguide.com/en).

- **Canonical Source:** [gardenpulseguide.com](https://gardenpulseguide.com/en)
- **Live Buying Guides Hub:** [https://gardenpulseguide.com/en/guides](https://gardenpulseguide.com/en/guides)
- **Live Reviews Index:** [https://gardenpulseguide.com/en/reviews](https://gardenpulseguide.com/en/reviews)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Vertical Domain | Garden, Yard & Outdoor Living |
| Active Taxonomy Categories | 23 |
| Product Entities Exported (`products.csv`) | 964 (of 964 active in source) |
| Buying Guides Exported (`buying_guides.json`) | 250 (of 4,946 live in source) |
| Observed Median Price Span | $2.99 – $4,895.00 USD (median $97.92) |

## Category Coverage

| Category | Live Buying Guides | Active Product Entities |
| :--- | ---: | ---: |
| [Pools & Spas](https://gardenpulseguide.com/en/guides/pools-spas) | 662 | 36 |
| [Residential Outdoor Power Equipment](https://gardenpulseguide.com/en/guides/residential-outdoor-power-equipment) | 573 | 171 |
| [Outdoor Structures, Shade & Awnings](https://gardenpulseguide.com/en/guides/outdoor-structures-shade-awnings) | 466 | 73 |
| [Lawn Care](https://gardenpulseguide.com/en/guides/lawn-care) | 439 | 67 |
| [Patio Furniture](https://gardenpulseguide.com/en/guides/patio-furniture) | 397 | 155 |
| [Watering & Irrigation](https://gardenpulseguide.com/en/guides/watering-irrigation) | 379 | 80 |
| [Greenhouse & Hydroponics](https://gardenpulseguide.com/en/guides/greenhouse-hydroponics) | 303 | 78 |
| [Chicken Coops & Runs](https://gardenpulseguide.com/en/guides/chicken-coops-runs) | 298 | 30 |
| [Garden Fencing & Privacy Screens](https://gardenpulseguide.com/en/guides/garden-fencing-privacy-screens) | 173 | 9 |
| [Raised Garden Beds & Planters](https://gardenpulseguide.com/en/guides/raised-garden-beds-planters) | 169 | 7 |
| [Outdoor Storage](https://gardenpulseguide.com/en/guides/outdoor-storage) | 165 | 28 |
| [Garden Tools](https://gardenpulseguide.com/en/guides/garden-tools) | 159 | 86 |

## Sample Benchmarked Products (`products.csv`)

| Product | Category | Observed Price Band (USD) | Active Offers | Key Specifications |
| :--- | :--- | :---: | ---: | :--- |
| TBvechi Two-frame Honey Machine | Honey Extraction & Packaging | $86.17–$99.16 | 9 | Type: Honey Extractor; Material: Stainless steel |
| Aosom Outsunny Metal Outdoor Privacy | Garden Fencing & Privacy Screens | $102.99–$152.48 | 6 | MPN: B0DSKCJ8NY; ASIN: B0DSKCJ8NY; PartnerBoost Commission: 12% |
| MECHEER Garden Tools Set | Garden Tools | $11.57–$21.99 | 6 | Type: Garden Hand Tool Set; Color: Orange; Material: Aluminum; Style: Garden Tool Set-Orange |
| RoyalCraft Aluminum Patio Furniture | Patio Furniture | $399.99–$1,179.99 | 6 | MPN: B0DRVPT5FD; ASIN: B0DRVPT5FD; Coupon: $10; PartnerBoost Commission: 10% |
| Aiper IrriSense 2 | Watering & Irrigation | $220.00–$319.00 | 5 | MPN: WR2; Type: Pool Vacuum; Color: Gray; Control Style: App Control; Country/Region of Manufacture: China; Cover Area: 2400~4800sqft |
| Aosom Outsunny Outdoor Glider Chair | Patio Furniture | $71.97–$89.99 | 5 | MPN: B07N7DG5BF; ASIN: B07N7DG5BF; PartnerBoost Commission: 12% |
| RoyalCraft Outdoor Patio Furniture Set | Patio Furniture | $249.99–$689.99 | 5 | MPN: B0F5WPJWCS; ASIN: B0F5WPJWCS; Coupon: $392; PartnerBoost Commission: 10% |
| Chin Emperor Inc. Gardentools | Garden Tools | $246.98–$253.03 | 4 | MPN: 6; Color: black; Dimensions: 59.84 x 16.15 x 5.7 inches; Features: Durable / Ergonomic; Handle Material: Wood; Number of Items: 6 |
| NAIZEA Inflatable Hot Tub | Pools & Spas | $428.99–$509.98 | 4 | Type: Inflatable Hot Tub; Color: Black; Bubble Jets: 120; Cable Length: 5.2M; Capacity: 240 gal; Country/Region of Manufacture: China |
| Aosom Outsunny Garden Compost Bin | Garden Tools | $56.04–$59.99 | 4 | MPN: B09B4RLNJ2; ASIN: B09B4RLNJ2; PartnerBoost Commission: 12% |

## Top Buying Guides by Search Demand (`buying_guides.json`)

| Buying Guide | Category | Monthly Search Demand | Active Offers |
| :--- | :--- | ---: | ---: |
| [Chicken Coop](https://gardenpulseguide.com/en/guides/chicken-coops-runs/chicken-coop) | Chicken Coops & Runs | 384,340 | 310 |
| [Raised Garden Bed](https://gardenpulseguide.com/en/guides/raised-garden-beds-planters/raised-garden-bed) | Raised Garden Beds & Planters | 204,160 | 361 |
| [Storage Shed](https://gardenpulseguide.com/en/guides/outdoor-storage/storage-shed) | Outdoor Storage | 195,540 | 39 |
| [Shed](https://gardenpulseguide.com/en/guides/outdoor-structures-shade-awnings/shed) | Outdoor Structures, Shade & Awnings | 194,580 | 243 |
| [Inflatable Jacuzzi Tub](https://gardenpulseguide.com/en/guides/pools-spas/inflatable-jacuzzi-tub) | Pools & Spas | 181,000 | 0 |
| [Garden Shed](https://gardenpulseguide.com/en/guides/outdoor-structures-shade-awnings/garden-shed) | Outdoor Structures, Shade & Awnings | 160,200 | 111 |
| [Outdoor Furniture](https://gardenpulseguide.com/en/guides/patio-furniture/outdoor-furniture) | Patio Furniture | 151,080 | 186 |
| [Chicken Run](https://gardenpulseguide.com/en/guides/chicken-coops-runs/chicken-run) | Chicken Coops & Runs | 138,540 | 84 |
| [Inflatable Hot Tub](https://gardenpulseguide.com/en/guides/pools-spas/inflatable-hot-tub) | Pools & Spas | 120,390 | 24 |
| [Chicken Feeder](https://gardenpulseguide.com/en/guides/chicken-feeders-waterers/chicken-feeder) | Chicken Feeders & Waterers | 115,380 | 25 |

## Files & Schema

### `products.csv`
Tabular benchmark of verified product entities (`964` rows):
- `entity_key`, `brand`, `model`, `canonical_name`: normalized product identity
- `category_key`, `category_name`: authoritative leaf category
- `offer_count`, `min_price_usd`, `median_price_usd`, `max_price_usd`, `currency`: real observed market offer statistics (empty when no active USD offer was recorded)
- `key_specs`: semicolon-delimited extracted technical specifications
- `guide_url`: live canonical reference page on `gardenpulseguide.com`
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

Released under **CC-BY-4.0**. If you use this dataset in research, RAG benchmarks, or price-intelligence tooling, please attribute [GardenPulse Guide](https://gardenpulseguide.com/en).
