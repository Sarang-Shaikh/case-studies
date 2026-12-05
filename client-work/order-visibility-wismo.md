# Unified order visibility: cutting where-is-my-order contacts

> Client details are anonymised.

| Item | Detail |
|---|---|
| **Type** | Client engagement |
| **Client** | Australian furniture and homewares retailer |
| **Problem** | Where is my order (WISMO) contact volume |
| **Solution** | Unified order-visibility API and data model across 6+ systems |
| **My role** | Project lead, product and business analysis |

## 1. Problem in numbers

| Measure | Value |
|---|---|
| Unique customer contact ratio | 73% |
| Industry benchmark | 5 to 10% |
| Share of orders with a lead time of 2+ months | 23% |
| Share of WISMO contacts those orders generate | 54% |
| Systems holding part of the order story | 6+ |
| Fulfilment pathways in scope | 4 |

## 2. Diagnosis

| Finding | Implication |
|---|---|
| 3 different service models run under 1 brand | The problem is expectation, not only technology |
| Made-to-order items sit in an 8 to 12 week manufacturing gap with generic updates every 2 to 4 weeks | The highest-impact segment needs its own communication plan |
| 98% of SMS automation works. The other 2% plus peak-period failures drive most contact | Fix the tail, not the average |
| No shipping visibility for first-party orders | Staff and customers check several systems |
| Port and warehouse arrival data lives in manual spreadsheets | Milestones exist but cannot be shown |
| Daily sync delays, 24-hour SMS link expiry, hidden order holds | Frustration comes from stale and invisible states |

Key distinction: a customer who cannot find information needs a different fix from a customer whose order is late. The two were being counted as 1 problem.

## 3. Solution

A central reconciliation data store with 1 API in front of it.

| Endpoint group | Count | Purpose |
|---|---|---|
| Customer-facing | 7 | Order retrieval and tracking |
| Webhook management | 2 | Push status changes to consumers |
| Analytics | 2 | Contact drivers and order ageing |
| Admin | 2 | Operations and support |
| **Total** | **13** | 1 API for every consumer |

Fulfilment pathways covered: warehouse to customer delivery, warehouse to customer pickup, warehouse to store to customer, store direct to customer.

## 4. Key decisions

| Decision | Reason |
|---|---|
| Australia in phase 1, New Zealand in phase 2 | 7 critical unknowns in the second market, including third-party order support |
| 1 normalised status vocabulary across all systems | Customers and staff should read the same words |
| Treat made-to-order as its own journey | 23% of orders, 54% of contacts |
| Build the API first, consumers second | Portal, helpdesk widget, chatbot and dashboards can all reuse it |
| Separate information gaps from broken promises in reporting | They need different owners and fixes |

## 5. Target

| Measure | Target |
|---|---|
| WISMO contacts | 30% reduction |
| Order visibility | 1 view across all pathways |

## 6. Deliverables

- Problem analysis with contact drivers by order type
- Unified data model and status mapping
- API design: 13 endpoints in 4 groups
- Phased rollout plan
- Roadmap for consumers of the API: customer portal, helpdesk widget, chatbot, internal dashboards

## 7. What I would reuse

- [Data dictionary template](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/data-dictionary.md): the normalised status table came from this work
- Segment the contact data before designing anything. The average hid the 23% that mattered
