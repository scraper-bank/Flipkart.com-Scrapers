# Flipkart Product Data Scraper - Playwright (Python)

Automate the extraction of comprehensive product information from Flipkart using Python and Playwright. This high-performance scraper captures pricing, specifications, ratings, and stock status while leveraging ScrapeOps for robust proxy rotation and anti-bot bypass.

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

- **Product name (string)**: Full title of the product
- **Price (number)**: Current selling price in INR
- **Brand (string)**: Manufacturer or brand name
- **Aggregate Rating (object)**: Includes rating value (4.6) and total review count
- **Availability (string)**: Stock status (e.g., "in_stock")
- **Images (array)**: List of high-resolution product image URLs and alt text
- **Specifications (array)**: Technical details such as Color, RAM, Storage, etc.
- **Description (string)**: Detailed product marketing text
- **Product ID (string)**: Unique Flipkart identifier (PID)
- **Category (string)**: Product classification (e.g., "mobile")
- **Currency (string)**: Price currency (INR)
- **Seller details (object)**: Information about the merchant
- **Serial Numbers (array)**: SKU and related identification numbers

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
cd python/playwright/product_data
```

2. Edit the URLs in `scraper/flipkart_scraper_product_data_v1.py`:

```python
# In flipkart_scraper_product_data_v1.py
url = "https://www.flipkart.com/apple-iphone-16-black-128-gb/p/itmb07d67f995271"
```

3. Run the scraper:

```bash
python flipkart_scraper_product_data_v1.py
```

The scraper will generate a timestamped JSONL file (e.g., `Flipkart_com_product_data_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_data.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.flipkart.com/[product-name]/p/[product-id]`
- `https://www.flipkart.com/apple-iphone-16-black-128-gb/p/itmb07d67f995271?pid=MOBH4DQFG8NKFRDY`
- `http://residential-proxy.scrapeops.io:8181` (Proxy gateway support)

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
| `aggregateRating` | object | Object containing ratingValue and reviewCount |
| `availability` | string | Current stock availability status |
| `brand` | string | Product brand name |
| `category` | string | Product category |
| `currency` | string | Currency code (INR) |
| `description` | string | Full product description |
| `features` | array | List of key product features |
| `images` | array | Array of objects with image URLs and alt text |
| `name` | string | Full product title |
| `preDiscountPrice` | null | Original price before discounts (if available) |
| `price` | integer | Current selling price |
| `productId` | string | Unique Flipkart product identifier |
| `reviews` | array | List of product reviews |
| `seller` | object | Details about the product seller |
| `serialNumbers` | array | SKU and identification values |
| `specifications` | array | Array of key-value pairs for technical specs |
| `url` | string | The source URL of the product |
| `videos` | array | List of product video links |

### Field Descriptions

- **aggregateRating** (object): Contains nested data including `ratingValue` (e.g., 4.6) and `reviewCount`.
- **availability** (string): Standardized status, usually "in_stock".
- **brand** (string): The manufacturer name (e.g., Apple).
- **category** (string): Broad category like "mobile" or "electronics".
- **currency** (string): The currency used for pricing, typically INR.
- **description** (string): Text content describing the product features and benefits.
- **features** (array): Contains a list of highlighted selling points.
- **images** (array): Contains a list of objects with `url` and `alt_text`.
- **name** (string): The full display name of the product.
- **preDiscountPrice** (null): The MRP before discounts; may be null if no discount is applied.
- **price** (integer): The final price the consumer pays.
- **productId** (string): The alphanumeric ID used by Flipkart (e.g., MOBH4DQFG8NKFRDY).
- **reviews** (array): A list of user-submitted reviews.
- **seller** (object): Contains merchant name, rating, and store URL.
- **serialNumbers** (array): Contains a list of identification objects like SKUs.
- **specifications** (array): Contains a list of object items with `key` and `value` (e.g., Color: Black).
- **url** (string): The canonical URL of the scraped product.
- **videos** (array): Contains links to product demonstration videos.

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

This scraper uses **Playwright** to launch a headless browser and navigate to Flipkart product pages. 
- **Navigation**: It utilizes `async_playwright` to load pages asynchronously, ensuring high performance.
- **Stealth**: It employs `playwright_stealth` to mask the automation fingerprint, making the browser appear like a real user.
- **Extraction**: Data is parsed using a combination of Playwright's built-in selectors and BeautifulSoup for cleaning HTML fragments.
- **Processing**: Extracted data is mapped to a `ScrapedData` dataclass, ensuring type safety and consistent structure.
- **Storage**: The `DataPipeline` class handles duplicate detection based on `productId` and saves results line-by-line into a JSONL file.

## Error Handling & Troubleshooting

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

### Common Issues
- **Selectors Breaking**: Flipkart frequently updates its CSS classes. If fields return null, inspect the page and update the selectors in the code.
- **Timeouts**: If the page fails to load, increase the `timeout` parameter in the Playwright `goto` function.
- **Blocked Requests**: If you receive 403 or 429 errors, ensure your ScrapeOps API key is active and the proxy configuration is correct.

### Retry Logic

The scraper includes retry logic with configurable retry attempts and exponential backoff.

## Alternative Implementations

This repository provides multiple implementations for scraping Flipkart Product Data pages:

### Python Implementations

- [BeautifulSoup - Product Data](./python/BeautifulSoup/product_data/README.md)
- [Selenium - Product Data](./python/selenium/product_data/README.md)

### Node.js Implementations

- [Cheerio - Product Data](./node/cheerio-axios/product_data/README.md)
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
- **Scraper Code**: See `scraper/flipkart_scraper_product_data_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Flipkart's Terms of Service and robots.txt when using this scraper.