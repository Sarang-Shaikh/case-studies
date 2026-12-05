# Search performance: breaking a client and developer deadlock

> Client details are anonymised.

| Item | Detail |
|---|---|
| **Type** | Client engagement |
| **Client** | UK trade supplies platform (electrical, plumbing, HVAC) |
| **Stack involved** | OpenSearch, real-time supplier Stock APIs |
| **Deliverables** | Interactive HTML workbook, CSV, communication framework |
| **My role** | Senior Business Analyst |

## 1. Problem

The client said search was slow. The developers said the platform was performing as built. Neither side had a shared view of where the time went, so the conversation was stuck.

## 2. Diagnosis

A search request passes through 2 stages.

| # | Stage | Owner |
|---|---|---|
| 1 | OpenSearch finds matching products | Platform |
| 2 | Supplier Stock APIs return live stock for those products | Suppliers |

**Finding:** the Stock API layer was the dominant source of latency, and it sits outside the platform's direct control.

## 3. Approach

| Step | Output |
|---|---|
| Map the request end to end | Latency pipeline, stage by stage |
| Label each stage by who controls it | Control matrix |
| Turn the uncontrolled stages into asks | Supplier-facing optimisation requests |
| Package it for both audiences | Interactive HTML workbook plus CSV |

## 4. Key decisions

| Decision | Reason |
|---|---|
| Reframe from is it slow to where does the time go | Both sides could agree on a measurement even when they disagreed on blame |
| Separate control from performance | The platform could be working as built and the user could still be waiting |
| Write requests for suppliers, not complaints | A specific ask is easier to act on than a general report of slowness |
| Deliver a workbook, not a slide deck | The client and the developers could explore the same data themselves |

## 5. Deliverables

- Latency pipeline
- Control matrix
- Supplier-facing optimisation requests
- Interactive HTML workbook and CSV
- Communication framework for client and developer conversations

## 6. What I would reuse

- The [latency control matrix template](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/latency-control-matrix.md) came out of this work
- Agree the measurement before discussing the fix
