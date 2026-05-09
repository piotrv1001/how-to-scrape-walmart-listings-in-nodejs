# How to Scrape Walmart Product Listings in Node.js

A minimal Node.js example showing how to scrape Walmart product listings using the [Walmart Listings Scraper](https://apify.com/piotrv1001/walmart-listings-scraper) actor on Apify. Instead of building a scraper from scratch (handling proxies, anti-bot, rendering, pagination), this example calls a ready-made Apify actor and prints the results.

![Walmart Listings Scraper results](./walmart_results.png)

## What this example does

- Calls the `piotrv1001/walmart-listings-scraper` actor on Apify
- Passes Walmart category and search URLs as input
- Waits for the run to finish
- Fetches the resulting dataset items
- Prints each scraped product to the console

## Prerequisites

- Node.js 18+
- An [Apify account](https://console.apify.com/sign-up)
- Your Apify API token (find it in [Apify Console → Settings → Integrations](https://console.apify.com/account/integrations))

## Installation

```bash
npm install
```

## Environment setup

Copy `.env.example` to `.env` and add your Apify API token:

```bash
cp .env.example .env
```

```env
APIFY_TOKEN=your_apify_token_here
```

## Usage

```bash
npm start
```

## Code example

```js
import { ApifyClient } from 'apify-client';
import 'dotenv/config';

// Initialize the ApifyClient with your Apify API token
// Set APIFY_TOKEN in your .env file (copy .env.example to get started)
const client = new ApifyClient({
    token: process.env.APIFY_TOKEN,
});

// Prepare Actor input
const input = {
    "searchUrls": [
        "https://www.walmart.com/browse/mens-clothing/5438_133197_5162252?povid=ApparelNav_APPAREL_FLP_CP_Hubspokes_Cat_Mens",
        "https://www.walmart.com/search?typeahead=&query=garden%20soil"
    ],
    "proxyConfiguration": {
        "useApifyProxy": true,
        "apifyProxyGroups": [
            "RESIDENTIAL"
        ],
        "apifyProxyCountry": "US"
    }
};

// Run the Actor and wait for it to finish
const run = await client.actor("piotrv1001/walmart-listings-scraper").call(input);

// Fetch and print Actor results from the run's dataset (if any)
console.log('Results from dataset');
console.log(`💾 Check your data here: https://console.apify.com/storage/datasets/${run.defaultDatasetId}`);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
items.forEach((item) => {
    console.dir(item);
});

// 📚 Want to learn more 📖? Go to → https://docs.apify.com/api/client/js/docs
```

## Example output

See [`sample-output.json`](./sample-output.json) for a small mock of what the actor returns. Each product item includes:

- `name` — product title
- `price` — current price
- `brand` — brand name (when available)
- `image` — product image URL
- `url` — product detail page URL
- `averageRating` — average customer rating
- `numberOfReviews` — review count
- `sellerName` — seller (e.g. `Walmart.com` or third-party)
- `availabilityStatus` — `In stock`, `Out of stock`, etc.
- `flag` — promo badge (e.g. `500+ bought since yesterday`)
- `isSponsored` — whether the listing is a sponsored result

## Use cases

- **Price monitoring** — track competitor prices across Walmart categories
- **Product research** — discover top-selling and best-rated products in a niche
- **Catalog enrichment** — pull product images, ratings, and seller info into your own database
- **Market intelligence** — measure assortment depth and sponsored-listing share by category
- **Lead generation** — identify third-party sellers on Walmart Marketplace

## Try the actor on Apify

**[Open the Walmart Listings Scraper on Apify](https://apify.com/piotrv1001/walmart-listings-scraper)**

## Related resources

- Full guide: [How to Scrape Walmart Product Listings](https://www.falconscrape.com/blog/how-to-scrape-walmart-product-listings)
- [Apify Client for JavaScript docs](https://docs.apify.com/api/client/js/docs)

## License

MIT
