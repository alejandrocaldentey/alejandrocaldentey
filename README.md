### Hi, I'm Alejandro Caldentey 👋

**Data Architect.** I design data platforms that turn scattered data into decisions — with or without AI.

Industrial engineer by training, data engineer by practice, business strategist by necessity. I work independently under the [Datalethia](https://datalethia.com) brand. Previously: data projects at Schneider Electric, Accenture and Vibia.

---

## Portfolio

Each repository answers one architecture question, with the decisions written down and tests that run.

| The question | What it shows | Repository |
|---|---|---|
| **How long does a farm price shock take to reach the shelf?** | One metric catalogue that feeds SQL, Power BI, forecasts and alerts. [Live demo](https://food-price-transmission-dashboard.vercel.app) | [Food prices on Microsoft Fabric](https://github.com/alejandrocaldentey/fabric-lakehouse-food-prices) + [dashboard](https://github.com/alejandrocaldentey/fabric-lakehouse-food-prices-dashboard) |
| **If tables are open, does the engine still matter?** | The same dbt project on two engines, compared row by row every day, with the cost of each | [dbt + Iceberg on AWS](https://github.com/alejandrocaldentey/dbt-iceberg-multi-engine) |
| **What if the number in the report is a contract?** | A definition written once, tested on every change, that money depends on | [Clinical analytics, dbt + Snowflake](https://github.com/alejandrocaldentey/insurer-grade-clinical-analytics-dbt-snowflake) |
| **How do you process machine data exactly once?** | Streaming, patient history and one recommended action per department, checked in CI | [Clinical lakehouse on Databricks](https://github.com/alejandrocaldentey/clinical-lakehouse-databricks) |
| **What does an AI agent need to remember, and who checks it?** | The data architecture behind my own agents: memory, instructions and decisions in Postgres, with a teacher agent as the worked example | [Data architecture for AI agents](https://github.com/alejandrocaldentey/ai-agents-data-architecture) |

## Is the data ready for an AI agent?

That is the question I add to every case. An agent is only as reliable as the architecture under it, so I
check the same five layers and say openly what is missing.

| Layer | Fabric | Iceberg | Snowflake | Databricks |
|---|:---:|:---:|:---:|:---:|
| **1. Tested data**: can I trust the input? | ✅ | ✅ | ✅ | ✅ |
| **2. Certified metrics**: one definition per number | ✅ | 🟡 | ✅ | 🟡 |
| **3. Tools**: what may the agent touch? | 🟡 | ⚪ | ⚪ | ⚪ |
| **4. Measured**: how often is it right, and does it say "I don't know"? | ⚪ | ⚪ | ⚪ | ⚪ |
| **5. A person decides**: who approves? | ✅ | 🟡 | 🟡 | ✅ |

✅ works · 🟡 in part · ⚪ designed only. Layers 3 and 4 are what I am building now, starting with Fabric.

## How I build

- **Decisions on record.** Every case says what I chose, what I rejected and why.
- **Runs, not slides.** Tests run on every change, and you can repeat them without asking me for access.
- **Open data only.** Live public APIs, or synthetic data generated in the repository.
- **Cost on the table.** The Fabric and Iceberg cases publish what they cost, and what is not verified yet.

---

## Stack

![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-117865?logo=microsoft&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?logo=snowflake&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?logo=dbt&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?logo=apachespark&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)

Medallion architecture · Data modelling · Data governance & quality (Purview, Collibra, Unity Catalog) · MDM · Semantic layers · CI/CD for data

---

📫 Let's talk: [LinkedIn](https://www.linkedin.com/in/alejandro-caldentey-datalethia/) · [datalethia.com](https://datalethia.com)
