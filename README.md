# Agent-flow — Performance Analytics Agent for a Mother & Baby Pharmaceutical Business

**Agent-flow** is an AI-agent project that analyzes operating metrics, audits business performance, and recommends improvements for a company that sells pharmaceutical and healthcare products for mothers and babies (prenatal vitamins, infant formula, probiotics, baby skincare, postpartum care, OTC pediatric medicines, and related products).

The agent reads the company's sales, inventory, distribution, and team data, calculates key performance indicators (KPIs), flags risks, and produces clear, actionable recommendations. Managers can talk to it from a web dashboard or directly from **Telegram**.

> [!NOTE]
> Agent-flow is built on top of the open-source [Hermes Agent](https://github.com/NousResearch/hermes-agent) framework, which provides the agent runtime, tools, memory, scheduling, and messaging gateway.

---

## Goals

1. **Analyze** — turn raw business data into consistent, comparable KPIs.
2. **Audit** — detect underperformance, anomalies, compliance risks, and data quality issues.
3. **Recommend** — propose concrete, prioritized actions to improve revenue, margin, inventory health, and team productivity.
4. **Report** — deliver scheduled daily, weekly, and monthly summaries without manual work.

---

## Who It Is For

| Role | What they get |
| ---- | ------------- |
| Executives / Board | Monthly performance overview, growth trends, strategic recommendations |
| Sales managers | Rep and region rankings, target attainment, channel coverage gaps |
| Supply chain / Warehouse | Stock levels, near-expiry alerts, stockout risks, reorder suggestions |
| Marketing | Product and campaign performance, customer retention insights |
| Quality & Compliance | Batch traceability checks, storage condition and expiry compliance flags |

---

## Key Metrics Tracked

### Sales & Revenue
- Revenue by product, category, region, channel, and period
- Growth rates (MoM, QoQ, YoY) and target attainment
- Average order value and order frequency
- Top and bottom performing SKUs (Pareto / ABC analysis)

### Profitability
- Gross margin by SKU, category, and channel
- Discount and promotion impact on margin
- Cost-to-serve by distribution channel

### Inventory & Supply Chain
- Inventory turnover and days of inventory on hand (DOH)
- Stockout rate and lost-sales estimate
- **Near-expiry and expired stock** (critical for pharmaceuticals and infant formula)
- FEFO (First-Expired, First-Out) compliance
- Supplier lead time and fill rate

### Distribution & Channels
- Coverage of pharmacies, hospitals, mother & baby stores, and e-commerce
- Active outlets vs. total registered outlets
- Channel mix and channel growth

### Sales Team Productivity
- Revenue and orders per sales representative
- Visit frequency and visit-to-order conversion
- New outlet acquisition rate

### Customers
- Customer retention and repeat-purchase rate
- Customer lifetime value (CLV) by segment
- Returns and complaint rate by product

### Quality & Compliance
- Batch / lot traceability completeness
- Storage condition records (e.g., temperature-sensitive products)
- Product registration and license expiry tracking

---

## How It Works

```mermaid
flowchart LR
    A["Business data (Excel / CSV / database)"] --> B["Data validation & cleaning"]
    B --> C["KPI calculation"]
    C --> D["Performance audit & anomaly detection"]
    D --> E["Recommendations"]
    E --> F["Reports: Dashboard / Telegram / scheduled"]
```

1. **Data intake** — upload Excel or CSV exports (sales, inventory, outlets, sales reps, returns) or connect a data source.
2. **Validation** — the agent checks for missing values, duplicates, inconsistent units, and invalid dates.
3. **KPI calculation** — metrics are computed per product, region, channel, and period.
4. **Audit** — results are compared against targets, previous periods, and internal benchmarks; risks are flagged.
5. **Recommendations** — the agent proposes prioritized actions with the reasoning and expected impact.
6. **Delivery** — results are returned in chat, on the dashboard, or as scheduled reports.

---

## Example Questions

You can ask the agent in plain language (English or Vietnamese), for example:

- *"Summarize last month's revenue by region and compare it with the target."*
- *"Which SKUs will expire within the next 90 days, and how much stock is at risk?"*
- *"Rank sales reps by target attainment this quarter and explain the bottom three."*
- *"Why did infant formula margin drop in Q3?"*
- *"Which pharmacies stopped ordering in the last 60 days?"*
- *"Suggest reorder quantities for fast-moving products for the next 4 weeks."*
- *"Send me a weekly performance report every Monday at 8:00 AM."*

---

## Sample Recommendations

The agent produces recommendations such as:

- **Inventory:** Move near-expiry probiotic stock to high-turnover channels and run targeted promotions before the expiry window.
- **Sales:** Reassign inactive outlets in Region B to top-performing reps; schedule follow-up visits for pharmacies with declining orders.
- **Pricing:** Reduce blanket discounts on high-demand SKUs where margin erosion outweighs volume gain.
- **Supply chain:** Increase safety stock for infant formula SKUs with stockout rates above the threshold.
- **Compliance:** Complete missing batch records and renew product registrations expiring in the next quarter.

---

## Recommended Input Data

| Dataset | Suggested fields |
| ------- | ---------------- |
| Sales orders | Order ID, date, outlet ID, SKU, quantity, unit price, discount, sales rep, region, channel |
| Products | SKU, name, category, unit cost, list price, registration number, storage requirement |
| Inventory | SKU, batch/lot, warehouse, quantity, manufacturing date, expiry date |
| Outlets / Customers | Outlet ID, name, type (pharmacy, hospital, store, online), region, status |
| Sales team | Rep ID, name, region, monthly target |
| Returns & complaints | Date, SKU, batch, quantity, reason |

> [!IMPORTANT]
> Remove or anonymize personal data (patient or end-customer information) before sharing data with the agent, and follow your local data protection and pharmaceutical regulations.

---

## Getting Started (Docker)

### Requirements
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- An API key for an LLM provider (e.g., Google Gemini, OpenAI, Anthropic, or OpenRouter)
- *(Optional)* A Telegram bot token from [@BotFather](https://t.me/BotFather)

### Run

```powershell
cd Agent-flow
docker compose -f compose.hermes.local.yml up -d --build
```

| Service | URL |
| ------- | --- |
| Web dashboard | http://localhost:9119 |
| OpenAI-compatible API | http://localhost:8642 |

Dashboard login credentials and the API key are stored in `.env.local`.

### Configure
1. Open the dashboard → **Keys** and add your LLM API key.
2. Open **Models** and choose the model to use.
3. *(Optional)* Open **Channels → Telegram**, add your bot token and your Telegram user ID to `TELEGRAM_ALLOWED_USERS`.

### Common commands

```powershell
docker compose -f compose.hermes.local.yml logs -f     # view logs
docker compose -f compose.hermes.local.yml restart     # apply config changes
docker compose -f compose.hermes.local.yml down        # stop
```

---

## Roadmap

- [ ] Standard data templates for sales, inventory, and outlets
- [ ] Built-in KPI skill library for pharmaceutical distribution
- [ ] Automated weekly and monthly performance reports via Telegram
- [ ] Near-expiry and stockout alerting
- [ ] Sales forecasting by SKU and region
- [ ] Integration with ERP / DMS systems
