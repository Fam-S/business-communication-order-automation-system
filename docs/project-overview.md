# Project Overview

## Purpose

The Business Communication & Order Automation System is an n8n automation project intended to coordinate business communication, customer interactions, and order-document generation.

The current repository contains an email-marketing workflow in development. The other two system components are documented as planned scope only.

## Current implementation

The implemented workflow is an inactive n8n export named `GlowCare - Email Marketing Automation`. It integrates Google Sheets, an OpenRouter chat model through n8n LangChain nodes, and Brevo transactional email.

The workflow uses campaign and customer data to identify an eligible audience, gathers supporting product and promotion information, generates localized email content, validates that content, sends the message, and records the result.

## Demo context

GlowCare Cosmetics is a fictional cosmetics business used to demonstrate the design. Its demo data covers customers, products, countries, prices, shipping fees, promotions, campaigns, generated content, and recipients. The demo context should not be interpreted as the complete product scope.

## Scope boundaries

Implemented or evidenced in the supplied files:

- Email campaign orchestration in n8n.
- Country-aware campaign targeting.
- Customer eligibility filtering.
- LLM-assisted localized content generation.
- Content and recipient persistence in Google Sheets.
- Brevo email delivery and outcome logging.

Not implemented in the supplied files:

- WhatsApp inbound messaging or chatbot workflow.
- Order-stage conversation management.
- Purchase-order document generation.
- Production deployment or monitoring configuration.
