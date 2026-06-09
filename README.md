[Classpass Fitness Scraper](https://apify.com/fortuitous_pirate/classpass-fitness-scraper?fpr=data)

# ClassPass - Fitness Venues & Classes Scraper

## Overview

Scrape ClassPass for fitness venues, class schedules, credits pricing, ratings, and availability. Fitness Venues & Classes Scraper. Supports filters (City, Activity Type).

## Features

- Search by keywords to find specific results
- Filter results by category or type
- Export data in JSON, CSV, or Excel formats
- Includes ratings and review data
- Captures pricing information
- Built-in proxy support for reliable data collection

## Use Cases

- **Find** - Find gym locations and compare amenities
- **Build** - Build fitness facility databases for market analysis
- **Track** - Track gym pricing and membership offerings
- **Research** - Research fitness industry expansion and trends

## Input Parameters

| Parameter | Type | Description | Default |
| --- | --- | --- | --- |
| `city` | string **(required)** | City to search for venues (e.g., 'new-york', 'los-angeles', 'chicago') | `new-york` |
| `activityType` | string | Filter by activity (e.g., 'yoga', 'cycling', 'pilates', 'strength-training', ... | `` |
| `scrapeClasses` | boolean | Whether to also scrape individual class schedules for each venue | true |
| `maxVenues` | integer | Maximum number of venues to scrape | `50` |
| `maxClassesPerVenue` | integer | Maximum number of classes to scrape per venue | `20` |
| `proxyConfiguration` | object | Proxy configuration for bypassing rate limits and Cloudflare protection | `{...}` |

## Output Example

Each result contains structured data like this:

```
{
  "city": "San Francisco",
  "activityFilter": "Sample activityFilter"
}
```

## Pricing

This actor uses pay-per-result pricing:

- **$0.001** per result
- **$1.00** per 1,000 results

No monthly fees. You only pay for what you scrape. [Apify Free plan](https://apify.com/pricing) includes $5/month in platform credits.

## How to Run

### Apify Console

1. Go to the [ClassPass - Fitness Venues & Classes Scraper](https://apify.com/fortuitous_pirate/classpass-fitness-scraper) actor page
2. Configure your input parameters
3. Click **Start** and wait for the results
4. Download data in JSON, CSV, or Excel format

### API

```
curl -X POST "https://api.apify.com/v2/acts/fortuitous_pirate~classpass-fitness-scraper/runs?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 10}'
```

### Python SDK

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("fortuitous_pirate/classpass-fitness-scraper").call(
    run_input={"maxItems": 10}
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Integration

Connect ClassPass - Fitness Venues & Classes Scraper with your existing tools and workflows:

- **API access** - Programmatic access via [Apify API](https://docs.apify.com/api/v2)
- **Webhooks** - Get notified when scraping completes
- **Scheduling** - Set up recurring runs on any schedule
- **Zapier / Make** - Connect with 5,000+ apps via [Apify integrations](https://apify.com/integrations)
- **Python / Node.js SDKs** - Native client libraries for easy integration