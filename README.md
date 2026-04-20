# My Workflow 15

## Overview

A scheduled LinkedIn job scraping pipeline built for the FlexScale project. It runs daily, scrapes LinkedIn job listings for specific roles (e.g., Bookkeeper), finds company domains using AI, then splits into two parallel paths based on job title: one for bookkeeper roles and one for accountancy roles. Each path enriches organizations in bulk through Apollo, searches for decision-makers, performs bulk email verification via Reoon, and saves verified leads to separate Google Sheets. The workflow uses Apollo's bulk enrichment and bulk match APIs for efficiency.

## How It Works

```
Schedule (daily) -> Set job criteria -> Apify LinkedIn Scraper -> Clean job list -> AI Agent finds domain -> Filter valid domains -> Remove duplicates -> Split by job title (Bookkeeper vs Accountancy) -> Apollo Bulk Org Enrichment -> Filter by employee count -> Apollo People Search -> Apollo Bulk Match -> Reoon Bulk Verification -> Save to respective Google Sheet
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Schedule\nDaily"] --> B["Apify\nLinkedIn Scraper"]
    B --> C["AI Agent\nFind Domain"]
    C --> D["Filter + Dedupe"]
    D --> E{"Job Title\nType?"}
    E -- Bookkeeper --> F["Apollo Bulk\nOrg Enrichment"]
    E -- Accountancy --> G["Apollo Bulk\nOrg Enrichment"]
    F --> H["Apollo People\nSearch + Match"]
    G --> I["Apollo People\nSearch + Match"]
    H --> J["Reoon Verify"]
    I --> K["Reoon Verify"]
    J --> L["Bookkeepers\nSheet"]
    K --> M["Accountancy\nSheet"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#2C5F7C,color:#fff
    style C fill:#3D5A80,color:#fff
    style L fill:#274C36,color:#fff
    style M fill:#274C36,color:#fff
```

## Integrations

- **Apify** - LinkedIn job scraping
- **OpenAI (GPT-5)** - Domain research via AI agent
- **Tavily** - Web search for domain lookup
- **Apollo** - Bulk organization enrichment, people search, and bulk match
- **Reoon** - Bulk email verification
- **Google Sheets** - Separate output sheets per role type

## Setup

1. Import `My_workflow_15.json` into your n8n instance.
2. Configure credentials for OpenAI, Tavily, Apollo, and Google Sheets.
3. Update the Apify token, Reoon API key, and Google Sheet document IDs.
4. Customize the job title and location in the Edit Fields node.
5. Activate the workflow for daily execution.
