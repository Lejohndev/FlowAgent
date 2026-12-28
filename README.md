<div align="center">

# FlowAgent

### Autonomous Performance Analytics & Audit Agent for Mother & Baby Pharmaceutical Operations

<p>
  <img src="https://img.shields.io/badge/Domain-Pharma%20%7C%20Mother%20%26%20Baby-1E3A8A?style=for-the-badge" alt="Domain">
  <img src="https://img.shields.io/badge/Runtime-Docker%20%2B%20s6--overlay-0F172A?style=for-the-badge&logo=docker&logoColor=38BDF8" alt="Docker">
  <img src="https://img.shields.io/badge/Interface-Web%20Dashboard%20%26%20Telegram-1D4ED8?style=for-the-badge&logo=telegram&logoColor=white" alt="Channels">
  <img src="https://img.shields.io/badge/Protocol-MCP%20%2B%20Multi--LLM-111827?style=for-the-badge" alt="MCP">
</p>

<p>
  <strong>Analyze KPIs · Audit Operational Risks · Recommend Prioritized Actions · Automate Executive Reporting</strong>
</p>

</div>

---

## Executive Overview

**FlowAgent** is a specialized AI-agent platform designed for companies distributing and selling pharmaceutical and healthcare products for mothers and babies — including prenatal vitamins, infant formula, probiotics, pediatric OTC medicines, baby skincare, and postpartum care.

Operating in mother & baby pharma requires tight control over **shelf-life (FEFO)**, **batch traceability**, **channel coverage** (pharmacies, hospitals, mother & baby chains, e-commerce), **margin leakage from trade promotions**, and **field sales productivity**. FlowAgent ingests operational datasets, audits performance against targets and compliance rules, detects anomalies early, and delivers clear, prioritized recommendations through a **Web Dashboard** and **Telegram**.

