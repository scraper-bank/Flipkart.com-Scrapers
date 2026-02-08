# Flipkart Product Search Scraper - Cheerio (Node.js)

This high-performance Node.js scraper allows you to extract comprehensive product search results from Flipkart using Cheerio and Axios. It is designed to efficiently gather product listings, pricing, ratings, and metadata while utilizing ScrapeOps for reliable request management and anti-bot bypass.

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

- **breadcrumbs**: Hierarchy of categories (name and URL)
- **pagination**: Current page, total pages, and next/previous page links
- **products**: List of products including:
    - Product Name (string)
    - Product ID (string)
    - Price and Pre-discount Price (number)
    - Currency (string)
    - Aggregate Rating (rating value, review count)
    - Images (array of URLs and alt text)
    - Key Features (array of strings)
    - Promotions and Badges (discounts and seller labels)
    - Availability status (string)
- **searchMetadata**: Contextual information about the search query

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
cd node/cheerio-axios/product_search
```

2. Edit the URLs in `scraper/flipkart_scraper_product_search_v1.js`:

```javascript
// In flipkart_scraper_product_search_v1.js
const url = "https://www.flipkart.com/search?q=iphone";
```

3. Run the scraper:

```bash
node flipkart_scraper_product_search_v1.js
```

The scraper will generate a timestamped JSONL file (e.g., `Flipkart_com_product_search_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_search.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.flipkart.com`
- `https://www.flipkart.com/search?q=` (Standard search queries)
- `https://www.flipkart.com/search?q=iphone&otracker=search&otracker1=search&marketplace=FLIPKART&as-show=on&as=off`
- `https://proxy.scrapeops.io/v1/?` (Proxy-wrapped URLs)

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
| `breadcrumbs` | array | Array of objects containing category navigation links |
| `pagination` | object | Object containing current page, total pages, and navigation URLs |
| `products` | array | Array of objects containing detailed product information |
| `searchMetadata` | object | Object containing metadata about the search result set |

### Field Descriptions

- **breadcrumbs** (array): Contains a list of object items representing the site hierarchy leading to the search results.
- **pagination** (object): Contains nested data including `currentPage`, `totalPages`, and `nextPageUrl`.
- **products** (array): Contains a list of object items, where each item represents an individual product card from the search results.
- **searchMetadata** (object): Contains nested data regarding the search context and filters applied.

### Field Details

- **products[].aggregateRating**: Includes `ratingValue` (float), `reviewCount` (int), and `bestRating`/`worstRating` scales.
- **products[].promotions**: An array of objects detailing `discountPercentage` and offer descriptions.
- **products[].images**: An array of objects containing the image `url` and `altText` for the product.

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

The scraper uses **Axios** to fetch the HTML content of the Flipkart search results page and **Cheerio** to parse the static HTML. 

1. **Navigation**: It constructs a request to the Flipkart search URL, routing it through the ScrapeOps Proxy API to mask the scraper's identity.
2. **Extraction**: The `extractData` function uses CSS selectors to identify product containers, price tags, ratings, and pagination links. It handles relative URL conversion to ensure all links are absolute.
3. **Data Processing**: A `DataPipeline` class manages the lifecycle of the scraped data, checking for duplicates using a `Set` and appending results line-by-line into a `.jsonl` file.
4. **Concurrency**: The script is configured with a `maxConcurrency` setting to control the load on the target server and the local environment.

## Error Handling & Troubleshooting

- **403 Forbidden**: Usually indicates IP blocking. Ensure your ScrapeOps API key is valid and you are using the proxy URL.
- **Empty Results**: Flipkart frequently changes its CSS classes (e.g., `_1AtVb2`). If extraction fails, check if the selectors in `extractData` need updating.
- **Network Timeouts**: Increase the `CONFIG.timeout` value if the connection is slow.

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

This repository provides multiple implementations for scraping Flipkart Product Search pages:

### Python Implementations

- [BeautifulSoup - Product Search](./python/BeautifulSoup/product_search/README.md)
- [Playwright - Product Search](./python/playwright/product_search/README.md)
- [Selenium - Product Search](./python/selenium/product_search/README.md)

### Node.js Implementations

- [Playwright - Product Search](./node/playwright/product_search/README.md)
- [Puppeteer - Product Search](./node/puppeteer/product_search/README.md)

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
- **Example Output**: See `example-data/product_search.json` for sample data structure
- **Scraper Code**: See `scraper/flipkart_scraper_product_search_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Flipkart's Terms of Service and robots.txt when using this scraper.