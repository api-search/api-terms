---
api_specs:
- filename: bill-webhooks-asyncapi.yml
  format: yaml
  label: BILL v3 API
  slug: v3-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/bill/asyncapi/bill-webhooks-asyncapi.yml
- filename: bill-authentication-api-openapi.yml
  format: yaml
  label: BILL Authentication API
  slug: bill-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bill/openapi/bill-authentication-api-openapi.yml
- filename: bill-bills-api-openapi.yml
  format: yaml
  label: BILL Bills API
  slug: bill-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bill/openapi/bill-bills-api-openapi.yml
- filename: bill-customers-api-openapi.yml
  format: yaml
  label: BILL Customers API
  slug: bill-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bill/openapi/bill-customers-api-openapi.yml
- filename: bill-funding-accounts-api-openapi.yml
  format: yaml
  label: BILL Funding Accounts API
  slug: bill-funding-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bill/openapi/bill-funding-accounts-api-openapi.yml
- filename: bill-invoices-api-openapi.yml
  format: yaml
  label: BILL Invoices API
  slug: bill-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bill/openapi/bill-invoices-api-openapi.yml
- filename: bill-organizations-api-openapi.yml
  format: yaml
  label: BILL Organizations API
  slug: bill-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bill/openapi/bill-organizations-api-openapi.yml
- filename: bill-payments-api-openapi.yml
  format: yaml
  label: BILL Payments API
  slug: bill-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bill/openapi/bill-payments-api-openapi.yml
- filename: bill-vendors-api-openapi.yml
  format: yaml
  label: BILL Vendors API
  slug: bill-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bill/openapi/bill-vendors-api-openapi.yml
- filename: bill-webhooks-api-openapi.yml
  format: yaml
  label: BILL Webhooks API
  slug: bill-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bill/openapi/bill-webhooks-api-openapi.yml
claim_count: 8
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
    period: null
    text: BILL will provide advanced notice of any material increase of a change in Service Fees.
  effective_date: February 10, 2025
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Use Service only as permitted by law and for authorized purposes
    text: You agree that You will use the Service only as permitted by applicable law and exclusively for authorized purposes, consistent with this Agreement.
  - summary: Limited license to access and use Service
    text: BILL grants to You a personal, limited, non-exclusive, non-assignable, non-transferable and non-sublicensable license to access and use the Service
  prohibited_use:
  - summary: Copying or republishing Service content
    text: copy, reproduce, republish, upload, post, transmit, or distribute in any way, any material or content from the Service
  - summary: Reverse engineering and workarounds
    text: work around any technical limitations in the Software or Service, or decompile, disassemble, or otherwise reverse engineer the Software or Service
  - summary: Prohibited payments
    text: You will not use the Service for payment of alimony; child support; marijuana related businesses; or payments to settle securities transactions.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: copy, reproduce, republish, upload, post, transmit, or distribute in any way, any material or content from the Service
  termination_notice:
    period: null
    text: BILL reserves the right to suspend or terminate Your account or Your access to the Service at any time, for any reason
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: BILL
provenance_date: '2026-11-09'
provider_name: BILL
provider_slug: bill
slug: bill-terms-of-service
source_date: '2026-11-09'
source_filename: bill-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.bill.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: BILL\naid: bill\nurl: https://www.bill.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: February 10, 2025\npermitted_use:\n- summary: Use Service only as permitted by law and for authorized purposes\n  text: You agree that You will use the Service only as permitted by applicable law and exclusively for authorized\n    purposes, consistent with this Agreement.\n- summary: Limited license to access and use Service\n  text: BILL grants to You a personal, limited, non-exclusive, non-assignable, non-transferable and non-sublicensable\n    license to access and use the\
  \ Service\nprohibited_use:\n- summary: Copying or republishing Service content\n  text: copy, reproduce, republish, upload, post, transmit, or distribute in any way, any material or content from\n    the Service\n- summary: Reverse engineering and workarounds\n  text: work around any technical limitations in the Software or Service, or decompile, disassemble, or otherwise\n    reverse engineer the Software or Service\n- summary: Prohibited payments\n  text: You will not use the Service for payment of alimony; child support; marijuana related businesses; or payments\n    to settle securities transactions.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: copy, reproduce, republish, upload, post, transmit, or distribute in any way, any material or content from\n    the Service\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n\
  \  period: null\n  text: BILL reserves the right to suspend or terminate Your account or Your access to the Service at any time,\n    for any reason\nchange_notice:\n  period: null\n  text: BILL will provide advanced notice of any material increase of a change in Service Fees.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/bill/terms/bill-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- termination_notice
- change_notice
summary_line: 8 quoted statements, read from BILL's own page on 2026-11-09.
synthetic: false
tags:
- Accounts Payable
- Accounts Receivable
- Spend Management
- Expense Management
- Payments
- Bill Pay
- Financial Operations
- Fintech
- Accounting
---