> [!NOTE]
> FlowAgent is built on top of the open-source [Hermes Agent](https://github.com/NousResearch/hermes-agent) runtime, which provides the core multi-LLM orchestration, tool execution, persistent memory, cron scheduler, and messaging gateway.

---

## System Architecture

FlowAgent runs as a **closed-loop agent architecture** connecting the reasoning core, domain analytics plugins, business data sources, user channels, and persistent runtime state:

<p align="center">
  <img src="assets/flowagent-architecture.svg" alt="FlowAgent Closed-Loop Architecture" width="100%">
</p>

### How Each Layer in the Loop Works

| Stage | Component | Transport / Interface | Role in FlowAgent |
| :---: | :--- | :--- | :--- |
| **1** | **FlowAgent Core** | `LLM · MCP Client` | Interprets natural-language business questions, plans multi-step analytical queries, invokes tools, and synthesizes executive recommendations. |
| **2** | **Analytics Bundle** | `stdio` → `plugin.json` | Domain-specific KPI calculators, FEFO expiry auditors, anomaly detectors, and pharma reporting skills packaged as modular tools. |
| **3** | **ERP & Data Hub** | `OAuth` → `MCP Server` | Connects to Excel/CSV exports, SQL databases, ERP/DMS systems, and inventory ledgers with authenticated read access. |
| **4** | **UI & Channels** | `Dashboard · Telegram` | Surfaces interactive reports, real-time chat, near-expiry alerts, and approval workflows to managers via Web UI (`:9119`) and Telegram. |
| **5** | **Agent Runtime** | `Webhook / context` → `Hooks · Memory · Cron` | Captures user feedback, persists organizational memory across sessions, runs scheduled reports (daily/weekly/monthly), and feeds fresh context back into **FlowAgent Core**. |

---

## End-to-End Analytics & Audit Pipeline

```mermaid
flowchart LR
    A["Raw Business Data<br/>(Excel · CSV · ERP/DMS)"] --> B["Validation & Cleaning<br/>(Schema · Units · Dates)"]
    B --> C["Pharma KPI Engine<br/>(Revenue · Margin · FEFO)"]
    C --> D["Audit & Risk Detection<br/>(Anomalies · Near-Expiry · Gaps)"]
    D --> E["Actionable Recommendations<br/>(Prioritized by Impact)"]
    E --> F["Automated Delivery<br/>(Web Dashboard · Telegram · Cron)"]
```

1. **Data Intake & Validation** — Ingests sales orders, inventory batches, outlet master data, sales targets, and return logs; flags missing fields, duplicate entries, unit mismatches, and invalid expiry dates.
2. **KPI Computation** — Standardizes metrics across SKU, category, region, channel, and time period so leadership and operations read from one source of truth.
3. **Performance & Risk Audit** — Benchmarks results against targets and historical trends; highlights stockout risks, near-expiry batches, margin erosion, and inactive accounts.
4. **Prioritized Recommendations** — Generates concrete actions ranked by revenue protection, margin recovery, or compliance urgency.
5. **Continuous Feedback Loop** — Delivers summaries on demand or on schedule and remembers business context (targets, seasonal cycles, key accounts) across sessions.

---

## Stakeholder Value Matrix

| Stakeholder | Key Decisions Supported |
| :--- | :--- |
| **Executives / Board** | Monthly P&L and revenue health, category growth drivers, strategic priorities |
| **Sales Leadership** | Rep & territory rankings, quota attainment, outlet reactivation, channel mix |
| **Supply Chain & Warehouse** | Days of inventory (DOH), **FEFO & near-expiry risk**, stockout prevention, reorder quantities |
| **Marketing & Trade** | Promotion ROI, discount impact on gross margin, SKU velocity (ABC/Pareto) |
| **Quality & Compliance** | Batch/lot traceability completeness, cold-chain/storage compliance, product license renewals |

---

## Pharmaceutical & Mother-Baby KPI Framework

| Pillar | Core Metrics Monitored |
| :--- | :--- |
| **Sales & Revenue** | Net revenue by SKU/category/region/channel · MoM/QoQ/YoY growth · Target attainment · AOV & order frequency · ABC / Pareto SKU ranking |
| **Profitability** | Gross margin by SKU & channel · Trade discount & promo erosion · Cost-to-serve by distribution tier |
| **Inventory & FEFO** | Inventory turnover & DOH · **Near-expiry stock (< 90 / 180 days)** · Expired write-off rate · FEFO adherence · Stockout rate & lost sales |
| **Distribution & Channels** | Active vs. registered outlets (pharmacies, hospitals, mother & baby chains, e-commerce) · Numeric & weighted distribution · Churning outlets |
| **Sales Force Productivity** | Revenue & orders per rep · Call/visit frequency · Visit-to-order conversion · New outlet acquisition rate |
| **Customer & Product Quality** | Repeat purchase & retention rate · Return & complaint rate by batch/SKU · Batch traceability & registration expiry tracking |

---

## Example Prompts & Sample Audit Outputs

Managers can query FlowAgent in plain English or Vietnamese from the Web Dashboard or Telegram:

```text
• "Summarize last month's revenue by region and highlight territories below 85% of target."
• "List all infant formula and probiotic batches expiring within 90 days and quantify value at risk."
• "Why did gross margin on prenatal vitamins drop in Q3? Separate price, mix, and discount effects."
• "Which tier-1 pharmacies stopped ordering in the last 60 days, and who owns those accounts?"
• "Every Monday at 08:00, send a weekly executive KPI digest and near-expiry alert to Telegram."
```

### Sample Recommendation Output

| Area | Finding | Recommended Action |
| :--- | :--- | :--- |
| **Inventory (FEFO)** | 1,420 units of Probiotic Drops (Batch `PB-2604`) expire in 78 days in Central Warehouse | Reallocate stock to top-10 high-velocity mother & baby chains with a 10% bundle promo within 14 days |
| **Sales Coverage** | 23 active pharmacies in Region B had zero orders over the past 60 days | Trigger rep follow-up list and reassign chronically unvisited accounts before next billing cycle |
| **Margin Control** | Blanket 15% e-commerce discount on top-3 SKUs reduced gross margin by 4.2 pts with < 3% lift | Cap discount at 8% on inelastic hero SKUs and shift promo budget to slow-moving complementary items |
| **Compliance** | 2 pediatric OTC registration certificates expire next quarter | Open renewal workflow immediately to prevent distribution interruption |

---

## Recommended Input Data Schema

| Dataset | Recommended Columns |
| :--- | :--- |
| `sales_orders` | `order_id`, `order_date`, `outlet_id`, `sku`, `qty`, `unit_price`, `discount`, `rep_id`, `region`, `channel` |
| `products` | `sku`, `product_name`, `category`, `unit_cost`, `list_price`, `reg_number`, `reg_expiry`, `storage_req` |
| `inventory_batches` | `sku`, `batch_no`, `warehouse`, `qty_on_hand`, `mfg_date`, `expiry_date` |
| `outlets` | `outlet_id`, `outlet_name`, `channel_type`, `region`, `tier`, `status` |
| `sales_team` | `rep_id`, `rep_name`, `region`, `monthly_target` |
| `returns_complaints` | `date`, `sku`, `batch_no`, `qty`, `reason_code` |

> [!IMPORTANT]
> **Data Privacy & Regulatory Compliance:** Remove or anonymize all personally identifiable information (patient, mother, or end-consumer data) before ingesting datasets, and ensure deployment aligns with your local healthcare and data-protection regulations.

---

## Quick Start (Docker)

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows / macOS) or Docker Engine + Compose (Linux)
- An LLM provider API key (Google Gemini, OpenAI, Anthropic, or OpenRouter)
- *(Optional)* A Telegram bot token from [@BotFather](https://t.me/BotFather)

### 1. Build & Launch

```powershell
cd Agent-flow
docker compose -f compose.hermes.local.yml up -d --build
```

| Service | Local Endpoint | Notes |
| :--- | :--- | :--- |
| **Web Dashboard** | `http://localhost:9119` | Credentials are stored in `.env.local` (gitignored) |
| **OpenAI-Compatible API** | `http://localhost:8642` | Health check at `/health`; API key in `.env.local` |

### 2. Configure Providers & Telegram
1. Open **`http://localhost:9119/env`** (**Keys**) and add your LLM API key (e.g. `GEMINI_API_KEY`, `OPENAI_API_KEY`, or `OPENROUTER_API_KEY`).
2. Open **`http://localhost:9119/models`** (**Models**) and select your preferred model.
3. *(Optional)* Open **`http://localhost:9119/channels`** (**Channels → Telegram**), enter your `TELEGRAM_BOT_TOKEN` and your Telegram User ID in `TELEGRAM_ALLOWED_USERS`.

### 3. Common Operations

```powershell
docker compose -f compose.hermes.local.yml logs -f    # stream live container logs
docker compose -f compose.hermes.local.yml restart    # apply .env / config changes
docker compose -f compose.hermes.local.yml down       # stop and remove containers
```

---

## Roadmap

- **Phase 1 — Foundation** *(Current)*
  - [x] Containerized runtime with Web Dashboard, API server, and Telegram gateway
  - [x] Cross-platform Windows/Linux Docker workflow (`compose.hermes.local.yml`, LF line-ending enforcement)
- **Phase 2 — Pharma KPI & Audit Engine**
  - [ ] Standardized Excel/CSV templates and automated schema validator
  - [ ] Dedicated `pharma-kpi` skill bundle (FEFO near-expiry, ABC analysis, margin waterfall, outlet churn)
  - [ ] Automated weekly executive report and near-expiry alerts via Telegram
- **Phase 3 — Enterprise Integration & Forecasting**
  - [ ] Read-only MCP connectors for ERP / DMS / SQL data warehouses
  - [ ] SKU-level demand forecasting and safety-stock optimization
