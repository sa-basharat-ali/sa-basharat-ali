# Syed Ahmed Basharat Ali (Basharat)

**Data scientist, analytics engineer, data analyst and product analyst based in New York City.** I work on payments, fraud, settlement and reconciliation data, metric definitions and semantic layers, experimentation and causal inference, and LLM evaluation.

**Open to roles anywhere in the US** (on-site, hybrid or remote; open to relocating): Data Scientist, Analytics Engineer, Data Analyst, Product Analyst, Senior Data Analyst, Business Operations / Strategy & Operations, Strategic Finance analytics.

- Payments, fraud and risk data science: [basharat.net/data-scientist-payments-fraud-new-york](https://www.basharat.net/data-scientist-payments-fraud-new-york)
- Analytics engineering (dbt, multi-tenant Snowflake): [basharat.net/analytics-engineer-dbt-snowflake](https://www.basharat.net/analytics-engineer-dbt-snowflake)
- Data analyst (SQL, Tableau, reconciliation): [basharat.net/data-analyst-new-york](https://www.basharat.net/data-analyst-new-york)
- Product analyst (experiments, retention, causal inference): [basharat.net/product-analyst-new-york](https://www.basharat.net/product-analyst-new-york)
- AI-assisted data engineering with Claude Code and MCP: [basharat.net/ai-data-engineering-claude-code-mcp](https://www.basharat.net/ai-data-engineering-claude-code-mcp)
- LLM evaluation and LLM-as-a-judge validation: [basharat.net/llm-evaluation-data-scientist](https://www.basharat.net/llm-evaluation-data-scientist)

[basharat.net](https://www.basharat.net) · [LinkedIn](https://linkedin.com/in/sa-basharat-ali) · sabasharat.ali@gmail.com

---

## Experience

- **Graduate Assistant, AI Implementation, Mercy University** (New York, Dec 2025 to present). University-wide Ethical AI Faculty Toolkit and GenAI literacy curriculum for 5,000+ students.
- **Freelance Data Science & AI Consultant** (own consulting practice). Through it I was Lead Data Scientist at a Saudi edge-AI startup (client): traced an 80% upstream data loss across a 150-device fleet, stabilized a 137 GB PostgreSQL backbone failing 8-hour Airbyte syncs, and shipped a 31-model dbt platform (including an 11-model migration) across a multi-tenant Snowflake warehouse with 50+ client schemas. Also built a bilingual Arabic/English AI assistant on OpenAI function calling for a KSA grocery-delivery startup (client). Available for freelance work: [basharat.net/freelance](https://www.basharat.net/freelance).
- **Data Scientist, Geidea** (Riyadh, Aug 2023 to Jan 2025), a major Saudi payments processor. Promoted from Business Analyst within 6 months; member of the executive strategy team. Real-time anomaly detection on up to 15M daily payment transactions; merchant churn and revenue forecasting that informed a tiered retention strategy, cutting merchant churn from 35% to about 15% on a $5M+ portfolio; segmentation of 40,000+ merchants by MCC, interchange and chargeback behavior; settlement and onboarding data models covering 400,000+ POS terminals; automated collections pipelines contributing to $8M+ in additional annual profit; FinOps reconciliation and SLA reporting across 5+ teams.
- **Senior Data Consultant, EY** (Karachi, Jan 2022 to Jun 2023). Founding member of EY Pakistan's Business Consulting data team. Analytics, predictive modeling, audit automation and C-suite dashboards for a global pharmaceutical company and a major food company; internal reporting layer for EY Pakistan leadership.
- **Data Analyst, Proxima AI** (Karachi, May 2021 to Jan 2022).

**Education:** M.S. Business Analytics, Mercy University (GPA 4.0, Aug 2026; founder and president of the Data & AI Club). B.S. Computer Science, University of Karachi.

---

## AI agent and LLM evaluation

Real model output, scored against known answers on synthetic data.

| Repository | What it shows |
|---|---|
| [context-evals](https://github.com/sa-basharat-ali/context-evals) | The same AI data agent went from 38% to 98% correct on 14 questions as its written context improved. None of 252 queries errored; 70 were wrong. The last fixes were tuned on the same questions. [Write-up](https://www.basharat.net/projects/context-evals) |
| [fraud-explanation-faithfulness](https://github.com/sa-basharat-ali/fraud-explanation-faithfulness) | 16 of 40 AI-written fraud explanations cited a reason the model ignored or counted against fraud. Supplying the real reasons cut that to 0 of 40. [Write-up](https://www.basharat.net/projects/fraud-explanation-faithfulness) |
| [growth-analyst-evals](https://github.com/sa-basharat-ali/growth-analyst-evals) | An AI analyst got 10 of 16 answers right from the schema alone and 16 of 16 with metric definitions. [Write-up](https://www.basharat.net/projects/growth-analyst-evals) |
| [who-should-a-rep-call](https://github.com/sa-basharat-ali/who-should-a-rep-call) | AI account briefs stated 12 of 68 facts the CRM record could not support. Allowing "unknown" cut that to 0. [Write-up](https://www.basharat.net/projects/who-should-a-rep-call) |

---

## Public work (each runs locally with the Python standard library)

The newer projects below use synthetic data with a fixed seed.

| Repository | What it shows |
|---|---|
| [ledger-integrity](https://github.com/sa-basharat-ali/ledger-integrity) | Reconciliation for agentic payments. Daily totals see the net error, not the gross: netting hid $32,732 (46%) of $71,570. A retry with a regenerated idempotency key was caught 0 of 53 times and was 93% of undetected dollar-hours. |
| [marketplace-payout-reconciliation](https://github.com/sa-basharat-ali/marketplace-payout-reconciliation) | 122,810 orders across three money records. Daily-total checks fire on 31 of 31 days of a clean book; a fee computed on tax passes every reconciliation until fees are recomputed from policy. |
| [merchant-freeze-economics](https://github.com/sa-basharat-ali/merchant-freeze-economics) | Pricing a merchant freeze against the fraud it prevents across 60,000 merchants. A 98%-recall policy loses $9.1M versus freezing nobody; cutting review time from 3 days to 1 is worth more than a two-point AUC gain. |
| [fraud-queue-economics](https://github.com/sa-basharat-ali/fraud-queue-economics) | Expected-value triage for a fraud review queue. Alert recall falls 85.1% to 80.0% while dollar recall rises 76.8% to 93.0% at 54% lower cost. |
| [llm-judge-validation](https://github.com/sa-basharat-ali/llm-judge-validation) | Validating an LLM judge against human labels. It overstates quality by 5.2 points overall and 19.4 in one category; its own confidence interval contains the truth 0% of the time. |
| [semantic-layer-trust-harness](https://github.com/sa-basharat-ali/semantic-layer-trust-harness) | Auditing a semantic layer against independent ground truth. 40 of 90 queries (44%) have no single correct answer until an allocation rule is declared. |
| [ai-spend-intelligence](https://github.com/sa-basharat-ali/ai-spend-intelligence) | AI spend from a raw card feed: 231 descriptors resolved to 15 vendors, seat vs usage billing classified, and metered spend shown to be uncallable before about day 12 of the month. |
| [fleet-silent-failure-detection](https://github.com/sa-basharat-ali/fleet-silent-failure-detection) | Silent-failure detection for a 314-device capture fleet. Row counts catch 18 of 43 failures; content checks catch 43 of 43. |
| [on-time-delivery-causal](https://github.com/sa-basharat-ali/on-time-delivery-causal) | Causal study on 101,684 orders. The definition of "on time" flips the effect on repeat purchase from -0.38 to +0.51 points. |
| [usage-to-revenue](https://github.com/sa-basharat-ali/usage-to-revenue) | Invoices fell 7.9% short of the contract value of usage: $72.49M against $78.71M. [Write-up](https://www.basharat.net/projects/usage-to-revenue) |
| [cash-application-truth](https://github.com/sa-basharat-ali/cash-application-truth) | 99.0% of payments matched, 94.2% correctly, and 38 paid invoices still showed as past due. [Write-up](https://www.basharat.net/projects/cash-application-truth) |
| [definition-gap-finder](https://github.com/sa-basharat-ali/definition-gap-finder) | One month of churn reads from -3.0% to 4.3% depending on the definition. [Write-up](https://www.basharat.net/projects/definition-gap-finder) |
| [headless-checkout-readout](https://github.com/sa-basharat-ali/headless-checkout-readout) | Before-and-after overstated a checkout launch 2.2 times; difference-in-differences read +7.0 points against a true +6.1. [Write-up](https://www.basharat.net/projects/headless-checkout-readout) |
| [accounting-cutover-readiness](https://github.com/sa-basharat-ali/accounting-cutover-readiness) | All 60 trial balances tied out, but only 11 of 60 properties were ready to move accounting systems. [Write-up](https://www.basharat.net/projects/accounting-cutover-readiness) |
| [plg-funnel-diagnostics](https://github.com/sa-basharat-ali/plg-funnel-diagnostics) | Signup-to-paid was 28.0% per signup and 19.4% per company. [Write-up](https://www.basharat.net/projects/plg-funnel-diagnostics) |
| [custodian-reconciliation](https://github.com/sa-basharat-ali/custodian-reconciliation) | Total assets matched on 62 of 63 days while account-level errors sat underneath on 61. [Write-up](https://www.basharat.net/projects/custodian-reconciliation) |
| [charter-grade-deposit-marts](https://github.com/sa-basharat-ali/charter-grade-deposit-marts) | The same $6.78B of deposits reads as 64.6% or 17.1% uninsured depending on the sweep, owner grain and outside deposits. [Write-up](https://www.basharat.net/projects/charter-grade-deposit-marts) |
| [accounting-gtm-data-model](https://github.com/sa-basharat-ali/accounting-gtm-data-model) | The CRM type field overstated new-customer ARR by 44% until duplicates were resolved. [Write-up](https://www.basharat.net/projects/accounting-gtm-data-model) |
| [ai-spend-nowcast](https://github.com/sa-basharat-ali/ai-spend-nowcast) | An early read showed the top-1% per-employee AI spending cutoff down 24.9%; once every invoice posted it was 12.1%. [Write-up](https://www.basharat.net/projects/ai-spend-nowcast) |

---

## Tools

Python, SQL, R, dbt, Snowflake, PostgreSQL, Oracle, Airflow, Airbyte, Talend, Tableau, Power BI, Metabase, scikit-learn, XGBoost, CatBoost, PyTorch, ARIMA, causal inference, OpenAI and Anthropic APIs, RAG, MCP, Claude Code, Cursor, AWS, Docker, GitHub Actions.
