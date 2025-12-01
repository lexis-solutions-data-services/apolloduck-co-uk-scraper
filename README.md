# ⛵ ApolloDuck UK Scraper

![banner](https://i.ibb.co/Fk9KJQN2/Screenshot-2025-09-28-at-10-58-18-PM.png)

This Apify actor allows you to scrape boat listings from [ApolloDuck.co.uk](https://www.apolloduck.co.uk/), the UK's leading boat marketplace. Extract comprehensive boat data including prices, specifications, descriptions, images, and videos — perfect for marine market research, boat valuation, and maritime industry analysis.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-uQgzX2ukr4Cm52FYL-NuKqeHjcLz-unnamed_%281%29.jpg" alt="Apolloduck.co.uk Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/apolloduck-co-uk-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


---


## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.2` |
| **Last Update** | Dec 1, 2025 |

---



## 💻 Integration Examples

This repository includes example code showing how to integrate the `apolloduck-co-uk-scraper` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---


## 🚀 Key Features

- 🔎 Scrape listings from ApolloDuck search pages or individual boat detail pages
- ⛵ Comprehensive boat specifications (make, model, year, length, engine, hull type)
- 💰 Accurate pricing extraction in multiple currencies (GBP, EUR, USD)
- 📐 Dual length measurements (feet and meters) with automatic conversion
- 🎥 Video content extraction for boats with promotional videos
- 🖼️ High-resolution boat image URLs extraction (multiple formats)
- 📍 Location data
- 🌐 Proxy support for stable, anonymous scraping
- 📊 Detailed technical specifications table extraction

---

## ❓ Why Use This Actor

- ✅ **Fast & Reliable**: Processes thousands of boat listings in minutes
- ✅ **Rich Media Content**: Extract both images and videos from listings
- ✅ **Comprehensive Data**: Full boat specifications, pricing, and descriptions
- ✅ **Flexible Input**: Support for both bulk scraping and individual boat details
- ✅ **Smart Batching**: Built-in rate limiting and efficient request handling

---

## 👥 Who Is This Actor Suitable For?

- 🛥️ Boat dealers and marine brokers
- 📈 Marine market researchers and analysts
- 🧠 Data scientists studying boat pricing trends
- 🧰 Developers building boat search platforms
- 📚 Maritime industry researchers
- 💼 Boat insurance companies and valuers
- ⚓ Marina operators and boat rental services

---

## 📥 Input Schema

The actor accepts the following input parameters:

### Search Page URLs

```json
{
  "startUrls": [
    "https://www.apolloduck.co.uk/boats-for-sale",
    "https://www.apolloduck.co.uk/boats-for-sale/narrow-boats"
  ],
  "maxItems": 100,
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"]
  }
}
```

### Individual Boat Detail URLs

```json
{
  "startUrls": [
    "https://www.apolloduck.co.uk/boat/colecraft-60-cruiser-stern-for-sale/801903",
    "https://www.apolloduck.co.uk/boat/sealine-s41-for-sale/800123",
    "https://www.apolloduck.co.uk/boat/narrowboat-traditional-for-sale/795779"
  ],
  "maxItems": 50,
  "proxyConfiguration": {
    "useApifyProxy": true
  }
}
```

### Input Parameters

- **startUrls** (required): Array of ApolloDuck URLs to scrape. Supports both:
  - **Search page URLs**: Extract multiple boats from category/search pages
  - **Detail page URLs**: Extract individual boat details directly
- **maxItems** (optional): Maximum number of boats to scrape (default: 10, max: 10,000)
- **proxyConfiguration** (optional): Proxy settings for anonymous scraping

---

## 📤 Output Schema

Each scraped boat returns comprehensive structured data:

```json
[
  {
    "url": "https://www.apolloduck.co.uk/boat/colecraft-60-cruiser-stern-for-sale/801903",
    "id": "801903",
    "title": "For Sale: 60ft Colecraft 2025 Narrowboat",
    "price": 69000,
    "currency": "GBP",
    "location": "Broxbourne UK",
    "make": "Colecraft",
    "model": "60 Cruiser Stern",
    "year": "2025",
    "lengthFeet": 60,
    "lengthMeters": 18.29,
    "engine": "Beta 43 BHP K48801",
    "hull": "Steel",
    "category": "Narrowboat",
    "breadcrumbs": [
      "Narrow Boats",
      "Cruiser Stern",
      "Colecraft",
      "60 Cruiser Stern"
    ],
    "descriptionText": "2025 60ft Colecraft traditional Narrowboat with cruiser stern in unfitted Sailaway condition. Beta 43BHP engine 60KGF Bow Propeller Flooring and ballast Fully battoned out and spray insulated. Under-floor Insulation",
    "images": [
      "https://ics.apolloduck.com/RjfVIqlAvmhyzNlwxqGbuOTf-_A=/trim/290x387/smart/irs/image_bin/x/9726096.jpg",
      "https://ics.apolloduck.com/3TvmJluVXNyUIGf5rDVbFoelAZ4=/trim/290x387/smart/irs/image_bin/x/9707581.jpg",
      "https://ics.apolloduck.com/zV9kjGDUHLukDKupcBGcb70uGSI=/trim/290x387/smart/irs/image_bin/x/9726098.jpg"
    ],
    "videos": ["https://cache.apolloduck.com/video_bin/8708.mp4"],
    "specifications": {
      "Vessel type": "Narrowboat",
      "Builder": "Colecraft",
      "Make": "Colecraft",
      "Model": "60 Cruiser Stern",
      "Constructed": "2025",
      "No. of engines": "1",
      "Engine model": "Beta 43 BHP K48801",
      "Engine power": "43",
      "Fuel type": "Diesel",
      "Length over all": "60'",
      "Beam": "6' 10\"",
      "Maximum draft": "2' 6\"",
      "Hull material": "Steel"
    },
    "postedAt": "8 hours ago"
  }
]
```

### Output Fields

**Core Boat Data:**

- `id`, `title`, `url`, `price`, `currency`
- `location`, `descriptionText`

**Boat Specifications:**

- `make`, `model`, `year`, `category`
- `lengthFeet`, `lengthMeters` (automatic conversion)
- `engine`, `hull`

**Rich Media:**

- `images[]` - Array of high-resolution boat image URLs
- `videos[]` - Array of promotional video URLs (when available)

**Navigation & Categories:**

- `breadcrumbs[]` - Category hierarchy for boat classification

**Technical Details:**

- `specifications{}` - Complete technical specifications table
  - Vessel type, Builder, Construction year
  - Engine details, Fuel type, Power ratings
  - Dimensions (Length, Beam, Draft)
  - Hull material and construction details

**Posted Date:**

- `postedAt` - The time the listing was posted (e.g., "8 hours ago")

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!

Image Credit: https://www.apolloduck.co.uk/
