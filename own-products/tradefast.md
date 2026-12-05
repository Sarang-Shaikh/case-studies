# TradeFast: AI agents for electricians

| Item | Detail |
|---|---|
| **Type** | Own venture |
| **Domain** | Trades, AI agents, compliance |
| **Market** | NSW electricians first, other trades and states later |
| **Status** | Beta with a small cohort of electricians |
| **My role** | Co-founder and CTO |

## 1. Problem

An electrician loses hours each week to calls, quotes, compliance checks, scopes of work and bookings. NSW requires digital itemised quotes for electrical work over 1,000 dollars, which turns quoting software from a nice-to-have into a necessity.

## 2. Positioning

Everything but the actual work. Automated.

## 3. Five agents

| # | Agent | Channel | Job |
|---|---|---|---|
| 1 | Receptionist | Phone | Answers calls, captures the job |
| 2 | Messenger | WhatsApp and SMS | Follows up, gathers details and photos |
| 3 | Booking | Calendar | Schedules site visits and jobs |
| 4 | Quoting | Documents | Itemised quotes and scopes of work |
| 5 | Compliance | Rule engine | Checks against AS/NZS 3000 |

## 4. Architecture decisions

| Decision | Reason |
|---|---|
| Compliance arithmetic runs on a deterministic rule engine, not an LLM | A voltage drop or cable size must be right every time and explainable |
| LLMs extract and normalise requirements at build time only | Language in, rules out. No model in the runtime calculation path |
| Quote, scope and compliance generation on a self-hosted model | Near-zero marginal cost per document |
| Only voice stays metered | Keeps unit economics predictable |
| New work and retrofit work are quoted differently | New work has a clean scope. Retrofit carries cascade risk, so it gets a range |

## 5. Rules implemented in the engine

| Area | Standard reference |
|---|---|
| Maximum demand | AS/NZS 3000 Tables C1, C5 |
| Voltage drop | Table C8 |
| Cable sizing | Table C6 |
| RCD rules, wet-area zoning, isolators, main switch, pre-energisation tests | AS/NZS 3000:2018 |

## 6. Pricing design

Prepaid packages in units a tradesperson recognises: voice minutes, WhatsApp conversations, quotes, scopes of work and compliance checks. 2 tiers, with contribution margin modelled per tier.

## 7. What is live and what is not

| Capability | State |
|---|---|
| Call handling, messaging, booking, quoting | In beta |
| Lead management with AI quoting agent | In build and test |
| Compliance automation | In discovery and development |
| Certificate of compliance automation and lodgement | In development |

## 8. Related

- [Agent eval](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/evals/agent-eval.md)
- Same principle in a different domain: [PropIQ](propiq.md)
