# Setup Guide

## Prerequisites

- An n8n instance compatible with the nodes used by the export.
- Google Sheets access for the workflow data source.
- An OpenRouter API credential, or a compatible configured model connection supported by the n8n node.
- A Brevo transactional email credential and an approved sender.
- A test audience and non-sensitive test data.

## Import the workflow

1. Open the n8n editor.
2. Import `workflows/email-marketing/GlowCare-Email-Marketing-Automation.sanitized.json`.
3. Review every node that references Google Sheets, the LLM provider, or Brevo.
4. Create or select your own n8n credentials for each integration.
5. Replace the placeholder Google Sheet references with a controlled sheet owned by your team.
6. Confirm that the sheet columns match the data domains described in [business-requirements.md](business-requirements.md).

## Configure credentials safely

Use n8n's credential store. Do not place API keys, OAuth tokens, passwords, or personal sender information in JSON exports, documentation, or Git history.

The repository workflow copy has connection-specific credential objects and local identifiers removed. It must be configured before it can run.

## Prepare test data

Use synthetic or approved test records. At minimum, verify:

- customer status and email-marketing consent;
- target country and customer type;
- product and country-specific price data;
- promotion thresholds, discount values, shipping rules, and dates;
- campaign status and target records.

Do not commit the supplied local workbook or any spreadsheet containing personal customer data. The workbook is retained locally as an original working file and is ignored by Git.

## Test before activation

1. Run the workflow with one or two synthetic recipients.
2. Inspect the generated content and validation result.
3. Confirm that the price, discount, promotion, country, language, and call to action match the source data.
4. Confirm that recipient consent and eligibility are recorded correctly.
5. Verify both the successful-send and failed-send branches.
6. Review Google Sheets logging and campaign status updates.
7. Activate the workflow only after the test results are acceptable.

## Troubleshooting checklist

- Reconnect credentials if n8n reports missing authentication.
- Verify that the Google Sheet ID, sheet names, and columns match the configured nodes.
- Check that the selected model is available to the OpenRouter credential.
- Confirm that the Brevo sender is approved and that the recipient is suitable for testing.
- Inspect the failed-send and validation branches for execution details.
