# RAG bot: deploying an AI agent to a client's own infrastructure

> Client details are anonymised.

| Item | Detail |
|---|---|
| **Type** | Client engagement |
| **Product** | Retrieval-augmented generation (RAG) bot |
| **Deployment** | On the client's premises |
| **Platform tools** | Kubernetes, Argo CD, Grafana |
| **My role** | Business Analyst, working with the platform team |

## 1. Problem

The client wanted an AI agent that answers from its own documents, running inside its own environment and not on a shared cloud service.

## 2. My role

- Bridge between the client and the platform team
- Translate client needs into deployment and operating requirements
- Learn the platform stack well enough to ask the right questions and explain it back to the client

## 3. The stack in plain language

| Tool | What it does here |
|---|---|
| Kubernetes | Runs the bot's services and keeps them running |
| Argo CD | Deploys changes from Git to the cluster, so what is running matches what was approved |
| Grafana | Dashboards that show whether the bot is healthy |

## 4. Requirements an on-premises AI agent adds

| Area | Question the BA has to get answered |
|---|---|
| Data | Which documents are in scope, who owns them, how often do they change |
| Access | Who may ask what, and does the bot respect existing document permissions |
| Quality | What is a correct answer, and who judges it |
| Operations | Who is on call, what is monitored, what is the upgrade path |
| Change | How does a prompt, model or document change get approved and released |

## 5. What I would reuse

- The [LLM feature PRD](https://github.com/Sarang-Shaikh/ai-product-playbook/blob/main/templates/llm-feature-prd.md) and [eval plan](https://github.com/Sarang-Shaikh/ai-product-playbook/blob/main/templates/eval-plan.md) cover the data, quality and change questions above
- A BA on an AI deployment needs working knowledge of the platform, not only the model
