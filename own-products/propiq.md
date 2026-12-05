# PropIQ: AI property investment intelligence on WhatsApp

| Item | Detail |
|---|---|
| **Type** | Own product |
| **Domain** | Proptech, personal finance, conversational AI |
| **Channel** | WhatsApp |
| **Status** | Architecture defined, go-to-market in planning |
| **My role** | Product Manager and Business Analyst |

## 1. Problem

Generic property tools return the same data to every user. An investor still has to work out what a property means for their own cash flow, tax position and borrowing capacity. That gap is filled by guesswork or by paid advice.

## 2. Product in one line

An investor answers 6 financial questions once. From then on, every property they ask about on WhatsApp comes back with numbers specific to their own position.

## 3. Architecture principle

**Deterministic before probabilistic.**

| Layer | Does | Technology | Tested with |
|---|---|---|---|
| Calculation | Cash flow, tax benefit, deposit gap, affordability | Deterministic Python | Exact expected values |
| Data | Property facts | Primary data aggregator plus tiered free sources | Source checks |
| Narrative | Explains the numbers in plain language | LLM | Evals: groundedness, golden set, guardrails |

The LLM writes narrative only. It never produces a number.

## 4. Key decisions

| Decision | Reason |
|---|---|
| 6 onboarding inputs drive every calculation | Personalisation is the differentiator. Small enough to finish in chat |
| Numbers from code, words from the model | Keeps the regulated surface fully auditable |
| Choose the retrieval mechanism by the nature of the fact | Not everything belongs in RAG |
| WhatsApp delivery | Meets investors where they already talk to agents and brokers |
| Position as intelligence that supports professional relationships | Complements mortgage brokers and buyer's agents |

## 5. Requirements approach

| Layer | Requirement style |
|---|---|
| Calculation | Functional: exact inputs, formulas, expected outputs |
| Narrative | Behavioural: eval thresholds, golden datasets, groundedness checks, guardrails |

## 6. Deliverables

- Investor brief
- Advisory board brief
- Team PRD
- Business case

## 7. Risks

| Risk | Position |
|---|---|
| Financial advice regulation in Australia | Flagged. Needs formal legal guidance before launch |
| Data cost and coverage | Primary aggregator plus free tiers to control cost per query |
| LLM hallucination | Removed from the numeric path by design |

## 8. Related

- [Acceptance criteria for AI](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/evals/acceptance-criteria-for-ai.md)
- [RAG eval](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/evals/rag-eval.md), section 6: RAG vs live integration
