# Opentable Crawler — examples

Runnable examples for the **[OpenTable Scraper — Reviews, Restaurants & Availability](https://apify.com/bovi/opentable-scraper)** on Apify.

Scrape OpenTable restaurants AND individual reviews (reviewer, overall + food/service/ambience sub-ratings, text, dined date, helpful votes), plus availability and listings. By city, cuisine, or URL. Two PPE events: per restaurant + per review.

## What you get per record
`accepts_reservations` · `address` · `city` · `country` · `cuisine` · `cuisine_str` · `description` · `latitude` · `longitude` · `menu_url` · `name` · `opening_hours` · `phone` · `price_range` · `rating` · `record_type` · `restaurant_id` · `review_count` · `reviews` · `reviews_extracted` · `scraped_at` · `slug` · `state` · `street_address` · `url` · `zip_code`

## Quickstart
1. Get your Apify token: <https://console.apify.com/account/integrations>
2. Run a language example below. Both call the actor and print the results.

| Example | File |
|---|---|
| Python (`apify-client`) | [`examples/python/run.py`](examples/python/run.py) |
| JavaScript (`apify-client`) | [`examples/javascript/run.js`](examples/javascript/run.js) |
| Sample output (real records) | [`examples/sample_output.json`](examples/sample_output.json) |

## Example input
```json
{
  "city": "san-francisco",
  "maxItems": 10,
  "includeReviews": true,
  "maxReviewsPerRestaurant": 20
}
```

## Links
- **Actor on Apify Store:** <https://apify.com/bovi/opentable-scraper>
- **Apify client docs:** [Python](https://docs.apify.com/api/client/python/) · [JavaScript](https://docs.apify.com/api/client/js/)

---
_MIT-licensed examples. The actor runs on the caller's Apify account (you pay platform compute + per-result)._
