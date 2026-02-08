# Flipkart Product Category Scraper - BeautifulSoup (Python)

This powerful Python scraper is designed to efficiently extract comprehensive product listing data from Flipkart category pages using BeautifulSoup. It features integrated ScrapeOps proxy support to navigate anti-bot protections, allowing you to collect product details, pricing, and category hierarchies at scale with high reliability.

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

- **appliedFilters (array)**: List of active filters applied to the category view.
- **bannerImage**: URL of the primary category header or promotional banner.
- **breadcrumbs (array)**: Navigation path showing the category hierarchy.
- **categoryId**: Unique identifier for the specific Flipkart category.
- **categoryName**: The human-readable name of the category (e.g., "Mobile Phones").
- **categoryUrl**: The canonical URL of the category page.
- **description**: Detailed text description of the category or store.
- **pagination**: Information regarding the current page and total pages available.
- **products (array)**: List of products including IDs, names, prices, ratings, and availability.
- **subcategories (array)**: Links and names of related child categories.

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install -r requirements.txt
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/beautifulsoup/product_category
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

- `https://www.flipkart.com/mobile-phones-store`
- `https://www.flipkart.com/[category-name]/pr?sid=[id]`
- `https://www.flipkart.com/mobiles-accessories/pr?sid=tyy`

Example URL: `https://www.flipkart.com/mobile-phones-store`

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
| `appliedFilters` | array | Array of strings representing active search filters |
| `bannerImage` | string | URL of the category page banner image |
| `breadcrumbs` | array | Array of objects containing 'name' and 'url' |
| `categoryId` | string | The internal Flipkart ID for this category |
| `categoryName` | string | Name of the category being scraped |
| `categoryUrl` | string | The full URL of the category page |
| `description` | string | Textual description of the category |
| `pagination` | null | Data regarding page navigation (if available) |
| `products` | array | Array of objects containing detailed product data |
| `subcategories` | array | Array of objects listing related sub-categories |

### Field Descriptions

- **appliedFilters** (array): Contains a list of items currently filtering the results.
- **bannerImage** (string): The direct link to the promotional visual at the top of the page.
- **breadcrumbs** (array): Contains a list of object items representing the site path.
- **categoryId** (string): The unique slug or ID (e.g., "tyy").
- **categoryName** (string): Human-friendly name like "Mobile Phones".
- **categoryUrl** (string): The absolute link to the store page.
- **description** (string): The SEO or introductory text content for the category.
- **pagination** (null): Typically contains current/next page info; see field details for nested structure.
- **products** (array): List of objects including `name`, `price`, `rating`, and `productId`.
- **subcategories** (array): List of nested category objects for further crawling.

### Field Details
The `products` array contains objects with the following nested fields:
- `productId`: Unique SKU identifier.
- `price`: Numerical value of the item in INR.
- `rating`: Star rating (float).
- `reviewCount`: Number of customer reviews.
- `availability`: Stock status (e.g., "in_stock").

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

The scraper utilizes the **BeautifulSoup** library in Python to parse the static HTML returned by Flipkart's servers. 
1. **Request Initiation**: It sends a request via the ScrapeOps Proxy API to mask the scraper's identity and bypass basic IP-based blocks.
2. **Parsing**: Once the HTML is retrieved, BeautifulSoup traverses the DOM using specific CSS classes and data attributes to locate product containers, breadcrumbs, and category metadata.
3. **Data Structuring**: Extracted data is mapped to a Python `dataclass` called `ScrapedData`, ensuring type safety and consistent structure.
4. **Pipeline Processing**: A `DataPipeline` class handles de-duplication (checking `categoryId` and product counts) and streams the results into a `.jsonl` file.
5. **Concurrency**: It uses `ThreadPoolExecutor` to handle multiple category URLs simultaneously, significantly increasing throughput.

## Error Handling & Troubleshooting

- **Missing Selectors**: Flipkart frequently updates its CSS classes. If fields return empty, inspect the page and update the BeautifulSoup selectors in the code.
- **Rate Limiting**: If you receive 403 or 429 errors, increase the retry count or check your ScrapeOps dashboard for usage limits.
- **Connection Errors**: Ensure your API key is valid and you have an active internet connection.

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

- [Playwright - Product Category](./python/playwright/product_category/README.md)
- [Selenium - Product Category](./python/selenium/product_category/README.md)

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