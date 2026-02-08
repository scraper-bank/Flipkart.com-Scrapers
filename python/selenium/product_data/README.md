# Flipkart Product Data Scraper - Selenium (Python)

This powerful Python scraper leverages Selenium and ScrapeOps to efficiently extract comprehensive product information from Flipkart. It is designed to handle dynamic content and anti-bot measures, providing high-quality data for market research, price monitoring, and competitor analysis.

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

- **aggregateRating**: Rating summary including average value and review counts
- **availability**: Current stock status (string)
- **brand**: Manufacturer or brand name (string)
- **category**: Product category classification (string)
- **currency**: Pricing currency, typically INR (string)
- **description**: Full product description text (string)
- **features**: Key highlights and bullet points (array of strings)
- **images**: High-resolution product image URLs and alt text (array of objects)
- **name**: Full product title (string)
- **preDiscountPrice**: Original MRP before discounts (number)
- **price**: Current selling price (number)
- **productId**: Unique Flipkart product identifier (string)
- **reviews**: Individual customer reviews with ratings, titles, and dates (array of objects)
- **seller**: Information about the merchant (object)
- **serialNumbers**: Model numbers and identifiers (array)
- **specifications**: Detailed technical specifications (array of objects)
- **url**: The source URL of the product (string)
- **videos**: Product video links if available (array)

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
cd python/selenium/product_data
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

The scraper supports standard Flipkart product page patterns:

- `https://www.flipkart.com/[product-name]/p/[product-id]`
- `https://www.flipkart.com/apple-iphone-16-black-128-gb/p/itmb07d67f995271?pid=MOBH4DQFG8NKFRDY`
- General Flipkart product listings that include the `/p/` identifier in the URL.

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
| `aggregateRating` | object | Object containing nested fields like ratingValue and reviewCount |
| `availability` | string | Availability status (e.g., "in_stock") |
| `brand` | string | Product brand name |
| `category` | string | Product category |
| `currency` | string | Currency code (e.g., INR) |
| `description` | string | Full text description |
| `features` | array | Array of key feature strings |
| `images` | array | Array of objects with `url` and `alt_text` |
| `name` | string | Full product name |
| `preDiscountPrice` | integer | Original price before discounts |
| `price` | integer | Final selling price |
| `productId` | string | Flipkart unique ID |
| `reviews` | array | Array of customer review objects |
| `seller` | object | Details about the seller |
| `serialNumbers` | array | List of serial/model numbers |
| `specifications` | array | List of technical spec objects |
| `url` | string | Final product URL |
| `videos` | array | List of product video objects |

### Field Descriptions

- **aggregateRating** (object): Contains nested data such as `bestRating`, `ratingValue`, and `reviewCount`.
- **availability** (string): Standardized status, usually "in_stock".
- **brand** (string): The brand name (e.g., Apple).
- **category** (string): The primary category (e.g., mobile).
- **currency** (string): The currency code (e.g., INR).
- **description** (string): Detailed product description text.
- **features** (array): List of bullet points from the "Highlights" section.
- **images** (array): List of objects containing image URLs and descriptive alt text.
- **name** (string): The full title of the product.
- **preDiscountPrice** (integer): The MRP listed on the site.
- **price** (integer): The actual price the user pays.
- **productId** (string): The internal Flipkart ID (e.g., MOBH4DQFG8NKFRDY).
- **reviews** (array): List of objects including `author`, `content`, `rating`, and `date`.
- **seller** (object): Information regarding the seller's name and rating.
- **serialNumbers** (array): Model-specific identifiers.
- **specifications** (array): Key-value pairs of technical details.
- **url** (string): The direct link to the product page.
- **videos** (array): List of embedded video resources.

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

This scraper uses **Selenium** (specifically `undetected_chromedriver`) to simulate a real user browser session. This is necessary because Flipkart relies heavily on JavaScript to render product details, pricing, and reviews.

1. **Initialization**: The scraper initializes a WebDriver instance with ScrapeOps residential proxies integrated via `selenium-wire`.
2. **Navigation**: It navigates to the provided Flipkart product URL.
3. **Extraction**:
   - It uses `WebDriverWait` to ensure elements like the product title and price are loaded.
   - It extracts structured data from the DOM using CSS selectors and XPaths.
   - Complex fields like "Specifications" are parsed into structured lists/dictionaries.
4. **Data Processing**: Extracted data is cleaned (e.g., converting price strings to integers) and stored in a `ScrapedData` dataclass.
5. **Storage**: The results are appended to a JSONL file, ensuring data persists even if the script is interrupted.

## Error Handling & Troubleshooting

- **Timeout Errors**: If a page takes too long to load, the scraper will catch `TimeoutException` and retry.
- **Selector Changes**: If Flipkart updates its UI, the scraper may fail to find elements. Check the logs to see which selector is failing.
- **Proxy Issues**: Ensure your ScrapeOps API key is valid and has remaining credits.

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

This repository provides multiple implementations for scraping Flipkart Product Data pages:

### Python Implementations

- [BeautifulSoup - Product Data](./python/BeautifulSoup/product_data/README.md)
- [Playwright - Product Data](./python/playwright/product_data/README.md)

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

The scraper supports concurrent requests using `ThreadPoolExecutor`.

**Recommendations:**
- Start with minimal concurrency (e.g., 2-3 threads) for testing.
- Gradually increase based on your ScrapeOps plan limits.
- Monitor for rate limiting or blocking.

### Output Format

Data is saved in JSONL format (one JSON object per line):
- Efficient for large datasets.
- Easy to process line-by-line.
- Can be imported into databases or data processing tools.

### Memory Usage

The scraper processes data incrementally:
- Products are written to file immediately after extraction.
- No need to load entire dataset into memory.

## Best Practices

1. **Respect Rate Limits**: Use appropriate delays and concurrency settings.
2. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard.
3. **Handle Errors Gracefully**: Implement proper error handling and logging.
4. **Validate URLs**: Ensure URLs are valid Flipkart pages before scraping.
5. **Update Selectors**: Flipkart may change HTML structure; update selectors as needed.

## Support & Resources

- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Framework Documentation**: See framework-specific documentation.
- **Example Output**: See `example-data/product_data.json` for sample data structure.
- **Scraper Code**: See `scraper/flipkart_scraper_product_data_v1.py` for implementation details.

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Flipkart's Terms of Service and robots.txt when using this scraper.