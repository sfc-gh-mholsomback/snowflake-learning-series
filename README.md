# Snowflake Hands-On Lab Series: Building a Marketing Data Platform

A weekly series of short, hands-on labs for adtech and martech teams. Each week picks up exactly where the previous week left off, so by the end you will have a complete, AI-ready marketing analytics platform running in your own Snowflake schema.

## The Story

You are on the marketing data team at **Summit Outfitters**, a direct-to-consumer outdoor gear brand that advertises across search, social, display, and connected TV. The team has:

- Customers (CRM), campaigns, and ad spend (structured data)
- Ad impression, click, and web events (JSON)
- Conversions and orders
- Ad copy, customer reviews, and survey responses (text)
- Media insertion orders and agency contracts (PDFs)

You start with the basics of Snowflake. Each week you add one new capability on top of the last: loading campaign data, unifying events, building attribution pipelines, AI-driven audience and creative insights, natural-language campaign analytics, a marketing AI agent, an app, and privacy controls on customer data.

## Who It's For

Marketing analysts, adtech and martech engineers, and data teams that support marketing. No prior Snowflake experience is required. Each lab takes **30–45 minutes**.

## Prerequisites

No ACCOUNTADMIN or other administrator access is needed. Most requirements are already in place in a typical account. Week 0 includes a check script that tests each item below and tells you exactly what to ask your administrator for if anything is missing.

### Skills

- Basic SQL (SELECT, JOIN, GROUP BY)
- No prior Snowflake experience. Week 1 covers the essentials
- Some Python is helpful for Weeks 5, 11, and 13, but not required

### Required for All Labs

| Requirement | Details |
|---|---|
| Snowsight access | A Snowflake user that can sign in to Snowsight in a web browser |
| A role with `CREATE SCHEMA` on a database | Your role creates the `SUMMIT_MKTG_LAB` schema and owns it, which lets it create every object the labs use: tables, stages, dynamic tables, functions, procedures, Streamlit apps, search services, agents, models, and dbt projects |
| `USAGE` on a warehouse | Any existing warehouse you can use. An X-Small is enough. You do not need to create one |

### Required for Specific Weeks

| Weeks | Requirement | Details | Who Controls It |
|---|---|---|---|
| 5, 13 | Anaconda Python packages | The organization must have accepted the Anaconda package terms. This is usually already done | Organization administrator |
| 6–11 | Cortex AI access | Your role needs the `SNOWFLAKE.CORTEX_USER` database role. It is granted to PUBLIC by default, so you have it unless an administrator revoked it | Account administrator |
| 6–11 | Model availability | The AI models used in the labs must be available in your region, or cross-region inference must be enabled, and must not be blocked by an account-level model allowlist | Account administrator |
| 12 | Enterprise Edition or higher | Masking policies, row access policies, and tags require Enterprise Edition | Your Snowflake contract |
| 12 | A standard (not managed access) schema | Lets the role that owns your tables also create and apply the policies. Create the lab schema in Week 0 exactly as shown | You |
| 14 (optional) | `EXECUTE TASK` | Only needed if you schedule the dbt project. You can complete the lab without it by running the project manually | Account administrator |

### Not Required

- ACCOUNTADMIN, SYSADMIN, or SECURITYADMIN
- Creating warehouses, compute pools, or roles
- Storage, API, or external access integrations
- Access to `SNOWFLAKE.ACCOUNT_USAGE`

### Cost

All labs are sized to run on an X-Small warehouse, and the AI labs use small, synthetic datasets. The whole series uses a modest number of credits.

## Schedule

Each lab uses what you built the week before.

| Week | Lab | You Will Build |
|---|---|---|
| 0 | Setup & Access Check | Your lab schema, and confirmation that you have the access you need |
| 1 | Snowflake Fundamentals | A tour of Snowsight, worksheets, and warehouses; your first tables (customers, campaigns, daily ad spend) loaded from CSV and queried for spend by channel |
| 2 | Working with Semi-Structured Data | Raw JSON impression, click, and web events loaded and flattened, then joined to last week's campaigns |
| 3 | Time Travel & Zero-Copy Cloning | A sandbox clone for testing a new campaign taxonomy, and recovery from a bad spend update |
| 4 | Declarative Pipelines with Dynamic Tables | A bronze → silver → gold pipeline that stitches events to customers and produces campaign performance and last-touch attribution, refreshing automatically |
| 5 | Snowpark Python | Python UDFs for UTM parsing and a stored procedure for multi-touch attribution on your gold tables |
| 6 | Cortex AI Functions in SQL | Ad copy, reviews, and survey responses classified by theme, scored for sentiment, and summarized, linked to campaigns and customers |
| 7 | Unstructured Documents | Media insertion orders and agency contracts parsed, with rates, flight dates, and terms extracted and compared to actual spend |
| 8 | Semantic Views & Cortex Analyst | A semantic view of campaign performance, attribution, and audience insights, queried in plain English ("What was ROAS by channel last month?") |
| 9 | Cortex Search (RAG) | A search service over customer feedback and media contracts |
| 10 | Cortex Agents | A marketing assistant that answers performance questions and cites feedback and contract terms |
| 11 | Streamlit in Snowflake | A campaign dashboard and chat app built on your agent |
| 12 | Governance & Privacy | PII classification, masking of emails and device IDs, and row access by region or brand, applied to everything you built |
| 13 | Notebooks & Machine Learning | A conversion propensity model for audience targeting, trained on your governed data and logged to the Model Registry |
| 14 | Capstone: dbt Projects on Snowflake | Your Week 4 attribution pipeline rebuilt as a dbt project and run on a schedule |

## How Each Lab Works

Every lab follows the same format:

1. **Objective**: what you will build and why it matters to a marketing team
2. **Before You Start**: a quick query confirming last week's objects are in place
3. **Steps**: guided, copy-and-run instructions
4. **Check Your Work**: a query that shows ✅ or ❌ for each object you built this week
5. **Stretch Challenge**: an optional extra task
6. **What's Next**: a preview of next week

## Missed a Week?

Complete the labs in order. Each one is short, so catching up just means doing the weeks you missed. The **Before You Start** check at the top of each lab tells you whether you're ready.

## Conventions

- All objects are created in one schema: `<YOUR_DATABASE>.SUMMIT_MKTG_LAB`
- Object names stay the same across weeks, so later labs can reference earlier ones
- All data is synthetic, generated with SQL or loaded from a public location. No real customer data is used and no integrations are required

## Cleaning Up

Labs build on each other, so don't drop anything between weeks. When the series is over, run the teardown script to remove the lab schema and everything in it.

## Folder Layout

```
HOLs/
├── README.md              ← this file
├── week_00_setup/
├── week_01_fundamentals/
├── week_02_semi_structured/
│   ...
├── week_14_dbt_capstone/
└── teardown.sql
```

Each week's folder contains the lab guide and its SQL or notebook files.
