# Business Communication & Order Automation System

An n8n-based automation project for business communication, customer interaction, and purchase-order processing.

The current implementation focuses on country-aware email marketing automation for the fictional demo business GlowCare Cosmetics. WhatsApp customer interaction and automated purchase-order generation are planned components and are not implemented in the current repository.

## Business problem

Business teams often manage customer data, campaign content, localized pricing, promotions, consent checks, and delivery reporting across disconnected tools. This creates manual work and increases the risk of sending inaccurate offers or contacting customers without the required consent.

## Project objectives

- Automate the preparation and delivery of country-based marketing campaigns.
- Use customer status and email-marketing consent as eligibility controls.
- Generate localized campaign content from approved business data.
- Validate generated content against product, promotion, and country data before sending.
- Record campaign content, recipients, delivery results, and failures for traceability.
- Establish a foundation for future WhatsApp ordering and purchase-order workflows.

## System components

| Component | Status | Scope |
| --- | --- | --- |
| Email Marketing Automation | In development | Implemented n8n workflow for campaign targeting, localized content generation, validation, sending, and logging. |
| WhatsApp Customer Interaction | Planned | Future chatbot and customer/order information collection workflow. |
| Automated Purchase Order Generation | Planned | Future structured PO generation based on collected order information. |

## Implemented email workflow

The available n8n export is an inactive workflow named `GlowCare - Email Marketing Automation`. Its visible flow contains:

1. A Google Sheets trigger for campaign processing.
2. Campaign checks and item iteration.
3. Customer filtering using campaign targeting, active status, customer type, and email consent data.
4. Retrieval of product, campaign, promotion, and country data from Google Sheets.
5. An OpenRouter chat model, LLM chain, and structured output parser for localized email content.
6. Code-based preparation and validation steps.
7. Storage of campaign content and recipient records in Google Sheets.
8. Transactional email delivery through Brevo.
9. Separate success and failure logging, followed by campaign status updates.

The export references external credentials and a Google Sheet. Those connection-specific values are removed from the repository copy. Configure your own credentials and data source during setup.

## Workflow visuals

The repository includes a visual overview of the n8n workflow and an example of the generated marketing email.

![Email Marketing Automation Workflow](docs/images/email-marketing-workflow-overview.png)

![Generated Marketing Email Example](docs/images/email-example.jpeg)

## Technologies and tools

- n8n
- Google Sheets
- OpenRouter-compatible chat model through the n8n LangChain nodes
- Brevo transactional email
- JavaScript code nodes in n8n
- Microsoft Excel workbook for the local demo data model

## Demo business scenario

GlowCare Cosmetics is a fictional scenario used to demonstrate the automation. The workbook models customers, products, country-specific pricing and shipping, promotions, campaigns, campaign targets, generated content, and recipients across Egypt, Saudi Arabia, and the UAE.

GlowCare is a demo context, not the name or full scope of the project.

## Project structure

```text
.
├── README.md
├── .gitignore
├── docs/
│   ├── images/
│   │   ├── email-marketing-workflow-overview.png
│   │   └── email-example.jpeg
│   ├── project-overview.md
│   ├── business-requirements.md
│   ├── system-architecture.md
│   └── setup-guide.md
├── workflows/
│   ├── email-marketing/
│   │   ├── README.md
│   │   └── GlowCare-Email-Marketing-Automation.sanitized.json
│   ├── whatsapp-automation/
│   │   └── README.md
│   └── purchase-order/
│       └── README.md
└── data/
    └── README.md
```

The original local export and workbook are intentionally retained at the repository root but ignored by Git. They are not modified by the repository preparation work.

## Setup

See [docs/setup-guide.md](docs/setup-guide.md) for the complete setup process.

At a high level:

1. Install or open an n8n instance compatible with the workflow nodes.
2. Import the sanitized email-marketing workflow.
3. Create your own Google Sheets, OpenRouter, and Brevo credentials in n8n.
4. Configure the workflow to use a controlled, non-sensitive data source.
5. Test with a small audience and verify generated content before enabling delivery.

## Future improvements

- Complete the email-marketing workflow and add operational monitoring.
- Add a WhatsApp conversation workflow with explicit state handling and consent controls.
- Generate structured purchase-order documents from validated order information.
- Add automated tests for eligibility, localization, pricing, promotion, and validation logic.
- Add deployment notes, environment configuration, and execution observability.
- Replace demo data with approved business data governed by privacy and retention policies.

## Status and scope note

This repository documents only the workflow export and data model found in the supplied project files. It does not claim that the planned WhatsApp or purchase-order components are implemented.
