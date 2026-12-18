---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- question-answering
pretty_name: "Basket Brief — Grocery & Everyday Essentials Product Specs & Buying Guides Dataset"
tags:
- open-data
- product-specifications
- buying-guides
- price-benchmarks
- grocery-everyday-essentials
- basketbrief
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# Basket Brief — Grocery & Everyday Essentials Open Specs & Buying Guides Dataset

Structured open dataset of verified product entities, observed USD market price bands, technical attributes, and buyer-intent Q&A guides for **Grocery & Everyday Essentials**, curated from [Basket Brief](https://basketbrief.com/en).

- **Canonical Source:** [basketbrief.com](https://basketbrief.com/en)
- **Live Buying Guides Hub:** [https://basketbrief.com/en/guides](https://basketbrief.com/en/guides)
- **Live Reviews Index:** [https://basketbrief.com/en/reviews](https://basketbrief.com/en/reviews)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Vertical Domain | Grocery & Everyday Essentials |
| Active Taxonomy Categories | 12 |
| Product Entities Exported (`products.csv`) | 640 (of 640 active in source) |
| Buying Guides Exported (`buying_guides.json`) | 250 (of 2,217 live in source) |
| Observed Median Price Span | $1.50 – $649.99 USD (median $16.80) |

## Category Coverage

| Category | Live Buying Guides | Active Product Entities |
| :--- | ---: | ---: |
| [Pet Food, Treats & Litter](https://basketbrief.com/en/guides/pet-food-treats-litter) | 312 | 49 |
| [Household Cleaning & Paper Supplies](https://basketbrief.com/en/guides/paper-laundry-cleaning) | 271 | 116 |
| [Ready Meals, Canned Food & Baking](https://basketbrief.com/en/guides/ready-meals-canned-baking) | 271 | 47 |
| [Rice, Flour, Oil & Condiments](https://basketbrief.com/en/guides/rice-flour-oil-condiments) | 249 | 77 |
| [Snacks, Tea & Coffee](https://basketbrief.com/en/guides/snacks-tea-coffee) | 228 | 77 |
| [Party Supplies & Balloons](https://basketbrief.com/en/guides/party-supplies-balloons) | 193 | 35 |
| [Dairy, Beverages & Breakfast](https://basketbrief.com/en/guides/dairy-beverages-breakfast) | 183 | 29 |
| [Beer, Wine & Spirits](https://basketbrief.com/en/guides/beer-wine-spirits) | 182 | 15 |
| [Stationery, School & Office Consumables](https://basketbrief.com/en/guides/stationery-school-office) | 128 | 74 |
| [Personal Care & Hygiene](https://basketbrief.com/en/guides/personal-care-hygiene) | 88 | 102 |
| [Fresh, Chilled & Frozen](https://basketbrief.com/en/guides/fresh-chilled-frozen) | 73 | 4 |
| [Kitchen & Table Linens](https://basketbrief.com/en/guides/home-textiles-dining-storage) | 39 | 15 |

## Sample Benchmarked Products (`products.csv`)

| Product | Category | Observed Price Band (USD) | Active Offers | Key Specifications |
| :--- | :--- | :---: | ---: | :--- |
| Angel Soft Toilet Paper | Household Cleaning & Paper Supplies | $6.05–$46.99 | 12 | Type: Paper Towels; GTIN: 030400793912; Color: White; Material: Paper; Size: 320 sheet (Pack of 4); Style: 12 Mega Rolls (320 Sheets Each) |
| Fiber One Cereal | Dairy, Beverages & Breakfast | $7.45–$25.70 | 4 | Type: Original Bran; Size: 19.6 oz; Style: modern |
| Great Value Canola Oil | Rice, Flour, Oil & Condiments | $9.95–$13.75 | 4 | Type: Canola Oil |
| LouAna 100% Pure Coconut Oil | Rice, Flour, Oil & Condiments | $3.25–$8.75 | 4 | Type: Coconut Oil; GTIN: 022506934511; Style: Extra Virgin |
| PAM Original Cooking Spray | Rice, Flour, Oil & Condiments | $7.49–$11.18 | 4 | Type: Canola Oil |
| TINKYADA Brown Rice Pasta | Rice, Flour, Oil & Condiments | $12.89–$17.99 | 4 | — |
| Ajax P9933690 | Household Cleaning & Paper Supplies | $9.20–$10.66 | 4 | MPN: P9933690; Type: Dish Soap; GTIN: 035000498748; Capacity: 90 fl oz |
| Hefty Ultra | Household Cleaning & Paper Supplies | $17.49–$48.00 | 3 | MPN: 33gal/90, 33GAL90; Type: Trash Bag; GTIN: 013700016622; Color: Black; Capacity: 13 gal; Material: Plastic / PVC |
| Loop Dream | Personal Care & Hygiene | $27.49–$38.99 | 3 | MPN: EXPERIENCE2; Country/Region of Manufacture: China |
| Norforms Suppositories | Personal Care & Hygiene | $5.75–$13.99 | 3 | MPN: Deodorant Suppositories; Type: Feminine Care Deodorant; GTIN: 041608001280 |

## Top Buying Guides by Search Demand (`buying_guides.json`)

| Buying Guide | Category | Monthly Search Demand | Active Offers |
| :--- | :--- | ---: | ---: |
| [Energy Drink](https://basketbrief.com/en/guides/dairy-beverages-breakfast/energy-drink) | Dairy, Beverages & Breakfast | 232,500 | 0 |
| [Olive Oil](https://basketbrief.com/en/guides/rice-flour-oil-condiments/olive-oil) | Rice, Flour, Oil & Condiments | 206,150 | 17 |
| [Laundry Detergent](https://basketbrief.com/en/guides/paper-laundry-cleaning/laundry-detergent) | Household Cleaning & Paper Supplies | 179,380 | 19 |
| [Purina Pro Plan](https://basketbrief.com/en/guides/pet-food-treats-litter/purina-pro-plan) | Pet Food, Treats & Litter | 165,000 | 0 |
| [Trash Bag](https://basketbrief.com/en/guides/paper-laundry-cleaning/trash-bag) | Household Cleaning & Paper Supplies | 126,340 | 50 |
| [Dog Food](https://basketbrief.com/en/guides/pet-food-treats-litter/dog-food) | Pet Food, Treats & Litter | 106,650 | 13 |
| [Paper Towel](https://basketbrief.com/en/guides/paper-laundry-cleaning/paper-towel) | Household Cleaning & Paper Supplies | 79,630 | 1 |
| [Cat Litter](https://basketbrief.com/en/guides/pet-food-treats-litter/cat-litter) | Pet Food, Treats & Litter | 75,340 | 17 |
| [Personal Care Product](https://basketbrief.com/en/guides/personal-care-hygiene/personal-care-product) | Personal Care & Hygiene | 60,670 | 7 |
| [Raspberry Leaf Tea](https://basketbrief.com/en/guides/snacks-tea-coffee/raspberry-leaf-tea) | Snacks, Tea & Coffee | 60,500 | 1 |

## Files & Schema

### `products.csv`
Tabular benchmark of verified product entities (`640` rows):
- `entity_key`, `brand`, `model`, `canonical_name`: normalized product identity
- `category_key`, `category_name`: authoritative leaf category
- `offer_count`, `min_price_usd`, `median_price_usd`, `max_price_usd`, `currency`: real observed market offer statistics (empty when no active USD offer was recorded)
- `key_specs`: semicolon-delimited extracted technical specifications
- `guide_url`: live canonical reference page on `basketbrief.com`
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

Released under **CC-BY-4.0**. If you use this dataset in research, RAG benchmarks, or price-intelligence tooling, please attribute [Basket Brief](https://basketbrief.com/en).
