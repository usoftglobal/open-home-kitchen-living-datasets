# Open Home, Kitchen, Furniture, Garden & Retail Catalog Spec Datasets

Open CC-BY-4.0 structured product specifications, observed USD price bands, and buying guide datasets across kitchen appliances, housewares, furniture, garden & patio, everyday essentials, and cross-category retail catalogs.

All sub-datasets in this repository are extracted from verified production product entities, observed USD market offers, and live buying guide taxonomies (`snapshot: 2026-12-18`). Each subdirectory is self-contained and ready for direct consumption in Python/Pandas, HuggingFace Datasets, Kaggle, and Zenodo (DOI).

## Included Datasets (6 Vertical Collections)

| Dataset Directory | Vertical Scope | Categories | Exported Products (`products.csv`) | Exported Guides (`buying_guides.json`) |
| :--- | :--- | ---: | ---: | ---: |
| [`datasets/kitchengearwise/`](./datasets/kitchengearwise/) | Kitchen Gear & Appliances | 34 | 1,200 | 250 |
| [`datasets/housewaresguide/`](./datasets/housewaresguide/) | Home Gear & Housewares | 21 | 1,177 | 250 |
| [`datasets/furnishscope/`](./datasets/furnishscope/) | Furniture & Home Furnishings | 14 | 572 | 250 |
| [`datasets/gardenpulseguide/`](./datasets/gardenpulseguide/) | Garden, Yard & Outdoor Living | 23 | 964 | 250 |
| [`datasets/basketbrief/`](./datasets/basketbrief/) | Grocery & Everyday Essentials | 12 | 640 | 250 |
| [`datasets/mallflare/`](./datasets/mallflare/) | Cross-Category Direct Retail Catalog | 250 | 1,000 | 250 |
| **Total** | **6 datasets** | **354** | **5,553** | **1,500** |

## Directory Layout

Each subdirectory under `datasets/<slug>/` includes:

- `products.csv` — Normalized product entities, technical specifications, and real observed USD market offer statistics (where available).
- `buying_guides.json` — Structured buying guide metadata, monthly search demand, selection criteria, and buyer FAQs.
- `README.md` — Dataset card with HuggingFace Datasets YAML frontmatter, comparison tables, and canonical source attribution.
- `dataset-metadata.json` — Pre-configured Kaggle dataset metadata (`CC-BY-4.0`).
- `zenodo.json` — Pre-configured Zenodo DOI deposit metadata (`CC-BY-4.0`).

## Data Quality & Methodology

1. **Zero Synthetic Values:** Every entity, price band, demand metric, and specification is exported directly from verified production records. Missing offer prices remain empty rather than imputed.
2. **Independent Verticals:** Each sub-dataset is documented independently with attribution to its own canonical source.
3. **Open License:** All files in this repository are published under [CC-BY-4.0](./LICENSE).
