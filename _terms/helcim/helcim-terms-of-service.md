---
api_specs:
- filename: helcim-ach-payment-api-openapi.yml
  format: yaml
  label: Helcim ACH Payment API
  slug: helcim-ach-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-ach-payment-api-openapi.yml
- filename: helcim-card-batch-api-openapi.yml
  format: yaml
  label: Helcim Card Batch API
  slug: helcim-card-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-card-batch-api-openapi.yml
- filename: helcim-card-terminal-api-openapi.yml
  format: yaml
  label: Helcim Card Terminal API
  slug: helcim-card-terminal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-card-terminal-api-openapi.yml
- filename: helcim-card-transaction-api-openapi.yml
  format: yaml
  label: Helcim Card Transaction API
  slug: helcim-card-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-card-transaction-api-openapi.yml
- filename: helcim-customer-api-openapi.yml
  format: yaml
  label: Helcim Customer API
  slug: helcim-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-customer-api-openapi.yml
- filename: helcim-device-api-openapi.yml
  format: yaml
  label: Helcim Device API
  slug: helcim-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-device-api-openapi.yml
- filename: helcim-general-api-openapi.yml
  format: yaml
  label: Helcim General API
  slug: helcim-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-general-api-openapi.yml
- filename: helcim-invoice-api-openapi.yml
  format: yaml
  label: Helcim Invoice API
  slug: helcim-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-invoice-api-openapi.yml
- filename: helcim-payment-api-openapi.yml
  format: yaml
  label: Helcim Payment API
  slug: helcim-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-payment-api-openapi.yml
claim_count: 5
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
    period: thirty (30) days
    text: You will receive at least thirty (30) days' notice for changes to non-pass-through rates, fees, and charges generally associated with payment processing services
  effective_date: 'Last Updated: June 30, 2025 with effect from July 31, 2025'
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Legitimate commercial transactions
    text: You may only use the Services to engage in legitimate commercial transactions with your Customers
  prohibited_use:
  - summary: Non-commercial or personal transactions
    text: The Services may not be used to conduct personal or non-commercial transactions, to send money to others, or for any other purpose prohibited by these Terms of Service.
  - summary: Reverse engineering and copying
    text: copy the Services or any part, feature, function or user interface of the Services; frame or mirror any part of the Services; access or use the Services in order to build a competitive product or service or to benchmark the Services with a competing product or service; or reverse engineer the Services
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: We may close your Helcim Account at any time for any reason by providing you notice in accordance with these Terms of Service.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Helcim
provenance_date: '2026-11-09'
provider_name: Helcim
provider_slug: helcim
slug: helcim-terms-of-service
source_date: '2026-11-09'
source_filename: helcim-terms-of-service.yml
source_heading: Terms of Service
source_page: https://legal.helcim.com/ca/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Helcim\naid: helcim\nurl: https://legal.helcim.com/ca/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: 'Last Updated: June 30, 2025 with effect from July 31, 2025'\npermitted_use:\n- summary: Legitimate commercial transactions\n  text: You may only use the Services to engage in legitimate commercial transactions with your Customers\nprohibited_use:\n- summary: Non-commercial or personal transactions\n  text: The Services may not be used to conduct personal or non-commercial transactions, to send money to others,\n    or for any other purpose prohibited by these Terms of Service.\n\
  - summary: Reverse engineering and copying\n  text: copy the Services or any part, feature, function or user interface of the Services; frame or mirror any\n    part of the Services; access or use the Services in order to build a competitive product or service or to benchmark\n    the Services with a competing product or service; or reverse engineer the Services\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: We may close your Helcim Account at any time for any reason by providing you notice in accordance with these\n    Terms of Service.\nchange_notice:\n  period: thirty (30) days\n  text: You will receive at least thirty (30) days' notice for changes to non-pass-through rates, fees, and charges\n    generally associated with payment processing services\n\
  rate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/helcim/terms/helcim-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- termination_notice
- change_notice
summary_line: 5 quoted statements, read from Helcim's own page on 2026-11-09.
synthetic: false
tags:
- Payments
- Canada
- Payment Gateway
- Payment Processing
- Acquiring
- Merchant Services
- ACH
- Invoicing
- Payment Terminals
- Small Business
---
