---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
pretty_name: "MallFlare Cross-Category Retail Catalog & Logistics Specs Dataset"
tags:
- open-data
- ecommerce-catalog
- product-specifications
- retail-taxonomy
- logistics-dimensions
- mallflare
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# MallFlare — Cross-Category Direct Retail Catalog & Logistics Specs Dataset

Structured open dataset of cross-category retail taxonomy hubs, physical SKU shipping specifications (weight, package dimensions, variant counts, fulfillment regions), and category demand benchmarks curated from [MallFlare](https://mallflare.com/).

- **Canonical Storefront:** [mallflare.com](https://mallflare.com/)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Active Category Hubs in Source | 547 |
| Total Listed SKUs Across Hubs | 56,645 |
| Sampled Public SKUs (`products.csv`) | 1,000 |
| Category Hubs Exported (`buying_guides.json`) | 250 |

## Top Live Category Hubs (`buying_guides.json`)

| Category Hub | Listed SKUs | Monthly Search Demand |
| :--- | ---: | ---: |
| [Metal Signs & Wall Plaques](https://mallflare.com/mallflare-hub-wall-signs-plaques-460dbbe5d9) | 1,948 | 65,450 |
| [Patio Furniture](https://mallflare.com/mallflare-hub-patio-furniture-5bbd6a05ad) | 1,750 | 2,404,430 |
| [Christmas Decorations](https://mallflare.com/mallflare-hub-christmas-decorations-5c6252cdcf) | 1,549 | 1,492,270 |
| [Women's Clothing](https://mallflare.com/mallflare-hub-womens-clothing-af5579b60b) | 1,442 | 1,200,420 |
| [Suspension, Steering & Brake Parts](https://mallflare.com/mallflare-hub-car-suspension-steering-brakes-b0558b9022) | 1,273 | 1,151,240 |
| [Engine, Exhaust & Fuel System Parts](https://mallflare.com/mallflare-hub-car-engine-exhaust-parts-a971b73e78) | 1,185 | 1,916,930 |
| [Household Cleaning & Paper Supplies](https://mallflare.com/mallflare-hub-paper-laundry-cleaning-831a009e53) | 1,163 | 1,307,950 |
| [Ride-On Toys](https://mallflare.com/mallflare-hub-ride-on-toys-5f19b041b1) | 1,082 | 846,000 |
| [Home Storage & Organization](https://mallflare.com/mallflare-hub-home-storage-organization-bfb09ae4d8) | 1,077 | 576,420 |
| [Desks, Office Chairs & Filing Furniture](https://mallflare.com/mallflare-hub-desks-office-chairs-filing-furniture-a0587927f6) | 986 | 1,193,010 |
| [Coffee, Side & Living Room Tables](https://mallflare.com/mallflare-hub-coffee-side-living-room-tables-81afe8a390) | 923 | 787,250 |
| [Outdoor Structures, Shade & Awnings](https://mallflare.com/mallflare-hub-outdoor-structures-shade-awnings-adbbac1ca8) | 896 | 1,187,960 |
| [Raised Garden Beds & Planters](https://mallflare.com/mallflare-hub-raised-garden-beds-planters-17d6041d29) | 823 | 593,480 |
| [Cabinets, Sideboards & TV Stands](https://mallflare.com/mallflare-hub-cabinets-sideboards-tv-stands-b165bb0551) | 812 | 1,402,320 |
| [Outdoor Lighting & Decor](https://mallflare.com/mallflare-hub-outdoor-lighting-decor-3bbebf1fa5) | 712 | 693,390 |

## Sample SKU Logistics & Variant Specs (`products.csv`)

| Product Title | Category | Variants | Weight (kg) | Fulfillment Origin |
| :--- | :--- | ---: | :---: | :---: |
| CIFbuy Vintage Toilet Plaque Decor 8x8 Inch Round French Aluminum Sign 2D Flat Bathroom Wall Art For Home Restaurant Cafe Office Shop | Metal Signs & Wall Plaques | 1 | 0.08 | US |
| CIFbuy Vintage Aluminum Decorative Plaque Hanging Sign For Street Patio Shop Creative Home Wall Decor | Metal Signs & Wall Plaques | 1 | 0.1 | US |
| CIFbuy 1pc 8x8in Italian Shop Decorative Sign, "" 2D Flat Round Plaque, Vintage Kitchen Bar Restaurant Wall Decor | Metal Signs & Wall Plaques | 1 | 0.08 | US |
| CIFbuy Vintage Metal Wall Art Proprietary Defense Passer Sign, Retro Rustic Plaque For Home Office Shop Museum Entrance, 8x12 Inch 2D | Metal Signs & Wall Plaques | 1 | 0.08 | US |
| CIFbuy Vintage Welcome Coach Bus Metal Tin Sign Black & White Garage Shop Office Outdoor Wall Decor | Metal Signs & Wall Plaques | 1 | 0.1 | US |
| CIFbuy Vintage Santa Sleigh Metal Tin Sign - Christmas Indoor Outdoor Decorative Hanging Iron Art - Perfect Gift For | Metal Signs & Wall Plaques | 1 | 0.15 | US |
| CIFbuy Vintage Metal Sign Reindeer Crossing Christmas Decor, 1pc Decorative Wall For Garden Patio Farmhouse | Metal Signs & Wall Plaques | 1 | 0.15 | US |
| CIFbuy Vintage Christmas Metal Sign Santa Claus Tree Gifts Snowflakes Holly Candy Canes Festive Holiday Decor | Metal Signs & Wall Plaques | 1 | 0.15 | US |
| CIFbuy Vintage Santa Sleigh Metal Tin Sign Christmas Indoor Outdoor Hanging Iron Art Decor Perfect Gift | Metal Signs & Wall Plaques | 1 | 0.15 | US |
| CIFbuy 1pc Rustic Metal Tin Sign Farmhouse Flower Hummingbird Wall Art, Art, Quote Decor For Bedroom Living Ro FaikTok, Self-bickup Logiop Ro） | Metal Signs & Wall Plaques | 1 | 0.08 | US |

## Files & Schema

- `products.csv`: `1,000` real published SKUs with `product_key`, `title`, `brand`, `category_key`, `category_name`, `variant_count`, `weight_kg`, `dimensions_cm`, `fulfillment_origins`, `free_shipping`, `availability_status`, `category_hub_url`, and `updated_at`.
- `buying_guides.json`: `250` live storefront category hubs with SKU counts, monthly demand, taxonomy paths, and live `https://mallflare.com/...` URLs.

## Attribution & License

Released under **CC-BY-4.0**. Please attribute [MallFlare](https://mallflare.com/) when using this dataset.
