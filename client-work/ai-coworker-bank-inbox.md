# AI co-workers for a bank: from shared inbox to traceable requirements

> Client details are anonymised.

| Item | Detail |
|---|---|
| **Type** | Client engagement |
| **Client** | A bank, through an enterprise AI firm building AI co-workers for regulated industries |
| **Scope** | Discovery, design, requirements and delivery artefacts across several AI use cases |
| **Lead use case** | Email-classifier-driven workflow automation for a shared operations inbox |
| **My role** | Business Analyst |

## 1. Problem

An operations team works a shared inbox by hand: read, classify, look up the customer, find documents, draft a reply. The bank wanted an AI co-worker to do the preparation, with people keeping the decision.

## 2. Use cases worked on

| # | Use case | Pattern |
|---|---|---|
| 1 | Risk assistant in a chat tool | Event capture, policy queries, escalation, reporting |
| 2 | Account switching inbox | Email classification and workflow automation |
| 3 | Trade finance onboarding | Sub-process assistance with a client lifecycle system |
| 4 | Deceased estates | Case management support and letter generation |
| 5 | Fraud triage | Customer-reported fraud only |
| 6 | Customer due diligence | Case report preparation, quality checked |
| 7 | Home lending quality assurance | 100% checks replacing human sampling |

## 3. Artefacts for the lead use case

| Artefact | Size |
|---|---|
| Stage 1 user stories | 19 across 6 epics |
| Functional requirements | 63 |
| Non-functional requirements | 15 |
| UAT scenarios workbook | 71 checks across 5 sheets |
| Story map | 77 developer stories mapped to the delivery board |
| API contracts | 2 (document management, customer relationship system) |
| Workshop question log | Each question ANSWERED, PARTIAL or OPEN |

## 4. Technical context

| Area | Detail |
|---|---|
| Models | Migration from one model provider to AWS Bedrock |
| Mail and documents | Microsoft Graph API for mailbox and document library |
| Deployment | Argo CD into Kubernetes |
| Gate before go-live | Client UAT and security sign-off |

## 5. Key decisions and constraints

| Decision | Reason |
|---|---|
| Human review gate in stage 1: every output is signed off by a person before any action | Regulated process. Trust is earned with evidence |
| Tag every statement confirmed, inferred or to be confirmed | An inference built as a rule is the most expensive defect |
| Distinguish verbal from written confirmation | System-of-record claims need a document |
| Mark a suspected source-document error do not build as written | Never silently correct a rule |
| Strict write-back limits per system | The co-worker observes and drafts. It does not decide or contact customers |
| Treat indirect prompt injection as the primary security risk | The system reads emails written by anyone |
| Design RAG and live integration as separate data planes | Policy knowledge and operational data need different mechanisms |

## 6. Top blocker and how it was handled

Deriving the customer identifier from an inbound email gated 3 integrations at once: document ingest, document search and customer record lookup. It was logged as 1 blocking question with an owner, so 3 teams were not each chasing it.

## 7. What I would reuse

- [Traceability conventions](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/traceability-conventions.md)
- [Workshop question log](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/workshop-question-log.md)
- [Acceptance criteria for AI](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/evals/acceptance-criteria-for-ai.md)
- [Red team checklist](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/evals/red-team-checklist.md), group 2
