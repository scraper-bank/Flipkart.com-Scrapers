# Flipkart Scrapers - Node.js

[![Node.js](https://img.shields.io/badge/Node.js-14+-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](../LICENSE)
[![ScrapeOps](https://img.shields.io/badge/ScrapeOps-Integrated-orange.svg)](https://scrapeops.io)

Efficient Node.js scrapers for Flipkart using Cheerio, Playwright, and Puppeteer to extract product details, search results, and category data.

This repository provides a suite of high-performance Node.js web scrapers specifically designed for Flipkart. Utilizing industry-standard frameworks like Cheerio for speed and Playwright/Puppeteer for dynamic content, these tools enable seamless extraction of comprehensive e-commerce data while handling complex page structures.

## 📊 What Data You Can Scrape

These Node.js scrapers extract data from Flipkart.com:

*   **Product Data**: Extract detailed information from individual product pages, including titles, prices, ratings, descriptions, and specifications.
*   **Product Search**: Scrape search results for specific keywords, capturing product lists, pricing, and rankings.
*   **Product Category**: Navigate through category listings to collect bulk product data across entire departments.

## 📁 Scraper Structure

Each scraper type in the Flipkart repository follows this structure:

```
{framework}/
├── product_data/
│   ├── scraper/
│   │   └── flipkart_scraper_product_data_v1.js
│   ├── example/
│   │   └── product_data.json
│   └── README.md
├── product_search/
│   ├── scraper/
│   │   └── flipkart_scraper_product_search_v1.js
│   ├── example/
│   │   └── product_search.json
│   └── README.md
├── product_category/
│   ├── scraper/
│   │   └── flipkart_scraper_product_category_v1.js
│   ├── example/
│   │   └── product_category.json
│   └── README.md
├── reviews/          # Coming soon
└── sellers/          # Coming soon
```

Each scraper directory contains:
- `scraper/` - Implementation files
- `example/` - Sample JSON output files
- `README.md` - Detailed documentation for that scraper

## 🚀 Features

- **Multiple Framework Support**: Cheerio, Playwright, Puppeteer
- **Production-Ready**: Battle-tested scrapers with error handling and retry logic
- **Anti-Bot Protection**: Optional ScrapeOps support that may help with proxy rotation and request optimization
- **Comprehensive Data Extraction**: Product data, search results, and category listings
- **JSONL Output Format**: Efficient, line-by-line JSON output for easy processing
- **Well-Documented**: Detailed READMEs for each scraper with examples and troubleshooting
- **Active Maintenance**: Regular updates to handle Flipkart's changing HTML structure

## 📋 Requirements

- **Node.js**: Node.js 14 or higher
- **npm**: npm
- **ScrapeOps API Key**: Free tier available at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)
- **Virtual Environment** (recommended): For dependency isolation

## 🎯 Quick Start

1. **Choose a framework** based on your needs (see comparison below)
2. **Navigate to the framework directory** and follow its README for setup
3. **Get your ScrapeOps API key** from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

For framework-specific setup and usage, see:
- [Cheerio](./cheerio-axios/README.md)
- [Playwright](./playwright/README.md)
- [Puppeteer](./puppeteer/README.md)

## 📚 Supported Frameworks

| Framework | Type | Best For | Performance | Complexity | JavaScript Support |
|-----------|------|----------|-------------|------------|-------------------|
| Cheerio | HTTP Library | Static HTML, Speed | Very Fast | Easy | No |
| Playwright | Browser | Modern SPAs, Complex UI | Medium | Medium | Yes |
| Puppeteer | Browser | Chrome automation, PDF/Screenshots | Medium | Medium | Yes |

### Framework Documentation

- **Cheerio**: [README](./cheerio-axios/README.md) | [Official Docs](https://cheerio.js.org/)
- **Playwright**: [README](./playwright/README.md) | [Official Docs](https://playwright.dev/)
- **Puppeteer**: [README](./puppeteer/README.md) | [Official Docs](https://pptr.dev/)

## 🛡️ Anti-Bot Protection

All scrapers can integrate with **ScrapeOps** to help handle Flipkart's anti-bot measures:

- **Proxy Rotation**: May help distribute requests across multiple IP addresses
- **Request Header Optimization**: May optimize headers to reduce detection
- **Rate Limiting Management**: Built-in rate limiting and retry logic

**Note**: Anti-bot measures vary by site and may change over time. CAPTCHA challenges may occur and cannot be guaranteed to be resolved automatically. Using proxies and browser automation can help reduce blocking, but effectiveness depends on the target site's specific anti-bot measures.

**Free Tier Available**: ScrapeOps offers a generous free tier perfect for testing and small-scale scraping.

Get your API key at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

## 📦 Output Format

All scrapers output data in **JSONL format** (one JSON object per line):

- **Efficient**: Each line is a complete JSON object
- **Streamable**: Process line-by-line without loading entire file
- **Database-Friendly**: Easy to import into databases
- **Large Dataset Support**: Handles millions of records efficiently

Example output file: `flipkart_com_product_page_scraper_data_20260114_120000.jsonl`

## 🤔 Choosing the Right Framework

Selecting the right tool for Flipkart depends on your specific requirements:

*   **Use Cheerio (HTTP Library)** if you need maximum speed and are scraping standard product listings or search results that are present in the initial HTML source. It uses significantly fewer resources than a browser.
*   **Use Playwright or Puppeteer (Browser Automation)** if the data you need is rendered via JavaScript after the page loads, or if you need to interact with the page (clicking pagination, selecting variants).
*   **Performance Considerations**: Cheerio is roughly 5-10x faster than browser-based solutions but cannot execute JS.
*   **Complexity**: Cheerio is straightforward for developers familiar with jQuery selectors. Playwright/Puppeteer require more setup regarding browser binaries and lifecycle management.

## ⚠️ Common Issues & Solutions

*   **Installation Problems**: Ensure you run `npm install` in the specific framework directory. For Playwright, you may also need to run `npx playwright install` to download browser binaries.
*   **Dependency Conflicts**: Use a clean `node_modules` folder and ensure your Node version meets the minimum requirement (v14+).
*   **Anti-bot Blocking**: Flipkart uses sophisticated bot detection. If you receive 403 Forbidden or CAPTCHAs, integrate the ScrapeOps Proxy SDK and rotate User-Agents.
*   **Selector Changes**: E-commerce sites frequently update their CSS classes. If data returns `null`, inspect the page and update the selectors in the `scraper/` files.
*   **Memory Issues**: When using Puppeteer or Playwright for large-scale scrapes, ensure you close browser instances and pages properly to avoid memory leaks.

## 🔗 Alternative Implementations

This repository also provides Python implementations:

- [Python Scrapers](../python/README.md)

## 📖 Best Practices

1. **Use Virtual Environments**: Isolate dependencies per project
2. **Respect Rate Limits**: Use appropriate delays and concurrency settings
3. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard
4. **Handle Errors Gracefully**: Implement proper error handling and logging
5. **Validate URLs**: Ensure URLs are valid Flipkart pages before scraping
6. **Update Selectors Regularly**: Flipkart may change HTML structure
7. **Test Regularly**: Test scrapers regularly to catch breaking changes early
8. **Handle Missing Data**: Some products may not have all fields; handle null values appropriately
9. **Browser Management**: For browser automation, ensure proper cleanup and resource management
10. **Use JSONL Format**: Efficient for large datasets and streaming processing

## 📚 Resources & Documentation

### Framework Documentation
- **Cheerio**: [https://cheerio.js.org/](https://cheerio.js.org/)
- **Playwright**: [https://playwright.dev/](https://playwright.dev/)
- **Puppeteer**: [https://pptr.dev/](https://pptr.dev/)

### External Resources
- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Node.js Documentation**: https://nodejs.org/docs/

### Project Resources
- **Root README**: [../README.md](../README.md) - Overview of all implementations
- **Framework READMEs**: See individual framework directories for specific guides
- **Scraper READMEs**: See individual scraper directories for detailed documentation

## ⚖️ License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Flipkart's Terms of Service and robots.txt when using these scrapers.

See [LICENSE](../LICENSE) for full license details.

## ⚠️ Disclaimer

This software is provided for educational and commercial purposes. Users are responsible for ensuring their use complies with:

- Flipkart's Terms of Service
- Flipkart's robots.txt
- Applicable laws and regulations
- Rate limiting and respectful scraping practices

The authors and contributors are not responsible for any misuse of this software.