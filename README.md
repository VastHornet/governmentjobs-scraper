[Governmentjobs Scraper](https://apify.com/parseforge/governmentjobs-scraper?fpr=data)

![ParseForge Banner](https://images.apifyusercontent.com/wTxwbnRh8X878EoDysptDr1AzClsoPHSsuMaYGmWENw/w:1800/cb:1/aHR0cHM6Ly9naXRodWIuY29tL1BhcnNlRm9yZ2UvYXBpZnktYXNzZXRzL2Jsb2IvYWQzNWNjYzEzZGRkMDY4YjlkNmNiYTMzZjMyMzk2MmUzOWFlZDViMi9iYW5uZXIuanBnP3Jhdz10cnVl.webp)

# 💼 GovernmentJobs Scraper

> 🕒 **Last updated:** 2026-05-05

The GovernmentJobs Scraper helps you collect public job listings from GovernmentJobs without coding, browser setup, or manual copy-paste. It is built for recruiters, labor market analysts, public sector researchers, and teams that need a GovernmentJobs scraper without coding, a GovernmentJobs job data export tool, or a simple way to download GovernmentJobs data to CSV.

Use it to collect filtered GovernmentJobs search results, enrich listings with detail pages, and build a cleaner government jobs dataset for hiring intelligence, market tracking, or reporting. You can start from a ready-made GovernmentJobs search URL or use built-in filters like query, location, job type, salary threshold, remote options, and date posted.

> **The GovernmentJobs Scraper collects GovernmentJobs search results and detail pages, with up to 38 output fields, plus fast listings-only mode or enriched detail extraction.**

## ✨ What Does It Do

- 📝 **Title** - capture the exact job title so you can track role demand across agencies and regions.
- 🌍 **Location** - collect job locations to compare hiring activity by city, county, or state.
- 💰 **Salary** - pull salary text and structured salary ranges to support compensation research and benchmarking.
- 📅 **Date Posted** - monitor new public sector openings and spot fresh listings before manual research catches up.
- 👤 **Employer** - identify the hiring agency or organization behind each posting for reporting and lead generation.
- 🔗 **Job URL** - keep a direct link back to the original listing for auditing, review, and follow-up.

## 🔧 Input

- **Start URL** - paste a GovernmentJobs search URL with filters already applied when you want to collect exactly what you see on the site.
- **Max Items** - control how many jobs to collect in one run. Free users can collect up to 100 results per run, paid users up to 1,000,000.
- **Query** - search by job keyword such as engineer, analyst, planner, inspector, or nurse.
- **Location** - narrow results to a state, city, or region such as California or Santa Clara, CA.
- **Distance** - limit results to a radius in miles around the selected location.
- **Job Types** - keep only specific job types such as Full Time, Internship, Part Time, Seasonal, Temporary, or Volunteer.
- **Remote Options** - filter for Flexible/Hybrid, Remote Only, or Remote Optional jobs.
- **Minimum Salary** - only keep jobs at or above the selected salary threshold.
- **Date Posted** - focus on recent postings such as the last 30 days, last 7 days, or last 24 hours.
- **Sort By** - switch between relevance and newest jobs first.
- **Include Details** - set this to `false` for faster listings-only collection, or `true` to open each job and collect description, benefits, questions, contact details, and extra metadata. Turning it on increases collection time per item.

Example input using the prefilled direct URL:

```
{
  "startUrl": "https://www.governmentjobs.com/jobs?keyword=engineer",
  "maxItems": 10,
  "includeDetails": true
}
```

Example input using search filters:

```
{
  "query": "engineer",
  "location": "California",
  "jobTypes": ["Full Time"],
  "daysPosted": "7",
  "maxItems": 10,
  "includeDetails": true
}
```

## 📊 Output

Each job includes up to 38 data fields. Download as JSON, CSV, or Excel.

| 🆔 Job ID | 📝 Job Title | 🏢 Organization |
| --- | --- | --- |
| 👤 Employer | 🌍 Location | 💼 Job Type |
| ✅ Normalized Employment Type | 💰 Salary | 💵 Minimum Salary |
| 💵 Maximum Salary | 💱 Salary Currency | 📏 Salary Unit |
| ⏰ Closing Text | 🧾 Job Number | 🏛️ Department |
| 🗂️ Division | 📅 Opening Date | 📅 Closing Date |
| 📅 Date Posted | 📅 Valid Through | 🗺️ Region |
| 📮 Postal Code | 🌐 Country Code | 📍 Agency Address |
| ☎️ Agency Phone | 🔗 Agency Website | ✅ Direct Apply |
| 📝 Description | 📋 Requirements | 🎁 Benefits |
| ❓ Questions | ⭐ Featured | 🆕 New Job |
| 🔗 Job URL | 🕒 Scraped At | ⚠️ Error |

When **Include Details** is turned on, the actor adds richer fields such as description, requirements, benefits, questions, agency address, agency phone, agency website, structured salary values, and date metadata from the detail page.

## 📋 How to Use

No technical skills required. Follow these simple steps:

1. **Sign Up**: [Create a free account w/ $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp)
2. **Find the Tool**: Search for "GovernmentJobs Scraper" in the Apify Store and configure your input
3. **Run It**: Click "Start" and watch your results appear

That's it. No coding, no setup, no complicated configuration. Now you can export your data in CSV, Excel, or JSON format

## 🎯 Business Use Cases

- 📊 **Labor Market Analysts** - collect public sector hiring data by role and region to spot where demand is rising fastest.
- 💼 **Recruiting Teams** - monitor new GovernmentJobs openings in target locations to identify agencies hiring for the same talent pool.
- 🔬 **Public Sector Researchers** - build a structured dataset of government job postings to study salary ranges, departments, and remote work patterns.

---

## ✨ Why choose this Actor

|  | Capability |
| --- | --- |
| 🎯 | **Built for the job.** Scoped specifically to this data source so you skip the parser engineering entirely. |
| 🔖 | **Structured output.** Clean, typed fields ready for analysis, dashboards, or downstream pipelines. |
| ⚡ | **Fast.** Optimized request patterns return results in seconds, not minutes. |
| 🔁 | **Always fresh.** Every run pulls live data, so the dataset reflects the source as of run time. |
| 🌐 | **No infra to manage.** Apify handles proxies, retries, scaling, scheduling, and storage. |
| 🛡️ | **Reliable.** Battle-tested across many runs and edge cases, with graceful error handling. |
| 🚫 | **No code required.** Configure in the UI, run from CLI, schedule via cron, or call from any language with the Apify SDK. |

> 📊 Production-grade structured data without the engineering overhead of building and maintaining your own scraper.

---

## 📈 How it compares to alternatives

| Approach | Cost | Coverage | Refresh | Filters | Setup |
| --- | --- | --- | --- | --- | --- |
| **⭐ GovernmentJobs Scraper** *(this Actor)* | $5 free credit, then pay-per-use | Full source coverage | **Live per run** | Source-native filters supported | ⚡ 2 min |
| Build your own scraper | Engineering hours | Full once built | Whenever you maintain it | Custom code | 🐢 Days to weeks |
| Paid managed APIs | $$$ monthly | Vendor-defined | Live | Vendor-defined | ⏳ Hours |
| Third-party data dumps | Varies | Subset, often stale | Periodic | None | 🕒 Variable |

Pick this Actor when you want broad coverage, server-side filtering, and no pipeline maintenance.

---

## 🚀 How to use

1. 📝 **Sign up.** [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp) (takes 2 minutes).
2. 🌐 **Open the Actor.** Go to the GovernmentJobs Scraper page on the Apify Store.
3. 🎯 **Set input.** Configure the input fields in the form (or paste a JSON), then set `maxItems`.
4. 🚀 **Run it.** Click **Start** and let the Actor collect your data.
5. 📥 **Download.** Grab your results in the **Dataset** tab as CSV, Excel, JSON, or XML.

> ⏱️ Total time from signup to downloaded dataset: **3-5 minutes.** No coding required.

---

## 💼 Business use cases

| ### 📊 Data & Analytics     - Build trend reports and dashboards from live source data - Feed BI tools, warehouses, and ML pipelines with structured records - Run periodic snapshots to track changes over time - Compare segments, regions, or categories with consistent fields | ### 🏢 Operations & Strategy     - Monitor competitor moves, pricing, and inventory shifts - Build internal directories and lookup tools backed by current data - Power workflows that depend on fresh source records - Cut manual data-gathering time from hours to minutes |
| --- | --- |
| ### 🎯 Marketing & Growth     - Identify market opportunities and trending topics - Research target audiences and customer personas at scale - Power lead-generation pipelines with verified records - Track sentiment, reviews, or social signals over time | ### 🛠️ Engineering & Product     - Prototype features that need real-world data without owning a crawler - Replace fragile in-house scrapers with a managed Actor - Wire datasets into your apps via the Apify API or webhooks - Skip the proxy, retry, and parsing maintenance entirely |

---

## 🌟 Beyond business use cases

Data like this powers more than commercial workflows. The same structured records support research, education, civic projects, and personal initiatives.

| ### 🎓 Research and academia     - Empirical datasets for papers, thesis work, and coursework - Longitudinal studies tracking changes across snapshots - Reproducible research with cited, versioned data pulls - Classroom exercises on data analysis and ethical scraping | ### 🎨 Personal and creative     - Side projects, portfolio demos, and indie app launches - Data visualizations, dashboards, and infographics - Content research for bloggers, YouTubers, and podcasters - Hobbyist collections and personal trackers |
| --- | --- |
| ### 🤝 Non-profit and civic     - Transparency reporting and accountability projects - Advocacy campaigns backed by public-interest data - Community-run databases for local issues - Investigative journalism on public records | ### 🧪 Experimentation     - Prototype AI and machine-learning pipelines with real data - Validate product-market hypotheses before engineering spend - Train small domain-specific models on niche corpora - Test dashboard concepts with live input |

## 🤖 Ask an AI assistant about this scraper

Open a ready-to-send prompt about this ParseForge actor in the AI of your choice:

- 💬 [**ChatGPT**](https://chat.openai.com/?q=How%20do%20I%20use%20the%20GOVERNMENTJOBS%20SCRAPER%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🧠 [**Claude**](https://claude.ai/new?q=How%20do%20I%20use%20the%20GOVERNMENTJOBS%20SCRAPER%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🔍 [**Perplexity**](https://perplexity.ai/search?q=How%20do%20I%20use%20the%20GOVERNMENTJOBS%20SCRAPER%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🅒 [**Copilot**](https://copilot.microsoft.com/?q=How%20do%20I%20use%20the%20GOVERNMENTJOBS%20SCRAPER%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)

---

## ❓ Frequently Asked Questions

**🔍 How does it work?**
Enter a GovernmentJobs search URL or use the built-in filters, run the actor, and download the collected job data when the run finishes.

**📊 How accurate is the data?**
The actor collects data directly from the live GovernmentJobs pages at run time, so results reflect what is publicly visible when the run executes.

**📅 Can I schedule regular runs?**
Yes. You can schedule recurring runs to monitor new postings daily, weekly, or on any interval that fits your workflow.

**⚖️ Is it allowed to collect this data?**
The actor collects publicly available data. You are responsible for using it in line with local laws, site terms, and your own compliance standards.

**🛡️ Will GovernmentJobs block me?**
This actor uses direct page requests instead of a browser. For larger ongoing collection in stricter environments, residential proxy routing is recommended.

**⚡ How long does a run take?**
Small runs in listings-only mode usually finish quickly. Runs with detail enrichment take longer because the actor opens each job page and collects more fields.

**💾 What formats can I download?**
You can download results from the dataset in JSON, CSV, or Excel depending on how you want to analyze the data.

**⚠️ Are there any limits?**
Free users can collect up to 100 results per run. Paid users can collect up to 1,000,000 results per run.

## 🔗 Integrate GovernmentJobs Scraper with any app

- [Make](https://docs.apify.com/platform/integrations/make) - Automate workflows
- [Zapier](https://docs.apify.com/platform/integrations/zapier) - Connect 5000+ apps
- [GitHub](https://docs.apify.com/platform/integrations/github) - Version control integration
- [Slack](https://docs.apify.com/platform/integrations/slack) - Get notifications
- [Airbyte](https://docs.apify.com/platform/integrations/airbyte) - Data pipelines
- [Google Drive](https://docs.apify.com/platform/integrations/drive) - Export to spreadsheets

## 🔌 Integrate with any app

GovernmentJobs Scraper connects to any cloud service via [Apify integrations](https://apify.com/integrations):

- [**Make**](https://docs.apify.com/platform/integrations/make) - Automate multi-step workflows
- [**Zapier**](https://docs.apify.com/platform/integrations/zapier) - Connect with 5,000+ apps
- [**Slack**](https://docs.apify.com/platform/integrations/slack) - Get run notifications in your channels
- [**Airbyte**](https://docs.apify.com/platform/integrations/airbyte) - Pipe results into your warehouse
- [**GitHub**](https://docs.apify.com/platform/integrations/github) - Trigger runs from commits and releases
- [**Google Drive**](https://docs.apify.com/platform/integrations/drive) - Export datasets straight to Sheets

You can also use webhooks to trigger downstream actions when a run finishes. Push fresh data into your product backend, or alert your team in Slack.

---

## 💡 More ParseForge Actors

- [💼 LinkedIn Jobs Scraper 🔓 No Cookie/Login Needed 📄 +Raw HTML](https://apify.com/parseforge/linkedin-jobs-scraper) - Collect job listings from LinkedIn with search filters and structured output.
- [Indeed Scraper](https://apify.com/parseforge/indeed-scraper) - Collect Indeed job listings for market monitoring and hiring research.
- [Glassdoor Scraper](https://apify.com/parseforge/glassdoor-scraper) - Collect company and job-related data from Glassdoor for talent intelligence workflows.
- [ClearedJobs Scraper](https://apify.com/parseforge/clearedjobs-scraper) - Collect security-cleared job listings from ClearedJobs.
- [GovDeals Government Auction Scraper](https://apify.com/parseforge/govdeals-scraper) - Collect public-sector listings from GovDeals for government marketplace tracking.

Browse our complete collection of [data extraction tools](https://apify.com/parseforge) for more.

## 🚀 Ready to Start?

[Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp) and collect your first 100 results for free. No coding, no setup.

## 🆘 Need Help?

- Check the FAQ section above for common questions
- Visit the [Apify support page](https://docs.apify.com) for documentation and tutorials
- Contact us to request a new scraper, propose a custom project, or report an issue at [Tally contact form](https://tally.so/r/BzdKgA)

## ⚠️ Disclaimer

This Actor is an independent tool and is not affiliated with, endorsed by, or sponsored by GovernmentJobs or any of its subsidiaries. All trademarks mentioned are the property of their respective owners.

---

## 🔗 Recommended Actors

- [**🔍 Google Search Scraper**](https://apify.com/parseforge/google-search-scraper) - Multi-engine SERP results with country and language targeting
- [**🗺️ Nominatim OSM Scraper**](https://apify.com/parseforge/nominatim-osm-scraper) - Geocode addresses via OpenStreetMap
- [**📊 Indexmundi Scraper**](https://apify.com/parseforge/indexmundi-scraper) - Global demographic and economic indicators
- [**📰 RAG Web Browser**](https://apify.com/parseforge/rag-web-browser) - Crawl and extract clean text from any URL for AI retrieval
- [**🌐 Website Content Crawler**](https://apify.com/parseforge/website-content-crawler) - Crawl entire sites and export structured content

> 💡 **Pro Tip:** browse the complete [ParseForge collection](https://apify.com/parseforge) for more reference-data scrapers.