<div align="center">

# Multi-Agent Orchestrator

### Snowflake Cortex MCP + Amazon S3 + Amazon Quick Suite

[![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)](https://www.snowflake.com)
[![Amazon S3](https://img.shields.io/badge/Amazon_S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white)](https://aws.amazon.com/s3/)
[![Amazon Quick Suite](https://img.shields.io/badge/Amazon_Quick_Suite-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/quick/)

[![MCP Protocol](https://img.shields.io/badge/MCP-Model_Context_Protocol-00ADD8?style=flat-square)](https://modelcontextprotocol.io)
[![Cortex Agent](https://img.shields.io/badge/Cortex-Agent_|_Analyst_|_Search-29B5E8?style=flat-square)](https://docs.snowflake.com/en/user-guide/snowflake-cortex)
[![OAuth 2.0](https://img.shields.io/badge/Auth-OAuth_2.0-EB5424?style=flat-square&logo=auth0&logoColor=white)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

---

**A multi-agent architecture that routes natural language queries across
Snowflake and Amazon S3 through a unified Amazon Quick Suite agent.**

[Full Setup Guide](setup/00_README.md)

</div>

---

## Architecture

```
                    ┌─────────────────────────┐
                    │   User (Quick Suite      │
                    │   Chat / Dashboard)      │
                    └────────┬────────────────┘
                             │
                    ┌────────▼────────────────┐
                    │  Amazon Quick Suite      │
                    │  Chat Agent              │
                    │  (Orchestrator)          │
                    └────┬──────────┬─────────┘
                         │          │
            ┌────────────▼──┐  ┌───▼─────────────┐
            │  Snowflake    │  │  Amazon S3       │
            │  MCP Server   │  │  Knowledge Base  │
            │  (SSE+OAuth)  │  │                  │
            └───────┬───────┘  └───┬──────────────┘
                    │              │
        ┌───────────▼──┐    ┌─────▼────────────┐
        │ Cortex Agent │    │ S3 CSV Files      │
        │ - Analyst    │    │ - freight_costs   │
        │ - Search x2  │    │ - customer_returns│
        └──────────────┘    └──────────────────┘
```

## How It Works

The Quick Suite chat agent uses two tools, each with different data. It picks the right tool based on the question.

| Tool | Platform | Data |
|---|---|---|
| **supply-chain-agent** | Snowflake (via MCP) | Suppliers, products, purchase orders, inventory, warehouses, supplier emails, inspection reports |
| **supply_chain_space_s3** | Amazon S3 Knowledge Base | Freight/shipping costs (60 rows), customer returns and complaints (40 rows) |

For questions that span both domains, the agent calls both tools and combines the results using `product_id` (1001-1050) as the join key.

## Repository Structure

```
.
├── README.md                          # This file
├── S3_csvs/                           # CSV files for S3 Knowledge Base
│   ├── freight_costs.csv              # Shipping cost records (60 rows)
│   └── customer_returns.csv           # Customer returns with complaint text (40 rows)
└── setup/
    ├── 00_README.md                   # Full setup guide (start here)
    ├── 01–09_*.sql                    # Snowflake setup scripts
    └── 10_quicksuite_instructions.md  # Quick Suite chat agent instructions
```

## Quick Start

| Phase | Platform | What You Build |
|:---:|---|---|
| **1** | Snowflake | Database, tables, data, Cortex Search, Semantic View, Agent, MCP Server + OAuth |
| **2** | Amazon S3 + Quick Suite | S3 bucket, CSV upload, Quick Suite Knowledge Base |
| **3** | Amazon Quick Suite | Chat Agent with Snowflake MCP + S3 Knowledge Base tools |
| **4** | All | End-to-end testing across both platforms |

See the **[Full Setup Guide](setup/00_README.md)** for step-by-step instructions.

## Sample Questions

**Snowflake only (via supply-chain-agent):**
- "What products are at critical stockout risk?"
- "Which suppliers have reliability scores below 0.7?"
- "Search supplier emails about quality complaints"

**S3 Knowledge Base only (via supply_chain_space_s3):**
- "Which carriers have the highest average shipping costs?"
- "What are the most common reasons for customer returns?"
- "Show me customer complaints about defective products"

**Cross-platform (both tools):**
- "Which products with stockout risk have the most customer complaints?"
- "Which suppliers produce products with the highest return rates?"

---

<div align="center">

### Built With

<a href="https://www.snowflake.com"><img src="https://cdn.simpleicons.org/snowflake/29B5E8" width="40" alt="Snowflake"></a>
&nbsp;&nbsp;&nbsp;
<a href="https://aws.amazon.com/quick/"><img src="https://img.shields.io/badge/Amazon-Quick_Suite-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="Amazon Quick Suite"></a>
&nbsp;&nbsp;&nbsp;
<a href="https://modelcontextprotocol.io"><img src="https://img.shields.io/badge/MCP-Protocol-00ADD8?style=flat-square" alt="MCP"></a>

---

[![GitHub stars](https://img.shields.io/github/stars/curious-bigcat/snowflake-cortex-mcp-foundry-fabric-multi-agent?style=social)](https://github.com/curious-bigcat/snowflake-cortex-mcp-foundry-fabric-multi-agent)

</div>
