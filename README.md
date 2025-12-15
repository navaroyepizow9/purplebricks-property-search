# Purplebricks Property Search Scraper
> A focused property search scraper that collects structured real estate listings from Purplebricks based on flexible search criteria. It helps developers, analysts, and property professionals quickly access clean property data without manual browsing. Designed for reliability, clarity, and easy integration into data workflows.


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
  If you are looking for <strong>purplebricks-property-search</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project provides a programmable way to search and collect property listings from Purplebricks using customizable filters.
It solves the problem of manually tracking property availability, pricing, and trends across locations.
The scraper is built for developers, data teams, and property researchers who need structured, ready-to-use property data.

### Property Search at Scale
- Supports targeted searches by location, price range, and property type
- Outputs consistent, structured JSON data for easy processing
- Handles both sale and rental listings in a single workflow
- Designed for automation, monitoring, and analysis use cases

## Features
| Feature | Description |
|----------|-------------|
| Location-based search | Find properties using towns, cities, or postcodes. |
| Buy and rent support | Search listings available for sale or to let. |
| Advanced price filters | Define minimum and maximum price thresholds. |
| Bedroom filtering | Narrow results by minimum and maximum bedrooms. |
| Radius-based discovery | Expand searches within a configurable distance. |
| Sorting options | Order results by price or most recent listings. |
| Sold property inclusion | Optionally include sold or let properties. |
| Structured JSON output | Clean, machine-readable data for integrations. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| address | Full property address. |
| postcode | Postal code of the property. |
| title | Listing title describing the property. |
| to_let | Indicates if the property is for rent. |
| description | Detailed property description text. |
| image | Main listing image URL. |
| url | Direct link to the property listing. |
| location | City or area of the property. |
| price | Listed sale or rental price. |
| price_qualifier | Additional pricing notes if available. |
| rent_frequency | Rental period such as monthly or weekly. |
| bedrooms | Number of bedrooms. |
| receptions | Number of reception rooms. |
| bathrooms | Number of bathrooms. |
| sold | Indicates whether the property is sold or let. |
| under_offer | Shows if the property is under offer. |

---
## Example Output

    [
      {
        "address": "Canning Town, London, London, E16 1GA",
        "postcode": "E16 1GA",
        "title": "2 bedroom apartment",
        "to_let": true,
        "description": "Immaculate 2 bedroom 2 bathroom apartment with allocated parking and balcony...",
        "image": "https://pbprodimages.azureedge.net/images/medium/1706e9c8-3574-4f60-a04a-4f638a21167e.jpg",
        "url": "https://purplebricks.co.uk/property-to-rent/2-bedroom-apartment-london-386267",
        "location": "London",
        "price_qualifier": "",
        "price": 1500,
        "rent_frequency": "Monthly",
        "bedrooms": 2,
        "receptions": 1,
        "bathrooms": 1,
        "sold": true,
        "under_offer": false
      }
    ]

---
## Directory Structure Tree

    Purplebricks Property Search )/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── property_parser.py
    │   │   └── filters.py
    │   ├── outputs/
    │   │   └── json_exporter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Property investors** use it to monitor listing prices, so they can identify investment opportunities faster.
- **Market analysts** use it to track availability trends, so they can study regional property movements.
- **Agencies** use it to populate internal tools, so they can centralize listings data automatically.
- **Developers** use it to feed dashboards and alerts, so they can build real-time property monitoring systems.

---
## FAQs
**Can I limit how many properties are returned?**
Yes, you can set a maximum results parameter to control how many listings are included in each run.

**Does it support both rentals and sales?**
Yes, the scraper handles both property sales and rental listings through a simple configuration option.

**Are sold or let properties included?**
They are excluded by default, but you can enable them if historical or comparative data is needed.

**What is the maximum search radius?**
The radius can be configured up to 30 miles to balance coverage and performance.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes up to 50 listings per run with consistent response times under typical conditions.

**Reliability Metric:** Maintains a high success rate across repeated runs with stable data formatting.

**Efficiency Metric:** Optimized filtering reduces unnecessary requests and keeps resource usage low.

**Quality Metric:** Extracted datasets consistently include complete core fields such as price, address, and property details.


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
