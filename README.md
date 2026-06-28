[Ikami Scraper](https://apify.com/corent1robert/ikami-scraper?fpr=data)

# Ikami Scraper - Extract Advisor Data

**Extract comprehensive data from Ikami real estate advisors** across France. This Actor scrapes the [Ikami](https://ikami.fr/) website to provide you with a complete database of real estate advisors, including contact details, location data, and professional information.

## What does Ikami Scraper do?

The **Ikami Scraper** extracts comprehensive data from the Ikami network of real estate advisors. The Actor automatically scrapes all advisors from the [Ikami advisors directory](https://ikami.fr/conseillers) using the official API, extracts contact information, location data, and professional details, then exports structured data ready for analysis, CRM integration, or business intelligence.

The Actor processes all pages with **parallel processing** for maximum speed, extracting advisor information from HTML cards combined with JSON markers for complete data accuracy.

## What can this Ikami Scraper do?

### 🚀 Key Features

- **Complete Network Coverage**: Scrapes all Ikami advisors from the official directory
- **Parallel Processing**: Processes multiple pages simultaneously (up to 8 pages concurrently by default) for fast extraction
- **Complete Contact Data**: Extracts emails, phone numbers, locations, and GPS coordinates
- **Professional Information**: Extracts advisor profile URLs, active listings count, and photos
- **High Success Rate**: Accurate extraction using HTML parsing combined with JSON markers
- **Optimized Performance**: Fast extraction with configurable concurrency settings
- **Structured Output**: Clean, normalized data ready for immediate use

### 🎯 Platform Advantages

Your Actor + the Apify platform. They come as a package. This scraper benefits from:

- **Monitoring & Logs**: Real-time execution monitoring with detailed logs
- **API Access**: Access your data programmatically via Apify API
- **Scheduling**: Set up automated runs on a schedule
- **Integrations**: Connect to Make.com, Zapier, Google Sheets, and more
- **Proxy Rotation**: Automatic proxy management for reliable scraping
- **Scalability**: Handle large-scale scraping with cloud infrastructure
- **Data Storage**: Secure dataset storage with multiple export formats (JSON, CSV, Excel, HTML)
- **CSV Export**: Automatic CSV generation for easy data analysis

## What data can Ikami Scraper extract?

The Actor extracts comprehensive data from Ikami advisors. Here's what you can extract:

| Data Category | Fields Extracted | Description |
| --- | --- | --- |
| **Identification** | `id`, `prenom`, `nom` | Unique identifier and full name of the advisor |
| **Contact Information** | `email`, `telephone` | Direct contact details for outreach |
| **Location Data** | `localite`, `lat`, `lng` | City/location and GPS coordinates |
| **Professional Information** | `url_profil`, `nb_annonces_actives`, `photo_url` | Profile URL, active listings count, and photo |

### Detailed Field Description

- **id**: Unique identifier of the advisor
- **prenom**: First name of the advisor
- **nom**: Last name of the advisor
- **email**: Email address of the advisor (e.g., "[g.sereno@ikami.fr](mailto:g.sereno@ikami.fr)")
- **telephone**: Phone number of the advisor
- **localite**: City or location where the advisor operates (e.g., "Saint-François-Longchamp")
- **url_profil**: Full URL of the advisor's profile page on ikami.fr
- **lat**: Latitude GPS coordinate
- **lng**: Longitude GPS coordinate
- **nb_annonces_actives**: Number of active real estate listings managed by the advisor
- **photo_url**: URL of the advisor's professional photo

## How to scrape Ikami advisors?

### Step-by-Step Tutorial

1. **Configure the Actor**: Set the `maxConcurrency` parameter (default: 8) to control how many pages are processed simultaneously
2. **Run the Actor**: Click "Start" to begin scraping all Ikami advisors
3. **Monitor Progress**: Watch real-time logs showing pages processed and advisors extracted
4. **Download Results**: Once complete, download your data in JSON, CSV, Excel, or HTML format from the Dataset tab

The Actor automatically:

- Fetches the first page to determine total number of advisors and pages
- Processes all pages in parallel batches for optimal speed
- Extracts advisor data from HTML cards and JSON markers
- Normalizes and validates all data according to the schema
- Saves results to the Apify dataset and generates a CSV file

### Performance Tips

- **Increase Concurrency**: Set `maxConcurrency` to 10-15 for faster scraping (if the server allows)
- **Monitor Resource Usage**: Check compute unit consumption in the Actor run details
- **Schedule Regular Runs**: Use Apify's scheduling feature to keep your data up-to-date

## How much will it cost to scrape Ikami advisors?

The Ikami Scraper uses **consumption-based pricing** (Compute Units). The cost depends on:

- **Number of pages processed**: The Actor processes all available pages (typically 30-40 pages for ~280 advisors)
- **Concurrency settings**: Higher concurrency may use slightly more resources but completes faster
- **API response time**: Faster responses use fewer compute units

**Estimated costs:**

- **Free plan**: Can scrape approximately 50-100 advisors per run
- **Starter plan**: Can scrape the full directory (280+ advisors) multiple times
- **Professional plan**: Ideal for regular monitoring and large-scale data collection

The Actor is optimized for efficiency, processing multiple pages in parallel to minimize compute unit usage while maximizing speed. Most runs complete in under 1 minute, making it very cost-effective for regular data collection.

## Input Configuration

Ikami Scraper has the following input options. Click on the **Input** tab for more information.

The Actor accepts a simple configuration:

```
{
  "maxConcurrency": 8
}
```

### Input Parameters

- **maxConcurrency** (integer, optional): Maximum number of pages to process simultaneously. Default: `8`. Range: 1-20. Increase for faster scraping, decrease to reduce server load.

## Output Format

You can download the dataset extracted by Ikami Scraper in various formats such as JSON, HTML, CSV, or Excel.

### Output Example

```
{
  "id": "534",
  "prenom": "Ghislain",
  "nom": "Sereno",
  "email": "g.sereno@ikami.fr",
  "telephone": "0673212122",
  "localite": "Saint-François-Longchamp",
  "url_profil": "https://ikami.fr/conseiller/ghislain-sereno",
  "lat": "45.42128640",
  "lng": "6.36280880",
  "nb_annonces_actives": "38",
  "photo_url": "https://ikami.fr/assets/images/conseiller/ghislain-sereno.jpg"
}
```

### CSV Export

The Actor automatically generates a CSV file (`OUTPUT.csv`) in the Key-Value Store with all extracted data, using semicolons (`;`) as delimiters for easy import into Excel or other tools.

## Advanced Options

### Performance Optimization

- **Parallel Processing**: The Actor processes pages in batches for optimal speed. Adjust `maxConcurrency` based on your needs and server capacity
- **Error Handling**: Automatic retry mechanism ensures reliable data extraction
- **Data Validation**: All data is normalized and validated according to the schema before saving

### Data Quality

- **Complete Coverage**: Extracts all advisors from the directory, not just a sample
- **Accurate Extraction**: Combines HTML parsing with JSON markers for maximum accuracy
- **Normalized Format**: All data is consistently formatted (numbers as strings, null values handled)

## Is it legal to scrape Ikami?

Our scrapers are ethical and do not extract any private user data, such as email addresses, gender, or location. They only extract what the user has chosen to share publicly. We therefore believe that our scrapers, when used for ethical purposes by Apify users, are safe.

However, you should be aware that your results could contain personal data. Personal data is protected by the GDPR in the European Union and by other regulations around the world. You should not scrape personal data unless you have a legitimate reason to do so. If you're unsure whether your reason is legitimate, consult your lawyers.

You can also read our [blog post on the legality of web scraping](https://blog.apify.com/is-web-scraping-legal/).

## FAQ

### How many advisors can I scrape?

The Actor scrapes all available advisors from the Ikami directory, typically around 280 advisors across 30-40 pages.

### How fast is the scraping?

With default settings (8 pages in parallel), the Actor typically completes in under 1 minute for the full directory.

### Can I filter advisors by location?

The Actor currently scrapes all advisors. You can filter the results after extraction using the dataset filters or export to CSV/Excel for further analysis.

### What if the scraping fails?

The Actor includes automatic error handling and retry mechanisms. If a page fails, the Actor will log the error and continue with other pages. Check the Actor logs for detailed error information.

### Can I schedule regular runs?

Yes! Use Apify's scheduling feature to automatically run the Actor on a schedule (daily, weekly, etc.) to keep your data up-to-date.

### How do I access the data via API?

Once the Actor completes, you can access the dataset via the Apify API. Check the **API** tab on the Actor detail page for code examples in JavaScript and Python.

### Can I integrate this with other tools?

Yes! Apify supports integrations with Make.com, Zapier, Google Sheets, and many other platforms. Check the **Integrations** section in your Apify account.

### I need a custom solution

If you need additional features or custom modifications to this Actor, feel free to reach out. We're open to creating custom solutions based on the current one.

## Support

For issues, questions, or feedback:

- **Issues Tab**: Report bugs or request features in the Actor's Issues tab
- **Actor Support**: Contact support through the Apify platform
- **Documentation**: Check the Apify Academy for tutorials and guides

We're always open to feedback and suggestions to improve the Actor!

## Related Actors

Looking for other real estate data? Check out our other real estate scrapers:

- **Capifrance Scraper** - Extract advisor data from Capifrance
- **Keymex Scraper** - Extract center and collaborator data from Keymex
- **ERA Immobilier Scraper** - Extract agent data from ERA Immobilier

---

**Ready to extract Ikami advisor data?** Start the Actor and get comprehensive real estate advisor information in minutes!