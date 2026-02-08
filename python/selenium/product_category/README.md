# Flipkart Product Category Scraper - Selenium (Python)

This powerful Python scraper is designed to extract comprehensive category and subcategory data from Flipkart using the Selenium framework. It features advanced integration with ScrapeOps residential proxies and Undetected ChromeDriver to bypass anti-bot protections, making it ideal for large-scale market research and catalog mapping.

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

- **appliedFilters (array)**: List of currently active filters on the category page
- **bannerImage (string)**: URL of the primary category header or promotional banner
- **breadcrumbs (array)**: Navigation path showing the category hierarchy
- **categoryId (string/null)**: The unique identifier for the specific category
- **categoryName (string)**: The human-readable name of the category (e.g., "Mobile Phones")
- **categoryUrl (string)**: The full URL of the category page being scraped
- **description (string)**: SEO text and category descriptions found on the page
- **pagination (object/null)**: Details regarding page counts and navigation
- **products (array)**: List of product items displayed within the category
- **subcategories (array)**: Nested list containing subcategory names, URLs, and product counts

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install selenium beautifulsoup4 undetected-chromedriver selenium-wire
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/selenium/product_category
```

2. Edit the URLs in `scraper/flipkart_scraper_product_category_v1.py`:

```python
# In flipkart_scraper_product_category_v1.py
url = "https://www.flipkart.com/mobile-phones-store"
```

3. Run the scraper:

```bash
python flipkart_scraper_product_category_v1.py
```

The scraper will generate a timestamped JSONL file (e.g., `Flipkart_com_product_category_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_category.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.flipkart.com` (Main Storefront)
- `https://www.flipkart.com/[category-name]-store` (Store Hubs)
- `https://www.flipkart.com/[category-path]/pr?sid=[id]` (Direct Category Listings)

**Example URL:** `https://www.flipkart.com/mobile-phones-store`

## Configuration

### Scraper Parameters

The scraper supports several configuration options. See the scraper code for available parameters.

### ScrapeOps Configuration

The scraper can use ScrapeOps for anti-bot protection and request optimization:

```python
# ScrapeOps proxy configuration
PROXY_CONFIG = {
    'proxy': {
        'http': f'http://scrapeops:{API_KEY}@residential-proxy.scrapeops.io:8181',
        'https': f'http://scrapeops:{API_KEY}@residential-proxy.scrapeops.io:8181',
        'no_proxy': 'localhost:127.0.0.1'
    }
}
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
| `appliedFilters` | array | Array of active filters |
| `bannerImage` | string | URL of the category banner image |
| `breadcrumbs` | array | List of parent categories |
| `categoryId` | null | Unique category ID (if available) |
| `categoryName` | string | Name of the current category |
| `categoryUrl` | string | URL of the scraped page |
| `description` | string | Text description of the category |
| `pagination` | null | Pagination details |
| `products` | null | List of products in this category |
| `subcategories` | array | Array of nested subcategory objects |

### Field Descriptions

- **appliedFilters** (array): Contains a list of items showing what filters are active.
- **bannerImage** (string): The direct link to the promotional banner image at the top of the page.
- **breadcrumbs** (array): Contains a list of items representing the navigation trail.
- **categoryId** (null): Often null on top-level store pages; populated on specific listing pages.
- **categoryName** (string): The main title of the page (e.g., "Mobile Phones").
- **categoryUrl** (string): The canonical URL of the category.
- **description** (string): The marketing or SEO text describing the category.
- **pagination** (null): Information about total pages and current page index.
- **products** (null): A list of product summaries found on the category page.
- **subcategories** (array): Contains a list of object items including `name`, `url`, and `productCount`.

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

This scraper uses **Selenium** combined with **undetected-chromedriver** to mimic real user behavior. It initializes a browser instance configured with ScrapeOps residential proxies to mask the scraper's origin. 

1. **Navigation**: It loads the Flipkart category URL and waits for JavaScript elements to render using `WebDriverWait`.
2. **Extraction**: It uses a combination of Selenium's `find_element` methods and `BeautifulSoup` for high-speed HTML parsing once the page is loaded.
3. **Data Processing**: Extracted data is mapped to a `ScrapedData` dataclass, ensuring a consistent schema.
4. **Concurrency**: The script utilizes `ThreadPoolExecutor` to manage multiple browser instances for faster data collection across different category branches.
5. **Persistence**: The `DataPipeline` class handles de-duplication and writes results incrementally into a `.jsonl` file.

## Error Handling & Troubleshooting

- **Timeout Errors**: If the page fails to load, the scraper will catch `TimeoutException` and attempt a retry.
- **Element Changes**: If Flipkart updates their CSS classes, `NoSuchElementException` is handled to prevent the script from crashing.
- **Proxy Issues**: Ensure your ScrapeOps API key is active and has remaining credits if you encounter 403 or 407 errors.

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

This repository provides multiple implementations for scraping Flipkart Product Category pages:

### Python Implementations

- [BeautifulSoup - Product Category](./python/BeautifulSoup/product_category/README.md)
- [Playwright - Product Category](./python/playwright/product_category/README.md)

### Node.js Implementations

- [Cheerio - Product Category](./node/cheerio-axios/product_category/README.md)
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
- **Scraper Code**: See `scraper/flipkart_scraper_product_category_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Flipkart's Terms of Service and robots.txt when using this scraper.