# System Architecture

## Current logical architecture

```mermaid
flowchart LR
    A[Google Sheets campaign trigger] --> B[Campaign and audience checks]
    B --> C[Customer eligibility filtering]
    C --> D[Business data retrieval]
    D --> E[LLM content generation]
    E --> F[Structured content validation]
    F --> G[Save campaign content]
    F --> H[Prepare and save recipients]
    H --> I[Brevo transactional email]
    I --> J[Sent or failed logging]
    J --> K[Campaign status update]
```

## Components

### Google Sheets

Google Sheets is used as the workflow trigger and as the source and destination for campaign, customer, product, promotion, country, content, recipient, and status data.

### n8n

n8n orchestrates the workflow, branches on eligibility and validation outcomes, iterates through target items, runs JavaScript transformations, and coordinates the integrations.

### LLM layer

The workflow uses an OpenRouter chat-model node connected to an n8n LLM chain and structured output parser. The generated content is then passed through code and conditional nodes before delivery.

### Brevo

The workflow uses a Brevo transactional-email node to deliver the prepared message and branches into sent or failed logging paths.

## Data flow

1. A campaign event is read from Google Sheets.
2. The workflow checks campaign and audience conditions.
3. Customer records are filtered for the target audience and eligibility.
4. Supporting business data is loaded for the campaign context.
5. The LLM generates structured localized content.
6. The workflow validates and stores the content.
7. Recipient records are prepared and stored.
8. Brevo attempts delivery.
9. The execution records the delivery result and updates campaign status.

## Planned architecture extensions

WhatsApp and purchase-order components are not present in the supplied exports. When implemented, they should be added as separate workflows with explicit interfaces, validation rules, consent controls, and documented data handoffs.
