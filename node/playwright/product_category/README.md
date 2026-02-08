# Flipkart Product Category Scraper - Playwright (Node.js)

This industrial-grade Node.js scraper is designed to extract comprehensive product listing data from Flipkart category and store pages. Leveraging the Playwright framework and ScrapeOps proxy integration, it efficiently captures product details, pricing, ratings, and category metadata while navigating anti-bot protections.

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

- **Category Metadata**: Category name, ID, URL, and descriptive text.
- **Product Details**: Product name (string), Product ID (string), and brand information.
- **Pricing Information**: Current price (number), pre-discount price, and currency (INR).
- **Ratings & Reviews**: Average rating (number) and total review count (number).
- **Media**: Product thumbnails (array/string) and category banner images.
- **Navigation Data**: Breadcrumbs (array) and subcategory links.
- **Status Flags**: Availability status (e.g., in_stock), Prime/Plus status, and sponsored labels.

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
cd node/playwright/product_category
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

- `https://www.flipkart.com/mobile-phones-store` (Store Pages)
- `https://www.flipkart.com/[category-name]/list?*` (Standard Category Lists)
- `https://www.flipkart.com` (Homepage/Root Navigation)
- `http://residential-proxy.scrapeops.io:8181` (Proxy-routed requests)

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
| `appliedFilters` | array | Array of currently active filters on the page |
| `bannerImage` | string | URL of the category header banner |
| `breadcrumbs` | array | Navigation path leading to the current category |
| `categoryId` | null | Internal Flipkart category identifier (if available) |
| `categoryName` | string | The name of the category (e.g., "Mobile Phones") |
| `categoryUrl` | string | The canonical URL of the category page |
| `description` | string | SEO description or category introductory text |
| `pagination` | null | Details about current page and total pages |
| `products` | array | Array of objects containing individual product details |
| `subcategories` | array | List of related sub-categories or child links |

### Field Descriptions

- **appliedFilters** (array): Contains a list of items currently filtering the results.
- **bannerImage** (string): High-resolution URL for the category top banner.
- **breadcrumbs** (array): List of parent categories for navigation context.
- **categoryId** (null): Specific category ID used for internal tracking (often null on store pages).
- **categoryName** (string): Human-readable name of the store or category.
- **categoryUrl** (string): The full URL of the page being scraped.
- **description** (string): A text summary of the category's offerings.
- **pagination** (null): Object containing 'current' and 'total' page counts.
- **products** (array): List of products including price, rating, and product ID.
- **subcategories** (array): List of clickable sub-category objects found in the sidebar or menu.

### Field Details
The `products` array contains nested objects with the following keys: `productId`, `name`, `price`, `rating`, `reviewCount`, and `url`. The `availability` field indicates if the item is "in_stock" or "out_of_stock".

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

This scraper uses **Playwright** with the **Stealth Plugin** to launch a headless browser instance that mimics human behavior. It navigates to the specified Flipkart category URL using ScrapeOps residential proxies to mask the scraper's identity. Once the page is loaded, the script passes the HTML content to **Cheerio** for fast, synchronous parsing of the DOM. The `extractData` function identifies product cards and metadata using CSS selectors. Finally, a `DataPipeline` class manages the results, ensuring no duplicate items are saved before appending them to a JSONL file.

## Error Handling & Troubleshooting

- **Missing Selectors**: If Flipkart updates their UI, some fields might return `null`. Check the `extractData` function to update CSS selectors.
- **Timeouts**: If the page fails to load within 180 seconds, ensure your network connection is stable or check if the API key is valid.
- **Rate Limiting**: If you receive 403 or 429 errors, reduce the `maxConcurrency` in the `CONFIG` object.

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

- [Cheerio - Product Category](./node/cheerio-axios/product_category/README.md)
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