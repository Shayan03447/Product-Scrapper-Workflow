# Salla Product Scraper (n8n)

Automated workflow that scrapes product data from Salla-based eCommerce stores and writes structured output to Google Sheets.

## What It Does

- Reads store URLs from an input Google Sheet
- Scrapes each store via [Jina AI Reader](https://jina.ai/reader) (`r.jina.ai`)
- Extracts product title, main image, and product URL
- Appends results to an output Google Sheet

Built for bulk catalog collection without manual page-by-page work.

## How It Works

```
Input Sheet (store URLs)
  → Normalize URLs
  → Loop per store
  → Fetch HTML via Jina AI
  → Extract product links
  → Loop per product
  → Extract title + image
  → Append to output sheet
```

**Two workflow files are included:**

| File | Notes |
|------|--------|
| `Scrapping workflow (1).json` | Original — two-step scrape (listing pages → products) |
| `Scrapping workflow copy.json` | Simplified — direct product link extraction; better custom-domain support |

## Requirements

- n8n (self-hosted or cloud)
- Google Sheets OAuth credentials
- Internet access

## Setup

1. Import either workflow JSON into n8n
2. Connect Google Sheets credentials
3. Point the input node to your sheet with a `brand_website_url` column
4. Point the output node to your results sheet
5. Run manually via **Execute workflow**

## Output Schema

| Column | Description |
|--------|-------------|
| `store` | Base store URL |
| `product_url` | Product page link |
| `title` | Product name |
| `image_url` | Main image (`og:image`) |

## Design Decisions

- **Jina AI** — avoids direct scraping blocks; no API key required for basic use
- **Wait nodes** — rate limiting between requests (3–10s) to reduce IP throttling
- **Code filters** — skip cart, checkout, search, and social links; dedupe product URLs
- **Salla-first** — URL patterns tuned for `salla.sa` and common Salla store structures

## Known Limits

- No price or description extraction yet
- Jina rate limits if requests are too fast
- Non-Salla or heavily dynamic sites may need workflow tweaks
- Occasional non-product images (logos/icons) may pass filters

## Roadmap

- Price and description extraction
- Retry logic and error reporting
- Proxy rotation for higher volume

## License

MIT
