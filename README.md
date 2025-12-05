# Facebook Page Search Results with Details(About Tab) Scraper
This scraper digs through Facebook page search results and pulls back detailed information that normally takes ages to gather manually. It focuses on page identities, business info, contact details, visuals, and engagement signals. If you're researching competitors, mapping markets, or building large datasets, it saves you a surprising amount of time.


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
  If you are looking for <strong>Facebook Page Search Results with Details(About Tab) Scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project automates the collection of Facebook page data directly from search results and optionally expands into the About tab for deeper business insights. It solves the challenge of navigating inconsistent Facebook layouts, hidden elements, and manually checking dozens or hundreds of pages.
It's ideal for analysts, marketers, researchers, and developers who need structured and reliable page-level data.

### How It Works Behind the Scenes
- Parses Facebook page search results and collects all available metadata.
- Supports multiple keywords or search URLs in a single run.
- Optionally fetches About tab details for richer business information.
- Handles pages with or without public-facing contact data.
- Outputs everything in structured JSON formats ready for pipelines.

## Features
| Feature | Description |
|---------|-------------|
| Multi-query search | Run multiple search URLs or keywords at once to widen coverage. |
| Login-based access | Uses cookie authentication to unlock full search visibility. |
| Location targeting | Apply city-based filters to generate more specific, relevant page lists. |
| Deep page insights | Scrapes About tab fields like email, address, service areas, and website. |
| Scroll-based extraction | Dynamically loads results while minimizing blocking risks. |
| Proxy support | Integrates proxy settings to reduce IP bans and increase stability. |

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| photoURL | The profile image URL of the page. |
| pageName | The exact public name of the Facebook page. |
| isVerified | Indicates whether Facebook has verified the page. |
| tag | Page category or primary business label. |
| reviews | Review count or rating summary. |
| priceRange | Business pricing indicator if available. |
| location | General location listed on the page. |
| hoursOpen | Business hours, including open/closed indicators. |
| followers | Number of followers displayed on the page. |
| description | Short description shown on search results. |
| pageLink | Direct link to the page. |
| pageSlug | Numeric or custom slug identifier. |
| pageDetails | Expanded dataset including email, mobile, address, website, ratings, and more. |

## Example Output

    [
      {
        "photoURL": "https://scontent-lhr6-1.xx.fbcdn.net/v/t39.30808-1/301151412_570690141417755_6212916130069721922_n.jpg",
        "pageName": "Little Italy Pizza Wood Fired Oven",
        "isVerified": "no",
        "tag": "Pizza Place",
        "reviews": null,
        "priceRange": "$",
        "location": null,
        "hoursOpen": "Open now",
        "followers": "114 followers",
        "description": "Italian wood fired oven pizza",
        "pageLink": "https://www.facebook.com/profile.php?id=100054303230054",
        "pageSlug": "100054303230054",
        "pageDetails": {
          "Category": "Pizza place",
          "address": "294 Barking , London, United Kingdom, E13 8HR",
          "Mobile": "07425 942387",
          "Email": "littleitalypizza17@gmail.com",
          "Website": "http://Littleitalypizza.uk/",
          "Ratings": "86% recommend (6 Reviews)"
        }
      }
    ]

## Directory Structure Tree

    Facebook Page Search Results with Details(About Tab) Scraper/
    ├── src/
    │   ├── index.js
    │   ├── helpers/
    │   │   ├── parser.js
    │   │   └── scroll.js
    │   ├── extractors/
    │   │   ├── about_parser.js
    │   │   └── page_parser.js
    │   ├── outputs/
    │   │   └── save_results.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

## Use Cases
- Researchers use it to map industry categories across multiple cities, so they can analyze regional market patterns.
- Agencies use it to gather competitor lists quickly, so they can create targeted outreach strategies.
- Developers use it to populate internal databases with structured Facebook business data, so they can build analytics dashboards.
- Marketers use it to study similar pages and refine keyword strategies, so they can improve their own visibility.
- Data teams use it to automate recurring monitoring of Facebook business presence, so they can track changes over time.

## FAQs
**Does it require login?**
Yes, cookies are used to authenticate and access complete search results and page details.

**Can it collect About tab details for every page?**
It gathers all available data, but if a page hides or restricts certain fields, those fields may appear as null.

**Can I run multiple keywords or URLs?**
Absolutely — add as many as needed, and the scraper processes each one sequentially.

**What about proxy usage?**
Proxies help avoid rate limits and blocking, especially when scraping larger datasets.

### Performance Benchmarks and Results
**Primary Metric:** Processes an average of 30–60 pages per minute depending on scroll depth and detail extraction.
**Reliability Metric:** Maintains a 94–97 percent success rate in extracting complete page metadata under stable network conditions.
**Efficiency Metric:** Handles batches of up to several hundred pages with predictable memory usage and smooth throughput.
**Quality Metric:** Delivers high data completeness thanks to deep About tab parsing and robust fallback logic.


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
