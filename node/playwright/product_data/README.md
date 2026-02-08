# Flipkart Product Data Scraper - Playwright (Node.js)

This Node.js scraper uses Playwright to efficiently extract comprehensive product information from Flipkart. Featuring built-in stealth plugins and ScrapeOps proxy integration, it is designed to bypass anti-bot measures while capturing detailed product specs, pricing, and reviews.

## Table of Contents

- [What This Scraper Extracts](#what-this-scraper-extracts)
- [Quick Start](#quick-start)
- [Supported URLs](#supported-urls)
- [Configuration](#configuration)
- [Output Schema](#output-schema)
- [Anti-Bot Protection](#anti-bot-protection)
- [How It Works](#how-it-works)
- [Error Handling & Troubleshooting](#error-handling--troubleshooting)
- [Alternative Implementations](#alternative-implementations)

## What This Scraper Extracts

- **Product Identity**: Name, Brand, Category, and Product ID
- **Pricing**: Current Price, Pre-discount Price, and Currency (INR)
- **Ratings & Reviews**: Aggregate rating values, review counts, and detailed individual review lists (author, content, date, rating, title)
- **Media**: High-resolution product images (URLs and alt text) and video links
- **Specifications**: Detailed technical specifications and serial numbers
- **Availability**: Stock status (e.g., "in_stock")
- **Seller Info**: Detailed seller information and ratings
- **Marketing**: Product description and bulleted feature lists

## Quick Start

### Prerequisites

- Node.js 14 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
npm install playwright cheerio
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```javascript
const API_KEY = "YOUR-API-KEY";
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd node/playwright/product_data
```

2. Edit the URLs in `scraper/flipkart_scraper_product_data_v1.js`:

```javascript
// In flipkart_scraper_product_data_v1.js
const url = "https://www.flipkart.com/apple-iphone-16-black-128-gb/p/itmb07d67f995271";
```

3. Run the scraper:

```bash
node flipkart_scraper_product_data_v1.js
```

The scraper will generate a timestamped JSONL file (e.g., `Flipkart_com_product_data_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_data.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- Standard Product Pages: `https://www.flipkart.com/[product-slug]/p/[product-id]`
- Seller Information Pages: `/sellers?pid=[product-id]`
- Media Embeds: `https://www.youtube.com/embed/` (for product videos)

Example valid URL: `https://www.flipkart.com/apple-iphone-16-black-128-gb/p/itmb07d67f995271`

## Configuration

### Scraper Parameters

The scraper supports several configuration options. See the scraper code for available parameters.

### ScrapeOps Configuration

The scraper can use ScrapeOps for anti-bot protection and request optimization:

```javascript
// ScrapeOps proxy configuration
const proxyUrl = `https://proxy.scrapeops.io/v1/?api_key=${API_KEY}`;
```

**ScrapeOps Features:**
- Proxy rotation (may help reduce IP blocking)
- Request header optimization (can help reduce detection)
- Rate limiting management
- Note: CAPTCHA challenges may occur depending on site behavior and cannot be guaranteed to be resolved automatically

## Output Schema

The scraper outputs data in JSONL format (one JSON object per line). Each object contains:

| Field | Type | Description |
| :--- | :--- | :--- |
| `aggregateRating` | object | Object containing ratingValue, reviewCount, and best/worst ratings |
| `availability` | string | Current stock status (e.g., in_stock) |
| `brand` | string | The manufacturer or brand name |
| `category` | string | Product category classification |
| `currency` | string | Currency code (typically INR) |
| `description` | string | Full text product description |
| `features` | array | Array of key highlight strings |
| `images` | array | Array of objects containing image URLs and alt text |
| `name` | string | Full product title |
| `preDiscountPrice` | integer | Original price before discounts |
| `price` | integer | Final selling price |
| `productId` | string | Unique Flipkart product identifier |
| `reviews` | array | Array of objects with author, content, and rating |
| `seller` | object | Information about the merchant selling the product |
| `serialNumbers` | array | List of serial or model numbers |
| `specifications` | array | Technical specs grouped by attributes |
| `url` | string | The direct URL of the scraped product |
| `videos` | array | List of associated video links |

### Field Descriptions

- **aggregateRating** (object): Contains nested data including the average star rating and total number of reviews.
- **availability** (string): Indicates if the item is currently available for purchase.
- **brand** (string): The brand name (e.g., Apple).
- **category** (string): The broad category the item belongs to (e.g., mobile).
- **currency** (string): The currency used for pricing (INR).
- **description** (string): A text summary of the product's value proposition.
- **features** (array): Contains a list of string items representing key selling points.
- **images** (array): Contains a list of object items with `url` and `altText`.
- **name** (string): The full display name of the product.
- **preDiscountPrice** (integer): The "Maximum Retail Price" or price before any offers.
- **price** (integer): The current listed price on the page.
- **productId** (string): The unique alphanumeric ID used by Flipkart.
- **reviews** (array): Contains a list of object items with individual user feedback.
- **seller** (object): Contains nested data about the seller name and rating.
- **serialNumbers** (array): Contains a list of object items for specific model tracking.
- **specifications** (array): Detailed technical table data.
- **url** (string): The canonical URL of the product page.
- **videos** (array): Contains a list of video URLs if available.

### Field Details
For `images` and `reviews`, the scraper retrieves arrays of objects. Prices are stored as integers to avoid floating-point errors during financial calculations.

## Anti-Bot Protection

This scraper can integrate with ScrapeOps to help handle Flipkart's anti-bot measures:

### Why ScrapeOps?

Flipkart may employ various anti-scraping measures including:
- Rate limiting and IP blocking
- Browser fingerprinting
- CAPTCHA challenges (may occur depending on site behavior)
- JavaScript rendering requirements
- Request pattern analysis

### ScrapeOps Integration

The scraper can use ScrapeOps proxy service which may provide:

1. **Proxy Rotation**: May help distribute requests across multiple IP addresses
2. **Request Optimization**: May optimize headers and request patterns to reduce detection
3. **Retry Logic**: Built-in retry mechanism with exponential backoff

**Note**: Anti-bot measures vary by site and may change over time. CAPTCHA challenges may occur and cannot be guaranteed to be resolved automatically. Using proxies and browser automation can help reduce blocking, but effectiveness depends on the target site's specific anti-bot measures.

### Getting Started with ScrapeOps

1. Sign up for a free account at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)
2. Get your API key from the dashboard
3. Replace `YOUR-API-KEY` in the scraper code
4. The scraper can use ScrapeOps for requests (if configured)

**Free Tier**: ScrapeOps offers a generous free tier perfect for testing and small-scale scraping.

## How It Works

The scraper utilizes **Playwright** with the `playwright-extra` stealth plugin to launch a headless browser instance. It navigates to the specified Flipkart product URL and waits for the content to load. Once the page is ready, it passes the HTML content to **Cheerio** for fast, synchronous parsing of DOM elements. The logic includes a `DataPipeline` class that ensures no duplicate products are saved and handles the writing of data to a JSONL file. It also features utility functions to clean HTML tags and resolve relative URLs into absolute ones.

## Error Handling & Troubleshooting

- **Timeout Errors**: Flipkart pages can be heavy. The script is configured with a 180-second timeout. If you experience timeouts, check your connection or proxy latency.
- **Selector Failures**: If the site layout changes, extraction may return empty values. Check the `stripHTML` and parsing logic in the script.
- **Rate Limiting**: If you receive 403 or 429 errors, ensure your ScrapeOps API key is active and that you are using the residential proxy configuration.

### Debugging

Enable detailed logging:

```javascript
// Enable debug logging
console.log('Debug mode enabled');
```

This will show:
- Request URLs and responses
- Extraction steps
- Parsing errors
- Retry attempts

### Retry Logic

The scraper includes retry logic with configurable retry attempts and exponential backoff.

## Alternative Implementations

This repository provides multiple implementations for scraping Flipkart Product Data pages:

### Python Implementations

- [BeautifulSoup - Product Data](./python/BeautifulSoup/product_data/README.md)
- [Playwright - Product Data](./python/playwright/product_data/README.md)
- [Selenium - Product Data](./python/selenium/product_data/README.md)

### Node.js Implementations

- [Cheerio - Product Data](./node/cheerio-axios/product_data/README.md)
- [Puppeteer - Product Data](./node/puppeteer/product_data/README.md)

### Choosing the Right Implementation

**Use BeautifulSoup/Cheerio** when:
- You need fast, lightweight scraping
- JavaScript rendering is not required
- You want minimal dependencies
- You're scraping simple HTML pages

**Use Playwright** when:
- You need modern browser automation with excellent API
- You want built-in waiting and auto-waiting features
- You need cross-browser support (Chromium, Firefox, WebKit)
- You want reliable network interception

**Use Puppeteer** when:
- You only need Chromium/Chrome support
- You want a mature, stable API
- You need Chrome DevTools Protocol features
- You prefer a smaller dependency footprint

**Use Selenium** when:
- You need maximum browser compatibility
- You're working with legacy systems
- You need WebDriver standard compliance
- You want the most widely-used framework


## Performance Considerations

### Concurrency

The scraper supports concurrent requests. See the scraper code for configuration options.

**Recommendations:**
- Start with minimal concurrency for testing
- Gradually increase based on your ScrapeOps plan limits
- Monitor for rate limiting or blocking

### Output Format

Data is saved in JSONL format (one JSON object per line):
- Efficient for large datasets
- Easy to process line-by-line
- Can be imported into databases or data processing tools
- Each line is a complete, valid JSON object

### Memory Usage

The scraper processes data incrementally:
- Products are written to file immediately after extraction
- No need to load entire dataset into memory
- Suitable for scraping large pages

## Best Practices

1. **Respect Rate Limits**: Use appropriate delays and concurrency settings
2. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard
3. **Handle Errors Gracefully**: Implement proper error handling and logging
4. **Validate URLs**: Ensure URLs are valid Flipkart pages before scraping
5. **Update Selectors**: Flipkart may change HTML structure; update selectors as needed
6. **Test Regularly**: Test scrapers regularly to catch breaking changes early

## Support & Resources

- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Framework Documentation**: See framework-specific documentation
- **Example Output**: See `example-data/product_data.json` for sample data structure
- **Scraper Code**: See `scraper/flipkart_scraper_product_data_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Flipkart's Terms of Service and robots.txt when using this scraper.