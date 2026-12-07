<div align="center">

# Data House

**Ask your company's data anything, in Arabic or English.**
An on-premise AI data assistant that turns plain questions into verified numbers, charts, Excel files, dashboards and scheduled reports, without any data leaving the company.

Built by **Omar Youssef** · [Data Path](https://www.linkedin.com/company/146878530/) · omaryoussef.data@gmail.com

<img src="media/preview.gif" width="760" alt="Data House answering a question in the chat">

▶ **[Watch the 70-second demo](media/datahouse-demo-short.mp4)** · **[Full 3-minute walkthrough with voice-over](media/datahouse-demo-full.mp4)**

</div>

> This repository is a **showcase**. The product source code is private.
> The demo runs on **Aster Developments**, a fictional real-estate developer in New Cairo and El Shorouk with 8 years of synthetic data. All names and numbers are made up.

---

## The problem

Managers wait days for simple numbers. Every question becomes a ticket to the data team, an Excel file goes around by email, and two reports of the same number rarely agree. Cloud AI tools are not an option either: the data is confidential.

## What Data House does

| | |
|---|---|
| **Ask in plain words** | "المبيعات السنة دي لكل مشروع" or "Overdue installments by days late". The answer comes back as the number, a chart, a short analyst summary and an Excel file. Follow-up questions ("and last year?") keep the context. |
| **One definition per number** | Sales, collections, overdue and every other measure is defined once, checked, and reused. The chat, the pages and the reports always show the same figure. |
| **Ready pages for every team** | Sales performance, leads and marketing, inventory and pricing against the market, collections with a daily call list, projects and construction, and a one-page customer file. |
| **Dashboards from a few questions** | Type one question per line and every line becomes a live chart. Share it with a team, or download it as PowerPoint. |
| **Reports that send themselves** | Schedule a dashboard or a question by email (every Sunday at 8:30, every working day...), or get an alert as soon as something new appears in the data. |
| **Stays inside the company** | Runs on the company's own server next to its data warehouse, with read-only access and permissions per workspace. No data goes to the cloud. |

## Screenshots

| Live overview | Ask in Arabic | ... or in English |
|---|---|---|
| <img src="media/01-home.jpg" width="300"> | <img src="media/02-ask-arabic.jpg" width="300"> | <img src="media/03-ask-english.jpg" width="300"> |
| **Sales performance** | **Inventory and pricing vs the market** | **Collections and call list** |
| <img src="media/04-sales.jpg" width="300"> | <img src="media/05-inventory-pricing.jpg" width="300"> | <img src="media/06-collections.jpg" width="300"> |
| **A dashboard from plain questions** | **Scheduled by email** | **Automations** |
| <img src="media/07-dashboard.jpg" width="300"> | <img src="media/08-schedule.jpg" width="300"> | <img src="media/09-automation.jpg" width="300"> |

## How it fits in a company

```mermaid
flowchart LR
    U["Managers and teams<br/>(browser, Arabic or English)"] --> DH
    subgraph DH["Data House (company server)"]
        A["Understands the question"] --> M["Verified metrics catalog<br/>one definition per number"]
        M --> G["Safety checks<br/>read-only, allowed tables only"]
    end
    G --> DW[("Company data warehouse")]
    DW --> O["Answer: number, chart,<br/>summary, Excel"]
    O --> U
    DH --> R["Dashboards, PowerPoint,<br/>scheduled emails and alerts"]
```

- **On-premise:** a local language model runs on the company's own hardware. Nothing is sent outside.
- **Read-only:** the assistant can only read the tables it is allowed to, and every query is checked before it runs.
- **Adaptable:** a new business is a new metrics catalog. The same platform runs the leasing and real-estate editions.

## Editions

- **Leasing / finance:** portfolio, arrears and NPL, collections, RM performance, monthly management report.
- **Real estate (this demo):** sales and leads, inventory and pricing, installments and collections, marketing ROI, construction progress.
- **Your business:** distribution, retail and others, on a short pilot with your own data.

## Contact

Interested in a live session on your own questions, or a pilot on your data?
**Omar Youssef** · omaryoussef.data@gmail.com · [LinkedIn](https://www.linkedin.com/in/omar-youssef-688635237/)

<sub>© 2026 Omar Youssef / Data Path. All rights reserved. Screens and data in this repository are from a fictional demo company.</sub>
