# Hi, I'm Alex Druz 👋

**Integration Engineer & QA Lead in iGaming** · Poland (remote)

I connect casino games to operator platforms on the game provider (RGS) side.
9+ years in software testing and QA, 4 of them in iGaming: technical setup, API testing,
troubleshooting, QA sign-off and production releases.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-alex--druz-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alex-druz/)

---

## 🎯 What I do

- **Operator integrations** — 100+ integrations, usually several in parallel, from technical setup to go-live
- **Troubleshooting** — API, wallet, game launch and configuration issues through logs (AWS CloudWatch, Grafana), browser DevTools and Postman
- **QA process** — cut integration testing from ~3 weeks to 3 days by classifying integrations by type and building a test plan for each
- **Team** — led a QA team of 2–3 engineers, mentored a junior QA who grew to senior level, built an onboarding plan (4 weeks instead of 2 months)
- **AI & automation** — led a 6-person team to 2nd place in an internal AI hackathon with my idea: an n8n Slack assistant (RAG) that answers integration questions from approved docs

## 🛠️ What I'm building here

Small, working projects around one idea: **a mock iGaming wallet API and everything you need to test, monitor and support it.**

> These are personal learning projects. The designs are my own and the data is made up: they don't show how any
> employer's or operator's system works, and contain no code, documentation or data from one.

| Project | What it shows | Status |
|---|---|---|
| [igaming-wallet-mock](https://github.com/alex-druz/igaming-wallet-mock) | Python mock of a seamless wallet API: auth, bet, win, refund, HMAC request signatures, idempotency, timeout simulation, structured JSON logs; 20 pytest tests in GitHub Actions | ✅ v1 live |
| [api-testing-postman](https://github.com/alex-druz/api-testing-postman) | Postman collection for the mock: HMAC signing in a pre-request script, chained requests, tests on every response; runs in GitHub Actions with Newman | ✅ v1 live |
| [sql-practice](https://github.com/alex-druz/sql-practice) | PostgreSQL tasks on an iGaming wallet database: joins, aggregations, `HAVING`; every query checked against its expected result in GitHub Actions. Next: balance reconciliation, duplicate transactions, window functions | ✅ v1 live |
| [playwright-tests](https://github.com/alex-druz/playwright-tests) | Playwright tests in TypeScript: 13 API tests for the wallet mock (HMAC signing, idempotency, refunds, timeouts) and 8 UI tests with Page Objects on a demo shop (login, cart, checkout totals); screenshot, video and trace on failure; all in GitHub Actions | ✅ v1 live |
| [wallet-monitoring](https://github.com/alex-druz/wallet-monitoring) | Troubleshooting the wallet through logs: the wallet and a fake game provider (timeouts, 500s, retries, a rotated secret) in Docker Compose; Grafana Alloy → Loki → a Grafana dashboard; 4 incident write-ups from real logs (symptom → LogQL query → cause → action); the same queries for AWS CloudWatch Logs Insights; CI starts the whole stack and checks the logs arrive | ✅ v1 live |
| [wallet-adapter](https://github.com/alex-druz/wallet-adapter) | An integration adapter in TypeScript: one set of wallet calls for the game, and a connector per operator translates them to that operator's amounts, error codes and signing. Done so far: money in integer cents, one set of error codes, signed requests, a full round with the first operator (balance, bet, win, refund), a timeout when the operator doesn't answer, one safe retry with the same transaction id, a refund if there is still no answer. Plus an assistant on the Claude API: put an operator's docs (PDF, HTML, text) into a folder, run one command, get a table of questions for the kick-off call; its answers are scored on docs that are broken on purpose. Next: a queue for refunds that were not confirmed, an HTTP API for the game (Fastify), a second operator, an OpenAPI spec and an onboarding checklist | 🚧 in progress |
| `n8n-workflows` | Automation around the wallet: a scheduled balance reconciliation report, alerts when timeouts grow | 📋 planned |
| `ai-qa-tools` | AI helpers with the Claude API: explain a failed round from its logs, draft test cases from the OpenAPI spec, answer integration questions from the docs (RAG) | 📋 planned |

<!-- TODO: turn each name into a link when the repo exists, update the status -->

## 🧰 Tools

**APIs & debugging**
[![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white)](https://www.postman.com)
[![Swagger](https://img.shields.io/badge/Swagger%2FOpenAPI-85EA2D?logo=swagger&logoColor=black)](https://swagger.io)
[![DevTools](https://img.shields.io/badge/Chrome_DevTools-4285F4?logo=googlechrome&logoColor=white)](https://developer.chrome.com/docs/devtools)

**Testing & CI**
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org)
[![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)](https://pytest.org)
[![Newman](https://img.shields.io/badge/Newman-FF6C37?logo=postman&logoColor=white)](https://github.com/postmanlabs/newman)
[![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)](https://playwright.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)

**Logs, monitoring & data**
[![Grafana](https://img.shields.io/badge/Grafana_%2F_Loki-F46800?logo=grafana&logoColor=white)](https://grafana.com/oss/loki/)
[![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
![Kubernetes](https://img.shields.io/badge/Kubernetes_(health_checks)-326CE5?logo=kubernetes&logoColor=white)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?logo=snowflake&logoColor=white)](https://www.snowflake.com)
[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?logo=powerbi&logoColor=black)](https://www.microsoft.com/power-platform/products/power-bi)

**Process & delivery**
[![Jira](https://img.shields.io/badge/Jira-0052CC?logo=jira&logoColor=white)](https://www.atlassian.com/software/jira)
[![Confluence](https://img.shields.io/badge/Confluence-172B4D?logo=confluence&logoColor=white)](https://www.atlassian.com/software/confluence)
[![TestRail](https://img.shields.io/badge/TestRail-65C179?logoColor=white)](https://www.testrail.com)
[![ClickUp](https://img.shields.io/badge/ClickUp-7B68EE?logo=clickup&logoColor=white)](https://clickup.com)
[![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)](https://git-scm.com)
[![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-000000?logo=intellijidea&logoColor=white)](https://www.jetbrains.com/idea/)

**AI & automation**
[![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)](https://n8n.io)
[![RAG](https://img.shields.io/badge/RAG-555555)](https://en.wikipedia.org/wiki/Retrieval-augmented_generation)
[![Claude](https://img.shields.io/badge/Claude-D97757?logo=anthropic&logoColor=white)](https://claude.ai)
[![ChatGPT](https://img.shields.io/badge/ChatGPT-412991?logo=openai&logoColor=white)](https://chatgpt.com)

## 📚 Currently learning

SQL window functions · OpenAPI · n8n · Claude API · API security (OAuth, JWT)

<!-- Move a tool from here to "Tools" when a repo shows you use it -->
