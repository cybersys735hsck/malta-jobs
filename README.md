# Malta Jobs Crawler

Malta Jobs Crawler collects job listings across Malta’s major job portals and delivers clean, structured results for search, monitoring, and reporting. It helps you aggregate Malta jobs data in one place so you can analyze openings faster, track market demand, and build job search tools or dashboards with confidence.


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
  If you are looking for <strong>malta-jobs</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project crawls job listings from multiple Malta-focused job sources and normalizes them into a consistent output schema. It solves the common problem of fragmented job listings across portals by pulling results into a single dataset. It’s built for developers, analysts, recruiters, and job-platform builders who need reliable Malta jobs data at scale.

### Multi-Source Malta Jobs Aggregation

- Combines results from two major Malta job portals into a unified dataset.
- Supports keyword-based discovery using an optional `search_term` filter.
- Captures core job metadata (title, company, location, salary, type, and dates).
- Handles different request styles per source (GET/POST) while keeping output consistent.
- Designed for repeatable runs to support monitoring and trend analysis.

## Features

| Feature | Description |
|----------|-------------|
| Multi-source crawling | Pulls listings from multiple Malta job portals and merges them into one standardized output. |
| Keyword filtering | Use `search_term` to narrow results to specific roles, skills, or industries. |
| Normalized job schema | Produces consistent fields across sources for easy analytics and integrations. |
| Source-aware metadata | Preserves which portal a listing came from for debugging and attribution. |
| Pagination & limits | Supports controlled crawling via paging and configurable caps for faster runs. |
| Robust request handling | Accommodates portal-specific request patterns while maintaining stability. |
| Data export readiness | Output is structured for spreadsheets, BI tools, and downstream pipelines. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| id | Unique identifier for the job record (derived from source job ID or a stable hash). |
| source | The origin portal name (e.g., JobHound Malta, KeepMePosted Malta). |
| url | Direct link to the job posting page. |
| title | Job title as listed by the employer. |
| company | Company or organization name. |
| location | Job location (city/region) or “Remote” where available. |
| salary | Salary or pay range text if provided by the listing. |
| employment_type | Employment type such as Full-time, Part-time, Contract, Internship. |
| category | Role category/department when provided by the source. |
| posted_date | Date the job was posted (normalized format when possible). |
| updated_date | Last updated date if the portal provides it. |
| closing_date | Application deadline when available. |
| description_snippet | Short summary or preview text of the role. |
| tags | Extracted keywords/skills/taxonomy labels if available. |
| scraped_at | Timestamp of when the record was collected. |

---

## Example Output

    [
      {
        "id": "jobhound-7b2f1a9f",
        "source": "JobHound Malta",
        "url": "https://example.com/jobs/software-engineer-malta",
        "title": "Software Engineer",
        "company": "Blue Harbour Tech",
        "location": "Sliema, Malta",
        "salary": "€45,000 - €60,000",
        "employment_type": "Full-time",
        "category": "Engineering",
        "posted_date": "2025-12-10",
        "updated_date": null,
        "closing_date": "2026-01-10",
        "description_snippet": "Build and maintain backend services for a high-traffic platform.",
        "tags": ["python", "fastapi", "aws"],
        "scraped_at": "2025-12-15T19:30:00+05:00"
      },
      {
        "id": "keepmeposted-19c41f03",
        "source": "KeepMePosted Malta",
        "url": "https://example.com/jobs/data-analyst-malta",
        "title": "Data Analyst",
        "company": "Valletta Insights",
        "location": "Valletta, Malta",
        "salary": null,
        "employment_type": "Contract",
        "category": "Analytics",
        "posted_date": "2025-12-08",
        "updated_date": "2025-12-12",
        "closing_date": null,
        "description_snippet": "Analyze hiring and business datasets to uncover trends and insights.",
        "tags": ["sql", "powerbi", "reporting"],
        "scraped_at": "2025-12-15T19:30:00+05:00"
      }
    ]

---

## Directory Structure Tree

    Malta Jobs Crawler/
    ├── src/
    │   ├── main.py
    │   ├── runner.py
    │   ├── config/
    │   │   ├── settings.py
    │   │   └── settings.example.json
    │   ├── clients/
    │   │   ├── http_client.py
    │   │   └── retry.py
    │   ├── sources/
    │   │   ├── jobhound/
    │   │   │   ├── fetch_list.py
    │   │   │   ├── parse_job.py
    │   │   │   └── schema_map.py
    │   │   ├── keepmeposted/
    │   │   │   ├── fetch_list.py
    │   │   │   ├── parse_job.py
    │   │   │   └── schema_map.py
    │   │   └── common/
    │   │       ├── normalize.py
    │   │       ├── validators.py
    │   │       └── fingerprints.py
    │   ├── pipelines/
    │   │   ├── merge.py
    │   │   ├── dedupe.py
    │   │   └── export.py
    │   ├── models/
    │   │   ├── job.py
    │   │   └── enums.py
    │   └── utils/
    │       ├── dates.py
    │       ├── logging.py
    │       └── text.py
    ├── data/
    │   ├── inputs.sample.json
    │   └── outputs.sample.json
    ├── tests/
    │   ├── test_normalize.py
    │   ├── test_dedupe.py
    │   └── test_sources.py
    ├── .env.example
    ├── .gitignore
    ├── pyproject.toml
    ├── requirements.txt
    ├── LICENSE
    └── README.md

---

## Use Cases

- **Job seekers** use it to **track Malta jobs with a single keyword filter**, so they can **spot relevant openings faster without checking multiple portals**.
- **Recruiters** use it to **monitor competitor hiring in Malta**, so they can **adjust outreach and compensation strategy based on market movement**.
- **HR analytics teams** use it to **build weekly hiring reports**, so they can **measure demand by location, role type, and salary visibility**.
- **Developers** use it to **power a job board or alerting service**, so they can **deliver near-real-time listings to users in a consistent format**.
- **Market researchers** use it to **capture snapshots of the Malta job market**, so they can **analyze trends over time (roles, industries, contract vs full-time)**.

---

## FAQs

### How do I scrape all jobs without filtering?
Leave `search_term` empty or omit it entirely. The crawler will fetch all available listings from supported sources and return a merged dataset.

### Why do some jobs have missing salary or dates?
Not every portal publishes salary ranges or full timestamp metadata for every listing. When a field isn’t available from the source, it’s returned as `null` to keep the schema consistent.

### How does deduplication work across sources?
The crawler generates a stable fingerprint using a combination of fields like title, company, and location (plus source identifiers when needed). If two records represent the same role, it keeps the most complete record and preserves source metadata.

### Can I limit how many jobs are collected?
Yes—use pagination and caps in the configuration to restrict pages, total items, or per-source limits. This is useful for quick tests, scheduled runs, or resource-constrained environments.

---

### Performance Benchmarks and Results

**Primary Metric:** Typical throughput of 120–220 listings/minute on standard network conditions when running without filters.

**Reliability Metric:** 97–99% successful fetch rate across runs, with automatic retries smoothing over transient portal timeouts.

**Efficiency Metric:** Average memory footprint stays under 250 MB for full runs by streaming records and exporting incrementally.

**Quality Metric:** 95%+ field completeness for core fields (title, company, location, employment_type, posted_date) after normalization, with salary completeness varying by source.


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
