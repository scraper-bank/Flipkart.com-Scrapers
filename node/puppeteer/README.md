# Flipkart Scrapers - Puppeteer (Node.js)

Discover a powerful collection of automated data extraction tools for Flipkart using Puppeteer and Node.js. These scrapers are designed to navigate Flipkart's dynamic, JavaScript-heavy interface to reliably extract product details, search results, and category listings.

## Overview

This directory contains Node.js scrapers built with **Puppeteer**.

## Available Scrapers

- [Product Category](./product_category/README.md)
- [Product Data](./product_data/README.md)
- [Product Search](./product_search/README.md)

## Why Puppeteer?

Puppeteer is a high-level Node.js library that provides a powerful API to control headless Chrome or Chromium. It is the industry standard for scraping modern web applications like Flipkart for several key reasons:

- **Full JavaScript Execution**: Unlike static scrapers, Puppeteer renders the entire page, including content loaded via React or other AJAX calls, ensuring you capture data that "view source" might miss.
- **Human-Like Interaction**: Puppeteer allows you to simulate real user behavior such as clicking buttons, scrolling to trigger lazy-loading images, and typing into search bars.
- **Performance & Control**: It offers granular control over the browser instance, allowing you to disable CSS or images to speed up scraping while maintaining the ability to execute complex scripts.
- **Headless Mode**: Run scrapers efficiently in the background on servers without a graphical user interface.
- **Consistency**: Developed by the Chrome DevTools team, it provides the most stable and up-to-date environment for interacting with the Chromium engine.

Use this stack when you need to bypass complex front-end obfuscation or when the data you need is only generated after user interaction.

## Prerequisites

- **Node.js**: Node.js 14 or higher
- **npm**: npm
- **ScrapeOps API Key**: For anti-bot protection (free tier available)

## Installation

1. Navigate to the specific scraper directory:
```bash
cd product_category  # or product_data, product_search
```

2. Install dependencies:
```bash
npm install puppeteer cheerio
```

3. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

4. Update the API key in the scraper file:
```node
API_KEY = 'YOUR-API-KEY'
```

## Anti-Bot Protection

All scrapers can integrate with **ScrapeOps** to help handle Flipkart's anti-bot measures:
- Proxy rotation (may help reduce IP blocking)
- Request header optimization (can help reduce detection)
- Rate limiting management

**Note**: Anti-bot measures vary by site and may change over time. CAPTCHA challenges may occur and cannot be guaranteed to be resolved automatically. Using proxies and browser automation can help reduce blocking, but effectiveness depends on the target site's specific anti-bot measures.

**Free Tier Available**: ScrapeOps offers a generous free tier perfect for testing and small-scale scraping.

## Output Format

All scrapers output data in **JSONL format** (one JSON object per line):
- Each line represents one product/result
- Efficient for large datasets
- Easy to process line-by-line
- Can be imported into databases or data processing tools

Example output files:
- `flipkart_com_product_category_page_scraper_data_20260114_120000.jsonl`
- `flipkart_com_product_page_scraper_data_20260114_120000.jsonl`
- `flipkart_com_product_search_page_scraper_data_20260114_120000.jsonl`

## Alternative Implementations

This repository provides multiple implementations for different use cases:

### Node.js Alternatives
- [Cheerio (Node.js)](../cheerio-axios/README.md)
- [Playwright (Node.js)](../playwright/README.md)

### Python Alternatives
- [Playwright (Python)](../../python/playwright/README.md)
- [BeautifulSoup (Python)](../../python/BeautifulSoup/README.md)
- [Selenium (Python)](../../python/selenium/README.md)

## Project Structure

```
puppeteer/
- product_category/
  - example-data/
    - product_category.json
  - README.md
  - scraper/
    - flipkart_scraper_product_category_v1.js
- product_data/
  - example-data/
    - product_data.json
  - README.md
  - scraper/
    - flipkart_scraper_product_data_v1.js
- product_search/
  - example-data/
    - product_search.json
  - README.md
  - scraper/
    - flipkart_scraper_product_search_v1.js

```

## Best Practices

1. **Respect Rate Limits**: Use appropriate delays and concurrency settings
2. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard
3. **Handle Errors Gracefully**: Implement proper error handling and logging
4. **Validate URLs**: Ensure URLs are valid Flipkart pages before scraping
5. **Update Selectors**: Flipkart may change HTML structure; update selectors as needed
6. **Test Regularly**: Test scrapers regularly to catch breaking changes early
7. **Handle Missing Data**: Some products may not have all fields; handle null values appropriately

## Support & Resources

- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Puppeteer Documentation**: https://pptr.dev/
- **Example Outputs**: See `example/` folders in each scraper directory

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Flipkart's Terms of Service and robots.txt when using these scrapers.