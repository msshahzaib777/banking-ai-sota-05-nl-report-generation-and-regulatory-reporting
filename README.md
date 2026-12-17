# 05 Natural-Language Report Generation and Regulatory Reporting

Use cases: natural-language report generation, regulatory reporting.

## 1. Problem framing

- **NL reporting:** a manager asks "deposits by region this quarter vs last" and gets a correct table, chart and short narrative. Core tech: text-to-SQL over the lakehouse + a data-analysis agent + narrative.
- **Regulatory reporting (SBP returns):** mostly deterministic. RPA/ETL fills the templates; the agent maps source fields to return lines, runs validation rules, explains variances, and drafts commentary. The agent never invents a number.

## 2. SOTA summary

Text-to-SQL on curated benchmarks is near human level: about 75% dev / 82% test execution accuracy on BIRD (late 2025). On enterprise-scale schemas (Spider 2.0: thousands of columns, dialects, multi-step) the best systems still solve roughly 17-55% depending on track. The gap is schema linking and business definitions, so current systems use schema-linking agents, multiple candidate SQL with a selector, and a semantic layer. Data-analysis agent benchmarks (DA-Code, InsightBench) show end-to-end insight generation is still weak (about 30% on DA-Code at publication). For regulation, research covers turning regulatory text into code and XBRL tagging; no end-to-end LLM filing system is published.

## 3. Recommended approach

1. Build a **semantic layer** (governed metrics: "deposits", "NPL", "CASA") over the lakehouse. The LLM writes queries against it, not against raw core-banking tables.
2. Text-to-SQL agent: schema linking + 3-5 candidate queries + execution-based selection + row-level security from the user's role.
3. Every answer shows the SQL and the metric definition used; users can mark it wrong (feeds evaluation set).
4. Regulatory reporting: RPA fills, agent validates and explains variance vs last period, analyst signs off.

## 4. Papers

| Year | Paper | Key point | Tag |
|---|---|---|---|
| 2026 | ReViSQL, "Human-Level Text-to-SQL via Reinforcement Learning on Verified Data", [arXiv 2603.20004](https://arxiv.org/abs/2603.20004) | Claims human-level on BIRD; introduces BIRD-Verified; 46.7% Spider 2-SQLite, 55.6% Spider 2-Snow | [V] |
| 2026 | Agentic-SQL Revisited: autonomy taxonomy and benchmark analysis, [arXiv 2608.15389](https://arxiv.org/abs/2608.15389) | Survey; notes Spider 2.0 numbers are not comparable across papers | [V] |
| 2026 | Reimagining Text-to-SQL: survey of LLM architectures, [arXiv 2611.00171](https://arxiv.org/abs/2611.00171) | Latest survey | [V] |
| 2026 | Learning dynamic workflows for text-to-SQL, [arXiv 2602.15564](https://arxiv.org/abs/2602.15564) | Agentic workflow selection | [V] |
| 2025 | Agentar-Scale-SQL, [arXiv 2509.24403](https://arxiv.org/abs/2509.24403) | 74.90% dev / 81.67% test EX on BIRD; #1 on 27 Nov 2025 | [V] |
| 2025 | AutoLink: schema exploration for text-to-SQL at scale, [arXiv 2511.17190](https://arxiv.org/abs/2511.17190) | Schema linking for large schemas (relevant to core banking) | [V] |
| 2025 | Financial Regulations Challenge at COLING 2025 (incl. XBRL task), [arXiv 2412.11159](https://arxiv.org/abs/2412.11159) | LLMs on regulation reading and XBRL tagging | [V] |
| 2025 | Fazlija et al., "Implementing Financial Regulations Using LLMs", [SSRN 5010694](https://papers.ssrn.com/abstract=5010694) | Basel III credit-risk SA to code; 6,000+ test cases | [V] |
| 2025 | Open LLMs for regulatory compliance verification in auditing, [arXiv 2507.16642](https://arxiv.org/abs/2507.16642) | Llama-2 70B strong at detecting non-compliance | [V] |
| 2024 | Spider 2.0, [arXiv 2411.07763](https://arxiv.org/abs/2411.07763) | Enterprise text-to-SQL; o1-preview agent 17% | [F] |
| 2024 | CHASE-SQL, [arXiv 2410.01943](https://arxiv.org/abs/2410.01943) | Multi-candidate generation + selection | [F] |
| 2024 | DA-Code, EMNLP 2024, [arXiv 2410.07331](https://arxiv.org/abs/2410.07331) | Data-science agent benchmark; best 30.5% | [V] |
| 2024 | InsightBench, [arXiv 2407.06423](https://arxiv.org/abs/2407.06423) | End-to-end business-analytics insight generation | [V] |
| 2024 | Survey: LLM text-to-SQL benchmarks and use cases, [arXiv 2412.05208](https://arxiv.org/abs/2412.05208) | Survey | [V] |

Leaderboards: bird-bench.github.io, spider2-sql.github.io.

## 5. Case studies

- EY: RAG system for a large bank's FR Y-14Q reporting; about 11,000 documents, 145 commercial loan facilities, audit trail per value, [EY case study](https://www.ey.com/en_us/insights/banking-capital-markets/case-study-ai-powered-commercial-loan-document-review) [V].
- Google Cloud: Gemini on BIRD single-model track and production text-to-SQL guidance, [blog](https://cloud.google.com/blog/products/databases/how-to-get-gemini-to-deeply-understand-your-database) [V].

## 6. POC metrics

Execution accuracy on an in-house gold set (100-200 real manager questions with verified SQL), result correctness vs Finance's own report, refusal rate on ambiguous questions, time-to-answer. Regulatory: validation errors caught, variance explanations accepted by analyst.

## 7. Risks and open questions

- Wrong-but-plausible numbers are the main risk: show SQL and definitions, never a bare number.
- Data access: lakehouse schemas and metric definitions needed early.
- List of central-bank returns in scope.

---
Part of [banking-ai-sota](https://github.com/msshahzaib777/banking-ai-sota): state-of-the-art notes for AI use cases in banking.
