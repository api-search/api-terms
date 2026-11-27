---
api_specs:
- filename: mamo-business-details-api-openapi.yml
  format: yaml
  label: Mamo Business Details API
  slug: mamo-business-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-business-details-api-openapi.yml
- filename: mamo-cards-api-openapi.yml
  format: yaml
  label: Mamo Cards API
  slug: mamo-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-cards-api-openapi.yml
- filename: mamo-expenses-api-openapi.yml
  format: yaml
  label: Mamo Expenses API
  slug: mamo-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-expenses-api-openapi.yml
- filename: mamo-getting-started-api-openapi.yml
  format: yaml
  label: Mamo Getting Started API
  slug: mamo-getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-getting-started-api-openapi.yml
- filename: mamo-invoices-api-openapi.yml
  format: yaml
  label: Mamo Invoices API
  slug: mamo-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-invoices-api-openapi.yml
- filename: mamo-payment-links-api-openapi.yml
  format: yaml
  label: Mamo Payment Links API
  slug: mamo-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-payment-links-api-openapi.yml
- filename: mamo-payouts-api-openapi.yml
  format: yaml
  label: Mamo Payouts API
  slug: mamo-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-payouts-api-openapi.yml
- filename: mamo-receipts-api-openapi.yml
  format: yaml
  label: Mamo Receipts API
  slug: mamo-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-receipts-api-openapi.yml
- filename: mamo-recipients-api-openapi.yml
  format: yaml
  label: Mamo Recipients API
  slug: mamo-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-recipients-api-openapi.yml
- filename: mamo-subscriptions-api-openapi.yml
  format: yaml
  label: Mamo Subscriptions API
  slug: mamo-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-subscriptions-api-openapi.yml
- filename: mamo-transactions-api-openapi.yml
  format: yaml
  label: Mamo Transactions API
  slug: mamo-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-transactions-api-openapi.yml
- filename: mamo-webhooks-api-openapi.yml
  format: yaml
  label: Mamo Webhooks API
  slug: mamo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mamo/openapi/mamo-webhooks-api-openapi.yml
claim_count: 7
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: (14) days
    text: you will always get at least (14) days’ notice, unless the change is required due to changes in Applicable Law which take effect sooner.
  effective_date: Updated on September 25, 2026
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: Mamo’s liability is limited to this refund, and we are not responsible for any additional losses.
  permitted_use:
  - summary: Payment Link for customer transactions
    text: The Business may use the Payment Link to enable Customers to conclude Transactions and to enable Mamo to receive Purchase Amounts into the Holding Account.
  prohibited_use:
  - summary: No acting as payment intermediary
    text: 'the Business must not, in connection with the Services: a) act as, perform the functions of, or hold itself out as a payment facilitator, payment aggregator, payment service provider or other payment intermediary'
  - summary: Payment Link only for genuine transactions
    text: The Business must not use the Payment Link for any purpose other than to enable genuine Transactions requested by Customers from the Business.
  rate_or_usage_limits_referenced:
    text: Individual transactions, as well as daily and weekly usage, are subject to various limits based on the limits you impose.
  redistribution:
    stance: prohibited
    text: c) resell, sublicense, white-label or otherwise make the Services available to any third party.
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Mamo
provenance_date: '2026-11-10'
provider_name: Mamo
provider_slug: mamo
slug: mamo-terms-of-service
source_date: '2026-11-10'
source_filename: mamo-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.mamopay.com/legal/terms-business
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Mamo\naid: mamo\nurl: https://www.mamopay.com/legal/terms-business\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: Updated on September 25, 2026\npermitted_use:\n- summary: Payment Link for customer transactions\n  text: The Business may use the Payment Link to enable Customers to conclude Transactions and to enable Mamo to\n    receive Purchase Amounts into the Holding Account.\nprohibited_use:\n- summary: No acting as payment intermediary\n  text: 'the Business must not, in connection with the Services: a) act as, perform the functions of, or hold itself\n    out as a payment facilitator,\
  \ payment aggregator, payment service provider or other payment intermediary'\n- summary: Payment Link only for genuine transactions\n  text: The Business must not use the Payment Link for any purpose other than to enable genuine Transactions requested\n    by Customers from the Business.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: c) resell, sublicense, white-label or otherwise make the Services available to any third party.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: Mamo’s liability is limited to this refund, and we are not responsible for any additional losses.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: (14) days\n  text: you will always get at least (14) days’ notice, unless the change is required due to changes in Applicable\n    Law which take effect sooner.\nrate_or_usage_limits_referenced:\n  text:\
  \ Individual transactions, as well as daily and weekly usage, are subject to various limits based on the limits\n    you impose.\n"
source_yaml_url: https://artifacts.apis.io/mamo/terms/mamo-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 7 quoted statements, read from Mamo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Payments
- Fintech
- Payment Links
- Subscription
- Corporate Cards
- Payouts
- Expense Management
- United Arab Emirates
- Middle East
- MENA
---
