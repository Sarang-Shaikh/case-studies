# Systems modernisation for a fuel and EV charging retailer

> Client details are anonymised.

| Item | Detail |
|---|---|
| **Type** | Client engagement, long-running programme |
| **Client** | European fuel, electricity and EV charging company, about 60 stations |
| **Programme** | Development vendor exit, ERP transition, self-service ordering platform |
| **My role** | PM and BA consultant, engagement lead |

## 1. Problem

The client depended on 1 development vendor for its customer-facing digital estate and on a legacy ERP. It wanted to exit the vendor, move to a modern ERP and add self-service food ordering at forecourt kiosks, without stopping daily trading.

## 2. Three threads

| Thread | Goal | State |
|---|---|---|
| Vendor exit | Take ownership of code, infrastructure and knowledge | Transition documentation substantially complete |
| ERP transition | Move from the legacy ERP to Microsoft Dynamics 365 Business Central | Domain decoupling approach agreed |
| Self-service ordering | Procure and integrate a kiosk ordering platform | Three-party technical alignment in progress |

## 3. Scale of the analysis

| Item | Count |
|---|---|
| Backend services analysed (Java Spring Boot) | 5 |
| Frontends analysed (React, React Native) | 4 |
| AWS accounts audited | 6 |
| OpenAPI specification files consolidated | 7 |
| API operations documented | 218 across 7 interfaces |
| Ordering vendors evaluated | 5 |
| Infrastructure stacks with hardcoded addresses | 4 |

## 4. Key decisions

| Decision | Reason |
|---|---|
| ERP stays a passive system of record | Keeps integrations stable through the migration |
| All integrations go through 1 middleware layer | 1 contract to manage instead of many |
| Evaluate vendors against architectural constraints first | A good demo that breaks the architecture is a no |
| Keep an ownership map with a confidence rating per artefact | Signing keys, images, registries and hardcoded addresses were held by the exiting vendor |
| Decouple by domain: fuel retail first, then electricity, charging and loyalty | Smaller cutovers, clearer ownership |
| Write a plain-language summary for each party | Sponsor, IT lead and 2 vendors needed the same facts at different depth |

## 5. Commercial findings on a vendor estimate

| Finding | Why it mattered |
|---|---|
| Most of the reduction in hours came from testing | Risk had moved, not disappeared |
| The recurring per-station licence was the significant figure | It outweighs build cost over time |
| Per access point was undefined | The licence count could double |
| 6 capability areas, including customer identification, were absent | Silence in an estimate is not inclusion |

## 6. Deliverables

- Vendor transition plan, questions and concerns log, ownership map
- Codebase and infrastructure analysis
- Legacy ERP API surface documentation
- RFP and vendor evaluations for the ordering platform
- Full API reference, solution data model and interface contract
- Three-party alignment pack with diagrams
- CSV test and UAT plans
- Scope of work for a mandatory regulatory API migration, 7 workstreams
- AI transformation vision for leadership

## 7. What I would reuse

- [Vendor evaluation scorecard](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/vendor-evaluation-scorecard.md): constraints, commercial traps and exit readiness came from this work
- [API and data mapping](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/api-data-mapping.md)
