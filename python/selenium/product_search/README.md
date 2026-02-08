# Flipkart Product Search Scraper - Selenium (Python)

This powerful Flipkart Product Search scraper is built using Python and the Selenium framework to efficiently extract product listings from search results. It utilizes undetected-chromedriver and ScrapeOps proxy integration to navigate Flipkart's dynamic content while extracting comprehensive product data, metadata, and pagination details for large-scale data collection.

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

- **breadcrumbs (array)**: Navigation path showing category hierarchy.
- **jsonLD (object)**: Structured data containing ItemList elements, product names, and canonical URLs.
- **pagination (object)**: Details about the current page and total results available.
- **products (array)**: List of search results including titles, prices, ratings, and product links.
- **searchMetadata (object)**: Metadata related to the search query and result count.

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install selenium beautifulsoup4
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/selenium/product_search
```

2. Edit the URLs in `scraper/flipkart_scraper_product_search_v1.py`:

```python
# In flipkart_scraper_product_search_v1.py
url = "https://www.flipkart.com/search?q=iphone"
```

3. Run the scraper:

```bash
python flipkart_scraper_product_search_v1.py
```

The scraper will generate a timestamped JSONL file (e.g., `Flipkart_com_product_search_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_search.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.flipkart.com`
- `https://www.flipkart.com/search?q={query}`
- `https://www.flipkart.com/mobiles/pr?sid=tyy,4io` (Category-based search results)

Example valid URL: `https://www.flipkart.com/search?q=iphone&otracker=search&otracker1=search&marketplace=FLIPKART&as-show=on&as=off`

## Configuration

### Scraper Parameters

The scraper supports several configuration options. See the scraper code for available parameters.

### ScrapeOps Configuration

The scraper can use ScrapeOps for anti-bot protection and request optimization:

```python
# ScrapeOps proxy configuration
proxy_url = f"https://proxy.scrapeops.io/v1/?api_key={API_KEY}"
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
| `breadcrumbs` | array | Array of objects containing category names and URLs |
| `jsonLD` | object | Object containing nested Schema.org structured data |
| `pagination` | object | Object containing current page and navigation links |
| `products` | array | Array of objects representing individual product listings |
| `searchMetadata` | object | Object containing result counts and query information |

### Field Descriptions

- **breadcrumbs** (array): Contains a list of object items representing the site hierarchy.
- **jsonLD** (object): Contains nested data extracted from script tags for SEO and structured indexing.
- **pagination** (object): Contains data regarding the total number of pages and current offset.
- **products** (array): Contains a list of object items including product title, price, and unique ID.
- **searchMetadata** (object): Contains meta-information about the search execution.

### Field Details
The `products` array contains nested objects for each item, typically including:
- `name`: The display name of the product.
- `url`: The direct link to the product detail page.
- `position`: The ranking of the product in the search results.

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

This scraper uses **Selenium** with the `undetected_chromedriver` extension to mimic a real user browser. It navigates to the Flipkart search result page and waits for the JavaScript-heavy elements to load. 

1. **Initialization**: It sets up a thread-local WebDriver instance with proxy settings.
2. **Navigation**: The browser visits the search URL, handling dynamic content loading.
3. **Extraction**: It uses a combination of Selenium's `By` selectors and BeautifulSoup to parse the page source. It specifically targets JSON-LD scripts for structured data and CSS selectors for the product grid.
4. **Processing**: Extracted data is validated via Python `dataclasses` to ensure schema consistency.
5. **Storage**: The `DataPipeline` class checks for duplicates and appends the results to a JSONL file incrementally.

## Error Handling & Troubleshooting

- **Timeout Errors**: If the page fails to load within 20 seconds, a `TimeoutException` is caught. Increase the wait time in `WebDriverWait` if your connection is slow.
- **Selector Failures**: Flipkart frequently updates its CSS classes. If extraction fails, check if the selectors in the code match the current site structure.
- **Rate Limiting**: If you receive 403 or 429 errors, ensure your ScrapeOps API key is active and consider reducing the number of concurrent threads.
- **Memory Issues**: The scraper uses thread-local storage to manage drivers; ensure your machine has enough RAM to support the number of `max_workers` defined in the `ThreadPoolExecutor`.

### Debugging

Enable detailed logging:

```python
# Enable debug logging
import logging
logging.basicConfig(level=logging.DEBUG)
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

### Node.js Implementations

- [Cheerio - Product Search](./node/cheerio-axios/product_search/README.md)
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

The scraper supports concurrent requests using `ThreadPoolExecutor`. See the scraper code for configuration options.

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
- **Scraper Code**: See `scraper/flipkart_scraper_product_search_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Flipkart's Terms of Service and robots.txt when using this scraper.