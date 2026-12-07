# US Multi Unit Retail Brand Store Locations with Coordinates GitHub CLI 2026 Wave 42 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Retail Brand and Hospitality Store Locations Directory** (521,648 total rows across verified multi unit retail, restaurant, and hospitality brand store locations on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=us-brand-locations-geo-v2-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "US Multi Unit Retail Brand Store Locations with Coordinates GitHub CLI 2026 Wave 42"
```

## Sample Schema

Columns: `brand_label`, `scale_label`, `sector_label`, `cat_label`, `city_label`, `state_name`, `region_label`, `hours_label`, `wikidata_id`, `source_url`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/us-brand-locations-geo-v2-lists
* Browse the complete family catalog: https://specstream.ai/data/us-brand-locations-geo-v2-lists
* Pricing comparison (Retail Brand Store Locations CSV Guide 2026): https://specstream.ai/download-retail-brand-store-locations-csv-2026.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
