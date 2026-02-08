# Flipkart Product Data Scraper - BeautifulSoup (Python)

This professional-grade Python scraper is designed to extract comprehensive product details from Flipkart using BeautifulSoup and the ScrapeOps Proxy API. It efficiently captures product specifications, pricing, ratings, and reviews while utilizing high-performance concurrency and robust data pipelines to ensure reliable data collection from the Flipkart platform.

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

- **Product Identity**: Name (string), Brand (string), and Product ID (string)
- **Pricing**: Current Price (number), Pre-discount Price (number), and Currency (string)
- **Ratings & Reviews**: Aggregate ratings (object with count and value) and detailed user reviews (array)
- **Media**: High-resolution product images (array of objects) and Video links (array)
- **Product Details**: Full description (string), key features (array), and technical specifications (array)
- **Availability**: Stock status (string)
- **Seller Info**: Seller details and ratings (object)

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
cd python/beautifulsoup/product_data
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

- `https://www.flipkart.com`
- `https://www.flipkart.com/[product-slug]/p/[product-id]`
- Example URL: `https://www.flipkart.com/apple-iphone-16-black-128-gb/p/itmb07d67f995271`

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
| `aggregateRating` | object | Object containing nested fields |
| `availability` | string | String value |
| `brand` | string | String value |
| `category` | string | String value |
| `currency` | string | String value |
| `description` | string | String value |
| `features` | array | Array of strings |
| `images` | array | Array of objects |
| `name` | string | String value |
| `preDiscountPrice` | integer | Numeric value |
| `price` | integer | Numeric value |
| `productId` | string | String value |
| `reviews` | array | Array of objects |
| `seller` | object | Object containing nested fields |
| `serialNumbers` | array | Array of objects |
| `specifications` | array | Array of objects |
| `url` | string | String value |
| `videos` | array | Array |

### Field Descriptions

- **aggregateRating** (object): Contains nested data including `bestRating`, `ratingValue`, and `reviewCount`.
- **availability** (string): Current stock status (e.g., "in_stock").
- **brand** (string): The manufacturer or brand name (e.g., "Apple").
- **category** (string): Product category (e.g., "mobile").
- **currency** (string): The currency code (e.g., "INR").
- **description** (string): Full text product description.
- **features** (array): Contains a list of key highlight strings.
- **images** (array): List of objects containing `url` and `altText`.
- **name** (string): The full title of the product.
- **preDiscountPrice** (integer): The original price before any discounts.
- **price** (integer): The current selling price.
- **productId** (string): Flipkart's unique product identifier.
- **reviews** (array): List of review objects including author, content, date, and rating.
- **seller** (object): Details about the merchant selling the item.
- **serialNumbers** (array): List of model-specific serial identifiers.
- **specifications** (array): Technical specs organized by attribute name and value.
- **url** (string): The canonical URL of the product page.
- **videos** (array): List of related video embed links.

### Field Details
- **images**: Array items contain `url` (absolute link) and `altText`.
- **reviews**: Array items include `author`, `content`, `date`, `rating` (integer), and `title`.
- **specifications**: Usually structured as key-value pairs representing the "Specifications" table on Flipkart.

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

The scraper uses **BeautifulSoup** for efficient HTML parsing and **Requests** to handle network communication. It follows a structured workflow:
1. **Request Phase**: It sends GET requests to Flipkart product URLs via the ScrapeOps Proxy API to bypass basic IP blocks.
2. **Parsing Phase**: The HTML content is passed to BeautifulSoup. The scraper searches for specific CSS selectors and patterns to find product details, pricing, and reviews.
3. **Data Structuring**: Extracted data is mapped to a `ScrapedData` dataclass, ensuring a consistent schema.
4. **Data Pipeline**: The `DataPipeline` class checks for duplicate product IDs and saves the unique records into a JSONL file.
5. **Concurrency**: It utilizes `ThreadPoolExecutor` to process multiple product URLs simultaneously, significantly increasing throughput.

## Error Handling & Troubleshooting

- **Duplicate Items**: The scraper tracks `productId` and `url` to prevent saving the same data twice.
- **Missing Selectors**: If Flipkart changes its layout, the scraper uses `Optional` types and defaults to avoid crashes.
- **Connection Issues**: Requests are wrapped in try-except blocks to handle network timeouts or proxy errors.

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

- [Playwright - Product Data](./python/playwright/product_data/README.md)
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