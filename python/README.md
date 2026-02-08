# Flipkart Scrapers - Python

[![Python](https://img.shields.io/badge/Python-3.7+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](../LICENSE)
[![ScrapeOps](https://img.shields.io/badge/ScrapeOps-Integrated-orange.svg)](https://scrapeops.io)

Comprehensive Python-based web scrapers for extracting product data, search results, and category listings from Flipkart using BeautifulSoup, Playwright, and Selenium.

This repository provides a robust suite of Python scrapers designed to extract high-quality data from Flipkart. Utilizing powerful frameworks like BeautifulSoup for speed, and Playwright or Selenium for JavaScript-heavy interactions, these tools enable developers to automate data collection for market research, price monitoring, and catalog analysis.

## 📊 What Data You Can Scrape

These Python scrapers extract data from Flipkart.com:

- **Product Data**: Extract detailed information from individual product pages, including titles, prices, ratings, descriptions, and specifications.
- **Product Search**: Scrape search engine results pages (SERPs) to gather product listings, pricing, and thumbnail links for specific keywords.
- **Product Category**: Automate the extraction of product lists from specific category pages and sub-sections to map out entire departments.

## 📁 Scraper Structure

Each scraper type in the Flipkart repository follows this structure:

```
{framework}/
├── product_data/
│   ├── scraper/
│   │   └── flipkart_scraper_product_v1.py
│   ├── example/
│   │   └── product.json
│   └── README.md
├── product_search/
│   ├── scraper/
│   │   └── flipkart_scraper_product_search_v1.py
│   ├── example/
│   │   └── product_search.json
│   └── README.md
├── product_category/
│   ├── scraper/
│   │   └── flipkart_scraper_product_category_v1.py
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

- **Multiple Framework Support**: BeautifulSoup, Playwright, Selenium
- **Production-Ready**: Battle-tested scrapers with error handling and retry logic
- **Anti-Bot Protection**: Optional ScrapeOps support that may help with proxy rotation and request optimization
- **Comprehensive Data Extraction**: Product data, search results, and category listings
- **JSONL Output Format**: Efficient, line-by-line JSON output for easy processing
- **Well-Documented**: Detailed READMEs for each scraper with examples and troubleshooting
- **Active Maintenance**: Regular updates to handle Flipkart's changing HTML structure

## 📋 Requirements

- **Python**: Python 3.7 or higher
- **pip**: pip
- **ScrapeOps API Key**: Free tier available at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)
- **Virtual Environment** (recommended): For dependency isolation

## 🎯 Quick Start

1. **Choose a framework** based on your needs (see comparison below)
2. **Navigate to the framework directory** and follow its README for setup
3. **Get your ScrapeOps API key** from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

For framework-specific setup and usage, see:
- [BeautifulSoup](./BeautifulSoup/README.md)
- [Playwright](./playwright/README.md)
- [Selenium](./selenium/README.md)

## 📚 Supported Frameworks

| Framework | Type | Best For | Performance | Complexity | JavaScript Support |
|-----------|------|----------|-------------|------------|-------------------|
| BeautifulSoup | HTTP | Static pages, High speed | Very Fast | Easy | No |
| Playwright | Browser | Modern SPAs, Complex interactions | Medium | Medium | Yes |
| Selenium | Browser | Legacy support, UI testing | Slow | Medium | Yes |

### Framework Documentation

- **BeautifulSoup**: [README](./BeautifulSoup/README.md) | [Official Docs](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- **Playwright**: [README](./playwright/README.md) | [Official Docs](https://playwright.dev/)
- **Selenium**: [README](./selenium/README.md) | [Official Docs](https://www.selenium.dev/documentation/)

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

Choosing the right Python framework depends on your specific Flipkart scraping requirements:

- **Performance vs. Capability**: Use **BeautifulSoup** if you need to scrape thousands of pages quickly and the data is present in the initial HTML. It has the lowest overhead.
- **Handling Dynamic Content**: If Flipkart's content (like prices or reviews) only loads after scrolling or clicking, **Playwright** is the recommended choice due to its modern API and speed compared to Selenium.
- **Complexity**: BeautifulSoup is the easiest to set up as it doesn't require browser binaries. Playwright and Selenium require additional driver installations but offer more control over browser behavior.
- **Resource Usage**: Browser-based scrapers (Playwright/Selenium) consume significantly more RAM and CPU than HTTP-based scrapers (BeautifulSoup).

## ⚠️ Common Issues & Solutions

- **Installation Problems**: Ensure you are using a virtual environment (`venv`). For Playwright, remember to run `playwright install` after installing the pip package.
- **Dependency Conflicts**: If you encounter version mismatches, try updating `pip` and `setuptools` before installing requirements.
- **Anti-bot Blocking**: Flipkart may block requests that look like bots. Use the ScrapeOps integration to rotate User-Agents and use residential proxies.
- **Selector Changes**: E-commerce sites frequently change CSS classes. If a scraper returns empty data, check if the selectors in the `.py` file match the current website structure.
- **Timeout Issues**: Browser automation can be slow. Increase the timeout settings in Playwright/Selenium if pages are loading slowly.

## 🔗 Alternative Implementations

This repository also provides Node.js implementations:

- [Node.js Scrapers](../node/README.md)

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
- **BeautifulSoup**: [Official Docs](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- **Playwright**: [Official Docs](https://playwright.dev/python/docs/intro)
- **Selenium**: [Official Docs](https://www.selenium.dev/documentation/)

### External Resources
- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Python Documentation**: https://docs.python.org/3/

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