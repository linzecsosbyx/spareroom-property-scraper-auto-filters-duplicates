# SpareRoom Property Scraper Auto Filters Duplicates
> A high-performance tool for collecting rental listings from SpareRoom with automatic duplicate filtering and structured outputs. It helps teams and individuals analyze housing options faster by delivering clean, consistent property data at scale.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>spareroom-property-scraper-auto-filters-duplicates</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed rental listings from SpareRoom search result pages and compiles them into structured datasets.
It removes duplicate listings automatically, supports filtered searches, and produces data ready for analysis.
It’s built for property researchers, rental platforms, and data teams who need reliable UK room and property data.

### Rental Market Data Collection
- Collects room and property listings from search result URLs
- Automatically filters out duplicate listings
- Preserves pricing, location, and listing metadata
- Designed for repeated runs without data conflicts

## Features
| Feature | Description |
|----------|-------------|
| Duplicate filtering | Automatically excludes repeated listings across pages |
| Pagination handling | Traverses all available result pages reliably |
| Structured output | Returns clean, analysis-ready property records |
| Proxy support | Maintains stability during large scraping runs |
| Flexible search URLs | Works with any filtered SpareRoom results page |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| url | Direct link to the property listing |
| title | Listing headline or room title |
| price | Monthly rental price |
| location | Area or zone of the property |
| description | Full textual description of the room or property |
| features | Listed amenities or room features |
| postedDate | Original listing publication date |
| contactInfo | Available advertiser contact details |

---
## Example Output

    [
          {
            "url": "https://www.spareroom.co.uk/flatshare/flatshare_detail.pl?flatshare_id=1234567",
            "title": "Double Room in Zone 2",
            "price": "£800 pcm",
            "location": "London, Zone 2",
            "description": "Spacious double room in a modern flat close to transport.",
            "features": ["Furnished", "Bills included"],
            "postedDate": "2024-03-20",
            "contactInfo": {
                  "name": "John Doe",
                  "phone": "1234567890"
            }
          }
        ]

---
## Directory Structure Tree

    SpareRoom Property Scraper | Auto filters Duplicates/
    ├── src/
    │   ├── main.py
    │   ├── parsers/
    │   │   ├── listing_parser.py
    │   │   └── text_cleaner.py
    │   ├── utils/
    │   │   ├── deduplicator.py
    │   │   └── pagination.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.txt
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Property analysts** use it to monitor rental prices, so they can track market trends accurately.
- **Real estate platforms** use it to source room listings, so they can expand inventory quickly.
- **Data teams** use it to build housing datasets, so they can power analytics dashboards.
- **Investors** use it to evaluate rental demand, so they can identify profitable areas.

---
## FAQs
**Can I use multiple search URLs in one run?**
Yes. The scraper supports multiple filtered search URLs, allowing you to collect listings from different locations or criteria simultaneously.

**How are duplicates detected?**
Listings are identified using stable listing attributes and URLs to ensure repeated entries are excluded automatically.

**Is this suitable for frequent data collection?**
Yes. It’s designed for repeated execution while maintaining consistent, non-duplicated results.

**What format is the output provided in?**
Data is returned in structured JSON, making it easy to import into databases, spreadsheets, or analytics tools.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes several hundred listings per minute on average search result pages.

**Reliability Metric:** Maintains a high success rate across paginated result sets with consistent completion.

**Efficiency Metric:** Optimized parsing and deduplication keep memory usage stable during large runs.

**Quality Metric:** Extracted records consistently include complete pricing, location, and descriptive fields.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
