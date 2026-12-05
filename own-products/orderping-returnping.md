# OrderPing and ReturnPing: post-purchase automation on WhatsApp

| Item | Detail |
|---|---|
| **Type** | Own product |
| **Domain** | E-commerce, D2C, conversational automation |
| **Channel** | WhatsApp |
| **Integrations** | Shopify, Shippit |
| **Status** | Active development |
| **My role** | Product Manager and Business Analyst |

## 1. Problem

Where is my order is one of the most repetitive questions a D2C brand receives. Each one costs support time, and the answer already exists in the store and carrier systems. Returns and refunds follow the same pattern: high volume, rule-based, slow by hand.

## 2. Products

| Product | Job | Trigger |
|---|---|---|
| OrderPing | Answers order status questions and sends proactive updates | Order and shipment events |
| ReturnPing | Automates returns and refunds | Customer return request |

## 3. How it works

| # | Step |
|---|---|
| 1 | Shopify raises an order or fulfilment event |
| 2 | Shippit supplies carrier tracking status |
| 3 | The service matches the event to a message rule |
| 4 | The customer gets the update or the answer on WhatsApp |

## 4. Key decisions

| Decision | Reason |
|---|---|
| WhatsApp as the channel | Customers already read it. No app to install, no portal to log into |
| Proactive updates first, question answering second | An update sent is a question not asked |
| Exact data from deterministic calls, language from the model | A tracking date must never be invented |
| Start with Shopify and 1 shipping platform | A narrow, well-documented integration surface |
| Returns as a separate product | Different trigger, different rules, different buyer conversation |

## 5. My contribution

- Defined scope, user journeys and message rules for both products
- Wrote the developer handoff document: full technical blueprint plus an API testing guide
- Set a developer up on Shopify and Shippit, building from the handoff document
- Built a Claude Code plugin for OrderPing to speed up development work
- Used both products as the worked use cases for a data engineering learning program covering Python, Pandas, BigQuery, dbt, Kafka and Airflow

## 6. Deliverables

- Developer handoff document: blueprint and API testing guide
- Message rules by event
- Claude Code plugin for OrderPing

## 7. Related

- [WhatsApp order status blueprint](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/automation/n8n-whatsapp-order-status.md)
- [WhatsApp Business Platform requirements guide](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/guides/whatsapp-business-platform-requirements.md)
- Client-side view of the same problem: [unified order visibility](../client-work/order-visibility-wismo.md)
