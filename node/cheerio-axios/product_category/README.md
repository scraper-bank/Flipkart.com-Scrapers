# Flipkart Product Category Scraper - Cheerio (Node.js)

This high-performance Node.js scraper is designed to extract comprehensive category and product listing data from Flipkart using Axios and Cheerio. It efficiently captures product details, category hierarchies, and metadata while leveraging ScrapeOps for proxy rotation and anti-bot bypass, making it ideal for market research and price monitoring.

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

- **Category Metadata**: Category ID, Name, URL, and descriptive text.
- **Product List**: A detailed array of products containing:
    - Product Name and ID (string)
    - Price and Pre-discount Price (number)
    - Currency (string)
    - Ratings and Review counts (number)
    - Product Image URL (string)
    - Status flags (Availability, Prime, Sponsored)
- **Navigation Data**: Breadcrumbs (array) and Subcategories (array).
- **Page Elements**: Banner images and applied filters.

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
cd node/cheerio-axios/product_category
```

2. Edit the URLs in `scraper/flipkart_scraper_product_category_v1.js`:

```javascript
// In flipkart_scraper_product_category_v1.js
const url = "https://www.flipkart.com/mobile-phones-store";
```

3. Run the scraper:

```bash
node flipkart_scraper_product_category_v1.js
```

The scraper will generate a timestamped JSONL file (e.g., `Flipkart_com_product_category_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_category.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.flipkart.com` (Main domain)
- `https://www.flipkart.com/mobile-phones-store` (Storefront pages)
- `https://www.flipkart.com/[category-name]/pr?sid=[id]` (Standard listing pages)

Example URL: `https://www.flipkart.com/mobile-phones-store`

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
| `appliedFilters` | array | Array of filters currently active on the page |
| `bannerImage` | string | URL of the category header banner |
| `breadcrumbs` | array | Array of objects containing name and URL for site navigation path |
| `categoryId` | string | Unique Flipkart internal ID for the category |
| `categoryName` | string | Human-readable name of the category |
| `categoryUrl` | string | Full canonical URL of the category |
| `description` | string | SEO description or category introduction text |
| `pagination` | null | Pagination details (if available) |
| `products` | array | Array of objects containing detailed product listing data |
| `subcategories` | array | Array of objects representing related or child categories |

### Field Descriptions

- **appliedFilters** (array): Contains a list of items currently filtering the results.
- **bannerImage** (string): The primary marketing image URL for the category.
- **breadcrumbs** (array): List of objects representing the hierarchical path to the current page.
- **categoryId** (string): The internal Flipkart system ID (e.g., "tyy,4io").
- **categoryName** (string): The display title of the category.
- **categoryUrl** (string): The direct link to the category page.
- **description** (string): The text content describing the category, often used for SEO.
- **pagination** (null): Placeholder for page navigation data.
- **products** (array): List of product objects including price, rating, and availability.
- **subcategories** (array): List of nested categories within the current view.

### Field Details
The `products` array contains objects with specific keys: `productId`, `name`, `price`, `rating`, and `url`. Prices are returned as integers, and URLs are automatically converted to absolute paths.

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

This scraper uses a static extraction approach combining **Axios** for HTTP requests and **Cheerio** for HTML parsing. 
1. **Request Generation**: It builds a request to the Flipkart URL, optionally routing it through the ScrapeOps Proxy API to hide the scraper's origin.
2. **HTML Parsing**: Once the HTML is retrieved, Cheerio loads the DOM, allowing the script to use jQuery-like selectors to find product cards, breadcrumbs, and metadata.
3. **Data Normalization**: It cleans price strings into numbers, detects currency symbols, and converts relative URLs into absolute ones using a helper function.
4. **Deduplication**: A `DataPipeline` class tracks seen items to prevent duplicate entries in the final output.
5. **Storage**: Data is streamed line-by-line into a `.jsonl` file to ensure low memory consumption.

## Error Handling & Troubleshooting

### Troubleshooting
- **Empty Results**: Flipkart frequently changes its CSS classes. If no products are found, check if the selectors in the code match the current site structure.
- **403 Forbidden**: This usually indicates an IP block. Ensure your ScrapeOps API key is active and the proxy integration is enabled.
- **Timeout Errors**: Large category pages can take time to load. Increase the `CONFIG.timeout` value if requests fail frequently.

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

This repository provides multiple implementations for scraping Flipkart Product Category pages:

### Python Implementations

- [BeautifulSoup - Product Category](./python/BeautifulSoup/product_category/README.md)
- [Playwright - Product Category](./python/playwright/product_category/README.md)
- [Selenium - Product Category](./python/selenium/product_category/README.md)

### Node.js Implementations

- [Playwright - Product Category](./node/playwright/product_category/README.md)
- [Puppeteer - Product Category](./node/puppeteer/product_category/README.md)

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
- **Example Output**: See `example-data/product_category.json` for sample data structure
- **Scraper Code**: See `scraper/flipkart_scraper_product_category_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Flipkart's Terms of Service and robots.txt when using this scraper.