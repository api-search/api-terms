---
api_specs:
- filename: riskified-automation-endpoints-api-openapi.yml
  format: yaml
  label: Riskified Automation Endpoints API
  slug: riskified-automation-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskified/openapi/riskified-automation-endpoints-api-openapi.yml
- filename: riskified-customer-actions-api-openapi.yml
  format: yaml
  label: Riskified Customer Actions API
  slug: riskified-customer-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskified/openapi/riskified-customer-actions-api-openapi.yml
- filename: riskified-customer-management-api-openapi.yml
  format: yaml
  label: Riskified Customer Management API
  slug: riskified-customer-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskified/openapi/riskified-customer-management-api-openapi.yml
- filename: riskified-order-pre-auth-review-and-psd2-3ds-cvv-recommendations-api-openapi.yml
  format: yaml
  label: Riskified Order Pre-Auth Review and PSD2/3DS/CVV Recommendations API
  slug: riskified-order-pre-auth-review-and-psd2-3ds-cvv-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskified/openapi/riskified-order-pre-auth-review-and-psd2-3ds-cvv-recommendations-api-openapi.yml
- filename: riskified-otp-recover-sync-flow-api-openapi.yml
  format: yaml
  label: Riskified OTP Recover (Sync flow) API
  slug: riskified-otp-recover-sync-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskified/openapi/riskified-otp-recover-sync-flow-api-openapi.yml
- filename: riskified-post-authorization-flow-api-openapi.yml
  format: yaml
  label: Riskified Post-Authorization Flow API
  slug: riskified-post-authorization-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskified/openapi/riskified-post-authorization-flow-api-openapi.yml
- filename: riskified-pre-authorization-flow-api-openapi.yml
  format: yaml
  label: Riskified Pre-Authorization Flow API
  slug: riskified-pre-authorization-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskified/openapi/riskified-pre-authorization-flow-api-openapi.yml
- filename: riskified-refunds-api-openapi.yml
  format: yaml
  label: Riskified Refunds API
  slug: riskified-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskified/openapi/riskified-refunds-api-openapi.yml
- filename: riskified-returns-api-openapi.yml
  format: yaml
  label: Riskified Returns API
  slug: riskified-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskified/openapi/riskified-returns-api-openapi.yml
claim_count: 10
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
    text: we will post such change prior to its implementation
  effective_date: 'Date: June 2026'
  governing_law:
    jurisdiction: New York
    text: The Agreement shall be governed by and construed in accordance with the laws of the State of New York.
  liability_cap:
    text: IN NO EVENT SHALL THE AGGREGATE LIABILITY OF EITHER PARTY, TOGETHER WITH ALL OF ITS AFFILIATES, ARISING OUT OF OR RELATED TO THE AGREEMENT, EXCEED THE TOTAL AMOUNT PAID BY CLIENT
  permitted_use:
  - summary: Services made available per order forms
    text: Riskified will make the Services available to Client, as described in this SaaS and related order forms with schedules
  prohibited_use:
  - summary: No use beyond permitted purpose
    text: (i) use the Services other than for the purpose permitted herein
  - summary: No building competing products
    text: (vi) access the Services or use the results thereof in order to build, improve upon, develop a product or service which competes with the Services or frustrates the purpose of the Agreement
  - summary: No excessive API load
    text: including but not limited to API calls exceeding a volume of 700% of Client’s daily average of API calls
  rate_or_usage_limits_referenced:
    text: API calls exceeding a volume of 700% of Client’s daily average of API calls (or such other volume reasonably determined by Riskified)
  redistribution:
    stance: prohibited
    text: (ii) transfer, sell, rent, lease or share the Services or the results, including recommendations
  termination_notice:
    period: ninety (90) days
    text: Client may terminate an Order Form for convenience upon ninety (90) days written notice
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Riskified
provenance_date: '2026-11-10'
provider_name: Riskified
provider_slug: riskified
slug: riskified-terms-of-service
source_date: '2026-11-10'
source_filename: riskified-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.riskified.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Riskified\naid: riskified\nurl: https://www.riskified.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: 'Date: June 2026'\npermitted_use:\n- summary: Services made available per order forms\n  text: Riskified will make the Services available to Client, as described in this SaaS and related order forms\n    with schedules\nprohibited_use:\n- summary: No use beyond permitted purpose\n  text: (i) use the Services other than for the purpose permitted herein\n- summary: No building competing products\n  text: (vi) access the Services or use the results thereof in order to build, improve\
  \ upon, develop a product or\n    service which competes with the Services or frustrates the purpose of the Agreement\n- summary: No excessive API load\n  text: including but not limited to API calls exceeding a volume of 700% of Client’s daily average of API calls\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: (ii) transfer, sell, rent, lease or share the Services or the results, including recommendations\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: New York\n  text: The Agreement shall be governed by and construed in accordance with the laws of the State of New York.\nliability_cap:\n  text: IN NO EVENT SHALL THE AGGREGATE LIABILITY OF EITHER PARTY, TOGETHER WITH ALL OF ITS AFFILIATES, ARISING\n    OUT OF OR RELATED TO THE AGREEMENT, EXCEED THE TOTAL AMOUNT PAID BY CLIENT\ntermination_notice:\n  period: ninety (90) days\n  text: Client may terminate an Order Form for convenience upon\
  \ ninety (90) days written notice\nchange_notice:\n  period: null\n  text: we will post such change prior to its implementation\nrate_or_usage_limits_referenced:\n  text: API calls exceeding a volume of 700% of Client’s daily average of API calls (or such other volume reasonably\n    determined by Riskified)\n"
source_yaml_url: https://artifacts.apis.io/riskified/terms/riskified-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 10 quoted statements, read from Riskified's own page on 2026-11-10.
synthetic: false
tags:
- Fraud Prevention
- Chargebacks
- E-Commerce
- Payments
- Risk Management
- Machine Learning
- Account Takeover
- Policy Abuse
- 3D
- PSD2
- Returns
---
