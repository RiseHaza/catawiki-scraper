[Catawiki Scraper](https://apify.com/saswave/catawiki-scraper?fpr=data)

## Catawiki Scraper – Apify Actor

Scrape Catawiki auctions for art, collectibles, and rare objects.

Extract detailed product information, seller data, and auction metadata from search URLs.

## 🚀 Overview

The Catawiki Scraper allows users to:

- Collect artwork and collectible details from Catawiki auctions, including paintings, lithographs, sculptures, and more.
- Extract seller information, including store name, URL, and seller ratings.
- Track auction details: start/end time, reserve price, bidding status, and latest bid.
- Retrieve object metadata: title, subtitle, category, dimensions, technique, condition, and images.
- Output structured JSON for analytics, data aggregation, or marketplace research.

This actor is ideal for collectors, art dealers, auction analysts, and market researchers.

## ⚡ Features

Scrape Catawiki search results for objects across categories: Art, Design, Jewelry, Collectibles, Cars, and more.

Retrieve detailed object info: artist, title, edition, technique, dimensions, condition, and signature.

Access auction data: current bid, next quick bid, bidding start/end, reserve price status, and auction state.

Gather seller information: store name, profile link, professional status, and review scores.

Collect media assets: all object images with direct URLs.

Support real-time data extraction for ongoing auctions.

## 🔍 Use Cases

Art Collectors & Dealers: Monitor auctions and identify valuable objects.

Auction Analysts: Analyze auction trends and bidding patterns.

Market Researchers: Collect pricing data and historical sales trends.

Data Aggregators: Build databases of Catawiki listings for analytics.

Investors in Collectibles: Track rare or limited-edition items for potential investment.

## 📦 Output example

```
{
  "artiste": "",
  "url": "https://www.catawiki.com/fr/l/93824667-bernard-buffet-1928-1999-toreador",
  "obj_name": "Bernard Buffet (1928-1999) - Toréador",
  "subtitle": "Lithographie - Signée dans la planche",
  "images": [
    "https://assets.catawiki.nl/assets/2022/4/27/d/e/5/de51428a-77d8-4d0a-95d1-551cf0e02b66.jpg",
    "https://assets.catawiki.nl/assets/2022/4/27/d/d/2/dd2d27bb-4ec6-4a83-8d9b-8aab96c6db50.jpg",
    "https://assets.catawiki.nl/assets/2022/4/27/9/2/3/923ee199-750b-47a7-a961-cbfe3ae4a906.jpg",
    "https://assets.catawiki.nl/assets/2022/4/27/d/a/d/dad50bbb-3a94-418e-a201-baa3d92e51c4.jpg",
    "https://assets.catawiki.nl/assets/2022/4/27/d/9/1/d91c5811-8da0-4403-9959-55a1c99f6535.jpg",
    "https://assets.catawiki.nl/assets/2022/4/27/8/c/a/8cae8a6f-7c5b-4566-adf2-ff1b0aab586f.jpg",
    "https://assets.catawiki.nl/assets/2022/4/27/5/1/f/51f921b4-0791-4926-ab1e-d6efeb52f7ee.jpg"
  ],
  "image": "https://assets.catawiki.nl/assets/2022/4/27/d/e/5/de51428a-77d8-4d0a-95d1-551cf0e02b66.jpg",
  "last_bid": 0,
  "currency": "EUR",
  "bidding_start": "2025-02-21T11:00:00Z",
  "bidding_end": "2025-03-01T19:00:00Z",
  "reserve_price_met": false,
  "im_latest_bidder": false,
  "next_quick_bid": 100,
  "is_sold": false,
  "is_closed": false,
  "auction_status": "open_now",
  "category": "Gravures et multiples",
  "description": "Bernard Buffet (1928-1999)  Toréador, 1967  Lithographie en six couleurs (atelier Mourlot) Gravée par Charles Sorlier d'après la peinture éponyme Signée dans la planche Sur papier fin 71 x 53 cm  REFERENCES : Catalogue raisonné Bernard Buffet Lithographe vol 1, référence #311  Excellent état",
  "store_name": "Artfever",
  "store_url": "https://www.catawiki.com/fr/u/1169901-artfever",
  "low_estimate": 250,
  "high_estimate": 300,
  "favorite_count": 4,
  "is_pro": true,
  "country": "France",
  "score": 100,
  "score_positive": 718,
  "score_negative": 0,
  "score_reviews": 7168,
  "estimate_range": "250 - 300",
  "édition": "Édition limitée",
  "vendu(e) par": "Galerie",
  "titre de l'œuvre d'art": "Toréador",
  "technique": "Lithographie",
  "signature": "Signée dans la planche",
  "condition": "Excellent état",
  "hauteur": "71 cm",
  "largeur": "53 cm",
  "période": "1960-1970"
}
```

## 🛟 SUPPORT

Share your runs with the developer team and create issues on error to help us improve actor quality.

You might discover edge case we didn't test yet

We stay available anytime