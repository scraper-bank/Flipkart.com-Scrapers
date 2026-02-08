# Flipkart Product Category Scraper - Playwright (Python)

This powerful Python scraper leverages the Playwright framework to efficiently extract comprehensive product listings and category metadata from Flipkart. Designed for scalability and reliability, it features built-in support for ScrapeOps residential proxies to bypass anti-bot protections while capturing detailed product information, pricing, and category hierarchies.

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

- **Category Metadata**: Category name, ID, description, and URL.
- **Visual Assets**: Banner images and product thumbnails.
- **Product Details**: Product name, brand, unique Product ID (PID), and URL.
- **Pricing Information**: Current price, pre-discount price, and currency (INR).
- **Social Proof**: Star ratings and total review counts.
- **Navigation Data**: Breadcrumbs and subcategory links.
- **Status Flags**: Availability (in stock), Prime/Plus status, and Sponsored flags.
- **Filters**: Currently applied category filters.

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install playwright beautifulsoup4
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/playwright/product_category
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

- `https://www.flipkart.com/[category-name]/store`
- `https://www.flipkart.com/[category-slug]/pr?sid=[id]`
- General Flipkart category landing pages and search result-style category listings.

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
| `appliedFilters` | array | List of strings representing active filters |
| `bannerImage` | string | URL of the category's header image |
| `breadcrumbs` | array | Navigation path elements |
| `categoryId` | null | Unique identifier for the category (if available) |
| `categoryName` | string | The display name of the category |
| `categoryUrl` | string | The canonical URL of the category page |
| `description` | string | Textual description of the category |
| `pagination` | null | Pagination details for multi-page results |
| `products` | array | List of product objects containing pricing and details |
| `subcategories` | array | List of nested category links |

### Field Descriptions

- **appliedFilters** (array): Contains a list of items currently filtering the view.
- **bannerImage** (string): The primary promotional or header image URL for the category.
- **breadcrumbs** (array): Array of strings showing the site hierarchy leading to this page.
- **categoryId** (null): Internal Flipkart category ID.
- **categoryName** (string): e.g., "Mobile Phones".
- **categoryUrl** (string): The full URL of the scraped category.
- **description** (string): The SEO or introductory text found on the category page.
- **pagination** (null): Object containing current page and total pages (where applicable).
- **products** (array): Contains detailed objects for every product found on the page.
- **subcategories** (array): Links and names for related or child categories.

### Field Details

**Product Object Structure:**
Each item in the `products` array includes:
- `productId`: Flipkart's unique SKU identifier.
- `price`: Numeric value of the current selling price.
- `rating`: Float value (e.g., 4.6).
- `url`: Absolute link to the product detail page.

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

- **Navigation**: The scraper uses **Playwright** to launch a headless browser and navigate to the target Flipkart category URL. It uses `stealth_async` to minimize detection.
- **Extraction**: Once the page is loaded, it utilizes CSS selectors and Playwright's locator API to find product cards and category metadata.
- **Processing**: It converts relative URLs to absolute URLs using a helper function and cleans price strings into numeric formats using a currency detection utility.
- **Data Storage**: Data is structured into a Python `dataclass` and passed through a `DataPipeline` that checks for duplicates before appending the result to a JSONL file.
- **Concurrency**: It utilizes Python's `asyncio` for non-blocking operations, allowing for efficient network handling.

## Error Handling & Troubleshooting

- **Selector Breaks**: If Flipkart updates their UI, selectors may fail. The scraper uses logging to report when specific elements aren't found.
- **Timeouts**: Playwright may timeout on slow connections. Increase the `timeout` parameter in `page.goto()` if this occurs.
- **Rate Limiting**: If you receive 403 or 429 errors, ensure your ScrapeOps API key is active and that you are using the residential proxy configuration.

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