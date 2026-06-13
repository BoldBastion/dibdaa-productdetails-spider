[Dibdaa Productdetails Spider](https://apify.com/getdataforme/dibdaa-productdetails-spider?fpr=data)

## Description

The Dibdaa Productdetails Spider scrapes comprehensive product data from Dibdaa.ae, including prices, stock, ratings, and specs. Ideal for market research and competitive analysis, it offers reliable, fast extraction with structured JSON output for easy integration.

---

# Dibdaa Productdetails Spider

The Dibdaa Productdetails Spider is a powerful Apify Actor designed to scrape detailed product information from Dibdaa.ae, an e-commerce platform. It efficiently extracts comprehensive data on products within specified categories, enabling users to gather insights on pricing, availability, specifications, and more. This tool is ideal for businesses and researchers seeking automated, reliable data extraction to support market analysis and decision-making.

## Features

- **Comprehensive Data Extraction**: Captures key product details including titles, prices, discounts, stock levels, ratings, and specifications.
- **Flexible URL Input**: Supports multiple category URLs for batch processing, allowing targeted scraping of specific product categories.
- **High Reliability**: Built with robust error handling to ensure consistent data retrieval even from dynamic web pages.
- **Fast and Scalable**: Optimized for performance, handling large volumes of data quickly without compromising accuracy.
- **Structured Output**: Delivers clean, JSON-formatted results ready for integration into databases, analytics tools, or reports.
- **User-Friendly**: Simple configuration through Apify's interface, with no coding required for basic use.
- **Customizable**: Supports advanced users with options for tailored scraping needs.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| CategoryUrl | array | Yes | An array of category URLs from Dibdaa.ae to scrape product details from. Must be valid HTTPS URLs. | ["[https://dibdaa.ae/productslist/detail/1038/Hair%20Accessories](https://dibdaa.ae/productslist/detail/1038/Hair%20Accessories)"] |

## Example Usage

To run the Dibdaa Productdetails Spider, provide the input in JSON format as shown below:

```
{
  "CategoryUrl": [
    "https://dibdaa.ae/productslist/detail/1038/Hair%20Accessories"
  ]
}
```

Example output in JSON format:

```
[
  {
    "title": "Hair Accessories",
    "category": "Accessories",
    "product_id": "1038",
    "sku": "24384",
    "condition": "New",
    "full_description": " Explore our elegant hair accessories that blend beauty with functionality. From sophisticated barrettes and glamorous headbands to practical scrunchies and stylish pins, our selection provides the perfect finishing touch to any hairstyle. Shop now to find pieces that enhance your look effortlessly.\"",
    "list_price": "500 AED",
    "discount": "You save: 50 AED (10% OFF)",
    "current_price": "450 AED ",
    "time_left": null,
    "max_quantity": "4",
    "quantity_selected": "1",
    "stock_text": "Hurry,Only4left!",
    "rating_count": "0",
    "rating_percentage": "0%",
    "sold_count": "0",
    "specifications": {
      "UPC/EAN/ISBN": "Not Apply",
      "Type": "Accessories",
      "Age": "8-12 years",
      "Accessories": "Hair Tools &amp; Accessories",
      "Brand": "white",
      "Color": "Off-white",
      "Size": "XL",
      "Warranty": "No",
      "0 days returns": "-"
    },
    "last_updated": "24/Feb/2026",
    "actor_id": "Y6krdaLyHnvrMm7no",
    "run_id": "4Cb8LjtEPh5ryPCIp"
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather data on product trends, pricing strategies, and consumer preferences in specific categories.
- **Competitive Intelligence**: Monitor competitors' product offerings, discounts, and stock levels on Dibdaa.ae.
- **Price Monitoring**: Track price changes and discounts to inform dynamic pricing or promotional strategies.
- **Content Aggregation**: Collect product descriptions and specifications for content creation or e-commerce platforms.
- **Academic Research**: Analyze product data for studies on consumer behavior, market dynamics, or e-commerce trends.
- **Business Automation**: Automate data feeds for inventory management, reporting, or integration with CRM systems.

## Installation and Usage

1. Search for "Dibdaa Productdetails Spider" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The Actor outputs an array of JSON objects, each representing a product. Key fields include:

- `title`: Product name.
- `category`: Product category.
- `product_id` and `sku`: Unique identifiers.
- `condition`: Product condition (e.g., "New").
- `full_description`: Detailed product description.
- `list_price`, `discount`, `current_price`: Pricing information.
- `max_quantity`, `stock_text`: Availability details.
- `rating_count`, `rating_percentage`, `sold_count`: Review and sales metrics.
- `specifications`: Object with product specs like brand, size, warranty.
- `last_updated`: Timestamp of data extraction.
- `actor_id` and `run_id`: Apify-specific identifiers for tracking.

Data is structured for easy parsing and analysis.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!