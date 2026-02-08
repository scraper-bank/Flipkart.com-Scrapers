# Flipkart Product Data Scraper - Cheerio (Node.js)

This specialized Flipkart scraper efficiently extracts comprehensive product details including pricing, ratings, specifications, and seller information. Built with Node.js and Cheerio, it offers a high-performance, lightweight solution for gathering structured e-commerce data from Flipkart with integrated support for ScrapeOps proxy rotation to ensure reliable data collection.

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

- **Product Identity**: Name (string), Brand (string), and Product ID (string)
- **Pricing**: Current Price (number), Pre-discount Price (number), and Currency (string)
- **Ratings**: Aggregate Rating Value (number), Review Count (number), and Best/Worst rating scales
- **Availability**: Stock status (string)
- **Media**: Product Images (array of objects with URLs and alt text) and Videos
- **Seller Details**: Seller Name, Rating, and Store URL
- **Product Specs**: Features (array of strings), Specifications (array of objects), and Serial Numbers (array)
- **Metadata**: Category (string), Description (string), and Source URL

## Quick Start

### Prerequisites

- Node.js 14 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
npm install cheerio axios
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```javascript
const API_KEY = "YOUR-API-KEY";
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd node/cheerio-axios/product_data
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

- `https://www.flipkart.com/[product-name]/p/[product-id]`
- `https://www.flipkart.com/sellers?pid=[product-id]`
- `https://www.flipkart.com/apple-iphone-16-black-128-gb/p/itmb07d67f995271?pid=MOBH4DQFG8NKFRDY`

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
| `aggregateRating` | object | Object containing nested fields like ratingValue and reviewCount |
| `availability` | string | Current stock status (e.g., "in_stock") |
| `brand` | string | Brand name of the product |
| `category` | string | Product category |
| `currency` | string | Currency code (e.g., INR) |
| `description` | string | Full product description text |
| `features` | array | Array of key highlight strings |
| `images` | array | Array of objects containing image URLs and alt text |
| `name` | string | Full display name of the product |
| `preDiscountPrice` | integer | Original price before discounts |
| `price` | integer | Final selling price |
| `productId` | string | Unique Flipkart product identifier |
| `reviews` | null | Placeholder for review data |
| `seller` | object | Object containing seller name, rating, and URL |
| `serialNumbers` | array | Array of SKU or identifier objects |
| `specifications` | array | Array of detailed product technical specs |
| `url` | string | The source URL of the product |
| `videos` | null | Placeholder for video content |

### Field Descriptions

- **aggregateRating** (object): Contains nested data including `ratingValue` (e.g., 4.6) and `reviewCount`.
- **availability** (string): Shows if the item is currently "in_stock".
- **brand** (string): The manufacturer or brand name (e.g., Apple).
- **category** (string): The broad category the item belongs to (e.g., mobile).
- **currency** (string): The currency used for the pricing (INR).
- **description** (string): Detailed text describing the product.
- **features** (array): Key selling points listed on the product page.
- **images** (array): List of high-resolution image URLs.
- **name** (string): The full title of the product.
- **preDiscountPrice** (integer): The MRP or price before any Flipkart discounts.
- **price** (integer): The actual price the user pays.
- **productId** (string): The unique alphanumeric ID used by Flipkart.
- **reviews** (null): Currently reserved for future review extraction updates.
- **seller** (object): Details about the merchant, including their platform rating.
- **serialNumbers** (array): Contains SKU values.
- **specifications** (array): Deep technical details (RAM, Processor, etc.).
- **url** (string): The direct link to the product page.
- **videos** (null): Reserved for product video links.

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

This scraper uses **Axios** to fetch the raw HTML content of Flipkart product pages and **Cheerio** to parse the DOM. 
1. **Request**: It sends a GET request to the target URL, optionally routed through the ScrapeOps Proxy API to bypass IP-based blocking.
2. **Parsing**: Once the HTML is received, Cheerio loads the document, allowing the script to use jQuery-like selectors to find specific data points (like `div._30jeq3` for prices).
3. **Data Cleaning**: The `stripHTML` helper function removes unnecessary tags, and URLs are converted from relative to absolute paths.
4. **Pipeline**: Extracted data is passed through a `DataPipeline` class which checks for duplicate Product IDs before appending the result as a new line in a JSONL file.
5. **Concurrency**: The script is configured to handle requests sequentially or concurrently based on the `CONFIG.maxConcurrency` setting.

## Error Handling & Troubleshooting

### Troubleshooting
- **Empty Results**: Flipkart frequently changes its CSS classes. If data returns as null, inspect the page and update the selectors in the `extractData` function.
- **403 Forbidden Errors**: This usually indicates IP blocking. Ensure your ScrapeOps API key is valid and that you are using the proxy URL.
- **Timeout Errors**: For large pages or slow proxy responses, increase the `CONFIG.timeout` value.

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

- [Playwright - Product Data](./node/playwright/product_data/README.md)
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