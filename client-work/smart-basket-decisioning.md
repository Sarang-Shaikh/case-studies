# Smart Basket Decisioning Engine: supplier recommendation spec

> Client details are anonymised.

| Item | Detail |
|---|---|
| **Type** | Client engagement |
| **Client** | UK trade supplies platform (electrical, plumbing, HVAC) |
| **Users** | Trade engineers ordering parts |
| **Deliverable** | Two-phase business specification |
| **My role** | Senior Business Analyst |

## 1. Problem

A trade engineer builds a basket of parts that several suppliers can fulfil. Each supplier has different prices, stock and fulfilment options. Choosing by hand is slow and rarely gives the lowest total cost.

## 2. Solution

A decisioning engine that ranks suppliers for the whole basket by total cost, across 2 fulfilment modes.

| Mode | What is compared |
|---|---|
| Delivery | Basket cost plus delivery cost |
| Collection | Basket cost plus the cost of the engineer travelling to collect |

## 3. Phasing

| Phase | Scope | New dependency |
|---|---|---|
| 1 | Rank suppliers by cost across delivery and collection using data the platform already holds | None |
| 2 | Add calculated travel cost for collection | Google Maps API |

Phase 1 ships value without waiting on a new integration. Phase 2 sharpens the collection comparison.

## 4. Key decisions

| Decision | Reason |
|---|---|
| Rank the basket, not the line item | The engineer pays the basket total. Cheapest per item can lose once delivery or travel is added |
| Compare delivery and collection side by side | The cheapest supplier changes with the fulfilment mode |
| Keep the spec at business level | The document states what the engine must decide. How it is built stays with the development team |
| Two phases | The travel cost calculation depends on an external API, so it should not block the first release |

## 5. Deliverables

- Two-phase business specification
- Ranking rules for delivery and collection
- Phase 2 definition for travel cost using the Google Maps API

## 6. What I would reuse

- The [requirements spec template](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/requirements-spec.md) came out of this work
- Phase by dependency, not by feature size
