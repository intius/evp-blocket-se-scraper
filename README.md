# Blocket.se Scraper & Unofficial API (Python, Node.js, MCP)

[Run Blocket.se Scraper - Swedish Classifieds Data on Apify](https://apify.com/evpp/blocket-se) to export Blocket.se data as clean JSON, CSV, Excel, or an API feed. This repository is a developer quick-start kit with working Python and Node.js clients, an MCP configuration, a real sample dataset, and an n8n automation template.

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-orange)](https://apify.com/evpp/blocket-se)

[Open the documentation and crawlable sample explorer](https://intius.github.io/evp-labs-data-extractors/actors/blocket-se/) for quick inputs, integration links, real sample rows, and ready-made task examples.

## Why use this Blocket.se scraper?

- Export Blocket.se data without building or maintaining a custom scraper
- Get flat, schema documented JSON ready for analytics, lead generation, market research, and AI agents
- Run manually, on a schedule, through the Apify API, or through MCP compatible AI tools
- Use the included 25+ row sample dataset to prototype before running the live Actor

Built for Swedish car dealers, marketplace resellers, price monitors, lead-gen.

## Quick start on Apify

Open [https://apify.com/evpp/blocket-se](https://apify.com/evpp/blocket-se) and use this input:

```json
{
  "category": "bilar",
  "searchQuery": "",
  "region": "",
  "minPrice": 0,
  "maxPrice": 0,
  "sort": "PUBLISHED_DESC",
  "maxItems": 10
}
```

## Python

```bash
pip install -r requirements.txt
export APIFY_TOKEN=your_apify_token
python python/run.py
```

On Windows PowerShell, use `$env:APIFY_TOKEN="your_apify_token"` instead of `export`.

## Node.js

```bash
npm install
export APIFY_TOKEN=your_apify_token
node node/run.mjs
```

## MCP and AI agents

Add the hosted Apify MCP server from `mcp-config.json` to your MCP client:

```json
{
  "mcpServers": {
    "apify": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=evpp/blocket-se"
    }
  }
}
```

Then ask your agent to run `evpp/blocket-se`, inspect the output schema, or export the latest dataset. The direct MCP URL is `https://mcp.apify.com/?tools=evpp/blocket-se`.

For multi-source public data agents, use the [EVP Public Data MCP server](https://github.com/intius/evp-public-data-mcp). It is published in the Official MCP Registry as `io.github.intius/evp-public-data-mcp` and is also available as a one-click Claude Desktop MCPB release.

## n8n automation

Import `n8n-workflow.json` into n8n, select your Apify credential, replace the webhook placeholder, and activate the schedule. The workflow runs the Actor every morning and posts fresh dataset items to your webhook.

## Output schema

| Field | Type | Description |
|---|---|---|
| `id` | integer | Blocket listing ID (from the ad URL) |
| `title` | string | Listing title as shown in search results |
| `url` | string | Canonical Blocket ad URL |
| `price` | integer | Listed price in SEK |
| `priceCurrency` | string | ISO currency of the listed price (SEK) |
| `priceExVat` | integer | Price excluding VAT in SEK (business/dealer ads) |
| `category` | string | Blocket category label the item was scraped under |
| `categoryPath` | string | Human-readable Blocket section path |
| `location` | string | Seller location shown on the card (city or district) |
| `publishedAt` | string | Approximate ISO timestamp derived from the card's relative age |
| `publishedText` | string | Relative age text shown on the card, in Swedish |
| `imageUrl` | string | Main listing image on images.blocketcdn.se |
| `sellerType` | string | Seller type: private or business |
| `sellerName` | string | Dealer or company name when the ad is a business listing |
| `shipping` | boolean | True when the card shows the 'Kan skickas' (can be shipped) flag |
| `paidPlacement` | boolean | True when the ad is a promoted 'Betald placering' placement |
| `condition` | string | Item condition from structured data (new or used) |
| `description` | string | Short listing description or vehicle subtitle (trimmed to ~400 chars) |
| `parameters` | object | Named listing attributes such as brand, model, fuel, transmission, color, size and raw attribute chips |
| `param_year` | integer | Model year (vehicles) |
| `param_mileage_mil` | integer | Mileage in Swedish mil (1 mil = 10 km) |
| `param_mileage_km` | integer | Mileage in kilometres |
| `param_range_km` | integer | Advertised electric range in kilometres |
| `param_power_hp` | integer | Engine power in horsepower when listed |
| `param_power_kw` | integer | Engine power in kilowatts when listed |
| `param_engine_cc` | integer | Engine displacement in cc when listed |
| `param_storage_gb` | integer | Storage capacity in GB for electronics (phones, drives) |

## Real sample output

The first sanitized row from the included sample dataset:

```json
{
  "id": 28297416,
  "title": "Skoda Octavia",
  "url": "https://www.blocket.se/mobility/item/28297416",
  "price": 199900,
  "priceCurrency": "SEK",
  "category": "Bilar",
  "categoryPath": "Blocket Mobility > Bilar",
  "location": "Uppsala",
  "publishedAt": "2026-12-04T13:03:05.661Z",
  "publishedText": "Nu",
  "imageUrl": "https://images.blocketcdn.se/dynamic/default/item/28297416/673bcb88-9b39-41df-9528-036e6d5397c0",
  "sellerType": "business",
  "sellerName": "Niemi Bil Uppsala",
  "paidPlacement": false,
  "condition": "used",
  "description": "2.0 Style 190 HK S&V-hjul/Dragkrok/Kamera/Canton/Pvärm",
  "param_year": 2019,
  "param_mileage_mil": 8388,
  "param_mileage_km": 83880,
  "parameters": {
    "brand": "Skoda",
    "model": "Octavia",
    "fuel": "Bensin",
    "transmission": "Automatisk",
    "sellerExtras": "Bytesrätt"
  }
}
```

## Files in this kit

| File | Purpose |
|---|---|
| `python/run.py` | Working Python Apify API example |
| `node/run.mjs` | Working Node.js Apify API example |
| `mcp-config.json` | MCP server configuration for AI agents |
| `sample-output.json` | First five sanitized sample rows |
| `dataset-snapshot.csv` | 25+ row evaluation snapshot |
| `DATASET_CARD.md` | Dataset documentation and provenance |
| `n8n-workflow.json` | Scheduled n8n automation template |

## Fresh data

This repository contains a static evaluation sample. For current data, run the live Actor: https://apify.com/evpp/blocket-se

## Responsible use

The Actor reads public data from `blocket.se`. Review the source site's terms and applicable privacy rules before production use.
