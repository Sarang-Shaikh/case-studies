# Treatly: WhatsApp-native AI loyalty and real-time offers

| Item | Detail |
|---|---|
| **Type** | Own venture |
| **Domain** | Loyalty, offers, conversational commerce |
| **Channel** | WhatsApp |
| **Status** | Alpha merchant feedback shaped phase 1 |
| **My role** | Product strategy, positioning and sequencing |

## 1. Problem

Small merchants want repeat visits but will not run an app, and their customers will not download one. Loyalty platforms that need a point-of-sale integration are slow to roll out and stall on onboarding.

## 2. Product in one line

Loyalty and timely offers delivered inside WhatsApp, with the merchant bringing their own customers into the channel.

## 3. Strategic principles

| Principle | Meaning |
|---|---|
| The merchant is the channel | Onboarding a merchant brings their existing customers with them. Consumer acquisition is a by-product of merchant acquisition, which solves the two-sided cold start |
| The channel is the moat | Agentic features such as lapse detection and predictive offers only work for whoever has already solved the channel |
| No point-of-sale integration early | Receipt OCR in the loyalty flow, merchant self-report and weather and time-of-day signals are enough for phases 1 and 2 |

## 4. Alpha feedback to phase 1 scope

Each friction point from alpha merchants maps to 1 fix.

| # | Friction found | Phase 1 fix |
|---|---|---|
| 1 | The WhatsApp channel could only be shared with a physical flyer | Digital sharing: link and QR for social, email and web |
| 2 | Customers lost redemption codes in chat history | Codes retrievable on request at any time |
| 3 | Onboarding was too complex | Shorter merchant onboarding |

## 5. Signals without a point of sale

| Signal | Source | Use |
|---|---|---|
| Purchase | Receipt photo, read by OCR | Earn and visit frequency |
| Quiet periods | Merchant self-report | When to send an offer |
| Weather | Public API | Offer relevance |
| Time of day | Clock | Offer timing |
| Lapse | Days since last receipt | Win-back trigger |

## 6. Key decisions

| Decision | Reason |
|---|---|
| WhatsApp first, no app | Lowest friction for merchant and customer |
| Sequence: channel, then loyalty, then agentic offers | Each layer needs the one before it |
| Fix alpha friction before adding features | Adoption problems were about sharing and onboarding, not missing features |

## 7. Related

- [WhatsApp Business Platform requirements guide](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/guides/whatsapp-business-platform-requirements.md): opt-in, templates and re-sendable codes
