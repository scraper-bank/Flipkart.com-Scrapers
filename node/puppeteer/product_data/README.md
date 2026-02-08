# Flipkart Product Data Scraper - Puppeteer (Node.js)

This high-performance Node.js scraper is designed to extract comprehensive product information from Flipkart. Utilizing Puppeteer with the Stealth plugin and ScrapeOps proxy integration, it reliably captures product details, pricing, specifications, and images while navigating modern anti-bot protections.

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

- **Product Identity**: Name (string), Brand (string), and Product ID (unique identifier).
- **Pricing & Availability**: Current Price (number), Currency (string), and Stock Availability status.
- **Ratings & Reviews**: Aggregate Rating Value (number), Review Count (number), and detailed review arrays.
- **Media**: Product Images (array of URLs with alt text) and Video links.
- **Technical Specs**: Detailed Specifications (array of key-value pairs) and Serial Numbers.
- **Categorization**: Product Category and full Description.
- **Seller Info**: Seller name and rating details.

## Quick Start

### Prerequisites

- Node.js 14 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
npm install puppeteer cheerio
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```javascript
const API_KEY = "YOUR-API-KEY";
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd node/puppeteer/product_data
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

- `https://www.flipkart.com`
- `https://www.flipkart.com/[product-name]/p/[product-id]`
- Example: `https://www.flipkart.com/apple-iphone-16-black-128-gb/p/itmb07d67f995271?pid=MOBH4DQFG8NKFRDY`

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
| `aggregateRating` | object | Object containing ratingValue and reviewCount |
| `availability` | string | Stock status (e.g., "in_stock") |
| `brand` | string | The manufacturer or brand name |
| `category` | string | Product category classification |
| `currency` | string | ISO currency code (e.g., INR) |
| `description` | string | Full product description text |
| `features` | array | List of highlighted product features |
| `images` | array | Array of objects containing image URLs and alt_text |
| `name` | string | Full product title |
| `preDiscountPrice` | null | Original price before discounts (if available) |
| `price` | integer | Current selling price |
| `productId` | string | Unique Flipkart product identifier |
| `reviews` | array | Array of user review objects |
| `seller` | object | Object containing seller name, rating, and URL |
| `serialNumbers` | array | List of SKU or serial identifiers |
| `specifications` | array | Array of objects with 'key' and 'value' for tech specs |
| `url` | string | The source URL of the product |
| `videos` | array | List of product video links |

### Field Descriptions

- **aggregateRating** (object): Contains nested numerical data regarding user scores.
- **availability** (string): Indicates if the item is "in_stock" or out of stock.
- **brand** (string): Example: Apple.
- **category** (string): Example: mobile.
- **currency** (string): The currency used for the price (INR).
- **description** (string): Detailed marketing and informational text content.
- **features** (array): Contains a list of specific product highlights.
- **images** (array): Contains a list of object items with high-resolution URLs.
- **name** (string): The full display name of the product.
- **preDiscountPrice** (null): Handled as null if no discount is currently active.
- **price** (integer): The numeric price value for calculation.
- **productId** (string): The unique internal ID used by the marketplace.
- **reviews** (array): Contains a list of individual review items.
- **seller** (object): Details about the third-party or direct seller.
- **serialNumbers** (array): List of identifiers like SKUs.
- **specifications** (array): List of technical details (e.g., Color: Black, ROM: 128 GB).
- **url** (string): The canonical link to the product page.
- **videos** (array): Links to embedded product videos.

### Field Details
- **specifications**: This is a key-value array useful for populating database tables or comparison engines.
- **images**: URLs are converted to absolute links to ensure they load correctly outside of Flipkart.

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

The scraper uses **Puppeteer** to launch a headless browser instance, which is essential for Flipkart as the site relies heavily on JavaScript to render product details and pricing. The process follows these steps:
1. **Navigation**: It opens the target product URL using a Stealth plugin to minimize detection.
2. **Proxying**: All traffic is routed through **ScrapeOps Residential Proxies** to avoid IP-based blocking.
3. **Extraction**: Once the page is loaded, the HTML is passed to **Cheerio**. Cheerio is used for its high-speed parsing capabilities to locate specific CSS selectors for the product name, price, and specs.
4. **Data Processing**: The `DataPipeline` class checks for duplicate items using a Set and then appends the structured data to a JSONL file.
5. **Concurrency**: The script is configured for controlled concurrency to ensure stability.

## Error Handling & Troubleshooting

- **Timeout Errors**: Flipkart pages can be heavy. The `CONFIG.timeout` is set to 180,000ms. If you experience timeouts, check your proxy connection.
- **Selector Failures**: If the site layout changes, the `extractData` function might return null. Check if Flipkart has updated its class names.
- **Rate Limiting**: If you receive 403 or 429 errors, ensure your ScrapeOps API key is active and you are using the residential proxy endpoint.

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
- [Playwright - Product Data](./node/playwright/product_data/README.md)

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