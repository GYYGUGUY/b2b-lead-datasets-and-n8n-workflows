# Spotless Studios — B2B Lead Datasets & n8n Workflows

Open-source n8n automation templates and **30 free 50-row B2B sample CSV datasets** powered by **[Spotless Studios' 79 Live Apify Scrapers](https://apify.com/spotless_studios)**.

🌐 **Interactive Storefront & Live CSV Previews:** https://gyyguguy.github.io/b2b-lead-datasets-and-n8n-workflows/  
🛒 **Full Enriched CSV Packs & Vaults (37 Products):** https://spotlessstudio.gumroad.com

---

## 📦 7 Ready-to-Import n8n Workflows (`n8n-workflows/`)

Import any `.n8n.json` file directly into n8n (**Workflows → Import from File**), set `APIFY_API_TOKEN` in your n8n environment variables, and run on a schedule:

| Workflow | Trigger | Output | Apify Actor |
|---|---|---|---|
| [`01-sled-gov-rfp-daily-slack-alert.n8n.json`](n8n-workflows/01-sled-gov-rfp-daily-slack-alert.n8n.json) | Daily 08:00 | New open US city/county IT & software RFPs → Slack | [SLED Gov Bids](https://apify.com/spotless_studios/sled-procurement-scraper) |
| [`02-shopify-platinum-agency-lead-enricher.n8n.json`](n8n-workflows/02-shopify-platinum-agency-lead-enricher.n8n.json) | Weekly Mon | Verified Platinum/Premier Shopify agencies + emails & LinkedIn → Google Sheets | [Shopify Partners v0.2](https://apify.com/spotless_studios/shopify-partners-scraper) |
| [`03-airbnb-str-occupancy-comp-monitor.n8n.json`](n8n-workflows/03-airbnb-str-occupancy-comp-monitor.n8n.json) | Daily 07:00 | 30d/90d/365d STR occupancy & nightly rate comps → Webhook | [Airbnb Calendar](https://apify.com/spotless_studios/airbnb-calendar-scraper) |
| [`04-skool-paid-community-creator-scout.n8n.json`](n8n-workflows/04-skool-paid-community-creator-scout.n8n.json) | Weekly Tue | Paid 150+ member Skool communities & owner socials → Google Sheets | [Skool Communities](https://apify.com/spotless_studios/skool-communities-scraper) |
| [`05-cisa-kev-ransomware-secops-alert.n8n.json`](n8n-workflows/05-cisa-kev-ransomware-secops-alert.n8n.json) | Every 6h | Newly added CISA KEV ransomware vulnerabilities → Slack | [CISA KEV & NVD CVEs](https://apify.com/spotless_studios/cisa-kev-cves-scraper) |
| [`06-flippa-saas-ma-deal-scout.n8n.json`](n8n-workflows/06-flippa-saas-ma-deal-scout.n8n.json) | Daily 09:00 | Profitable Flippa SaaS M&A listings (verified revenue) → Slack | [Flippa Businesses](https://apify.com/spotless_studios/flippa-businesses-scraper) |
| [`07-webflow-certified-agency-lead-sync.n8n.json`](n8n-workflows/07-webflow-certified-agency-lead-sync.n8n.json) | Weekly Wed | US/UK Webflow Certified agencies accepting projects → Google Sheets | [Webflow Experts](https://apify.com/spotless_studios/webflow-experts-scraper) |

---

## 📊 30 Free 50-Row Sample CSV Datasets (`sample-datasets/`)

All 30 sample CSVs live in [`sample-datasets/`](sample-datasets/) and can be previewed + purchased in full on the [Interactive Hub](https://gyyguguy.github.io/b2b-lead-datasets-and-n8n-workflows/#catalog) or directly on [Gumroad](https://spotlessstudio.gumroad.com).

- **Ultimate 20-Pack B2B Lead Vault (7,143 rows · $399):** https://spotlessstudio.gumroad.com/l/ssyxg
- **Healthcare, Pharma & Biotech Vault (1,781 rows · $199):** https://spotlessstudio.gumroad.com/l/vgkwjq
- **Gov Contracts, UK Tenders & Nonprofits Vault (1,654 rows · $199):** https://spotlessstudio.gumroad.com/l/phaxdl
- **SaaS Founders, DevTools & Ecosystems Vault (1,672 rows · $199):** https://spotlessstudio.gumroad.com/l/fjxpoo
- **FinTech, Banks, Web3, Capital & Podcasts Vault (2,036 rows · $199):** https://spotlessstudio.gumroad.com/l/qeqpdj

---

## 💼 Custom Managed Data Feeds

Need bespoke anti-bot bypass, scheduled BigQuery/Postgres/Snowflake syncs, or daily Slack/Clay enrichment pipelines?

👉 **Email:** [spotless.studios.info@gmail.com](mailto:spotless.studios.info@gmail.com?subject=Custom%20Managed%20Data%20Feed)  
👉 **Apify Store Portfolio (79 Public Actors):** https://apify.com/spotless_studios
