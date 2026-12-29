# Business Requirements

## Business problem

Campaign operators need to coordinate audience selection, consent, localized content, pricing, promotions, delivery, and reporting. Manual coordination across spreadsheets, AI tools, and email providers can lead to inconsistent offers, incorrect country-specific values, or incomplete delivery records.

## Objectives

1. Select campaign recipients from controlled customer data.
2. Respect customer status and email-marketing consent.
3. Support country-based targeting and localized campaign content.
4. Ground generated content in approved campaign, product, promotion, and country data.
5. Validate generated content before delivery.
6. Persist campaign content, recipient decisions, and delivery outcomes.
7. Create an extensible foundation for future WhatsApp ordering and PO generation.

## Functional requirements evidenced by the current workflow

| Requirement | Evidence in supplied files |
| --- | --- |
| Campaign-triggered processing | Google Sheets trigger and campaign status nodes |
| Customer filtering | Filter/IF nodes and customer data retrieval |
| Product and promotion lookup | Google Sheets nodes for product, campaign, promotion, and country data |
| AI content generation | OpenRouter chat model, LLM chain, and structured output parser |
| Content preparation and validation | JavaScript/code nodes and validation branch |
| Recipient persistence | Google Sheets recipient-save node |
| Email delivery | Brevo transactional email node |
| Outcome tracking | Separate sent and failed Google Sheets nodes |

## Data domains in the demo workbook

- Customers
- Products
- Countries
- Promotions
- Campaigns
- Campaign targets
- Campaign content
- Campaign recipients

## Non-functional considerations

- Credentials must be stored in n8n credential management, never in exported files or Git.
- Personal customer data must not be committed to the repository.
- Generated content should be validated before it reaches an external recipient.
- Workflow executions should be observable through persisted status and error fields.
- The system should support controlled testing before production activation.

## Planned requirements

The following are future requirements, not current capabilities:

- Receive WhatsApp messages and maintain conversation state.
- Collect and validate the required customer and order fields.
- Detect the point at which an order is ready for processing.
- Generate a structured purchase-order document from validated order data.
