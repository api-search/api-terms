---
api_specs:
- filename: prometeo-account-validation-api-openapi.yml
  format: yaml
  label: Prometeo Account Validation API
  slug: prometeo-account-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometeo/openapi/prometeo-account-validation-api-openapi.yml
- filename: prometeo-banking-api-openapi.yml
  format: yaml
  label: Prometeo Banking API
  slug: prometeo-banking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometeo/openapi/prometeo-banking-api-openapi.yml
- filename: prometeo-cross-border-api-openapi.yml
  format: yaml
  label: Prometeo Cross-Border API
  slug: prometeo-cross-border-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometeo/openapi/prometeo-cross-border-api-openapi.yml
- filename: prometeo-identity-api-openapi.yml
  format: yaml
  label: Prometeo Identity API
  slug: prometeo-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometeo/openapi/prometeo-identity-api-openapi.yml
- filename: prometeo-payment-api-openapi.yml
  format: yaml
  label: Prometeo Payment API
  slug: prometeo-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometeo/openapi/prometeo-payment-api-openapi.yml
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
    period: 30 calendar days
    text: If we make changes, we will notify you at least 30 calendar days in advance via email or the platform where the Services are accessed.
  effective_date: 'Revised: August 2026'
  governing_law:
    jurisdiction: Varies by contracting Provider entity
    text: The governing law and jurisdiction applicable to this Agreement shall depend on the contracting Provider entity.
  liability_cap:
    text: 'The Provider’s total liability related to a specific order form won’t be more than the greater of:'
  permitted_use:
  - summary: Use as contracted and authorized
    text: The Customer may only use the Services as contracted and authorized.
  - summary: Data services for payee validation
    text: The data services may be used solely for the purpose of validating bank account details of payees or beneficiaries in connection with payments or transfers to be made by the Customer.
  prohibited_use:
  - summary: Resale, third-party access, modification
    text: Unauthorized use, including resale, third-party access, modification, competitive use, or prohibited activities, is strictly forbidden.
  - summary: Profiling or marketing use of data
    text: Under no circumstances may the data be used for profiling, marketing, or any other purposes not expressly authorized under this Agreement.
  rate_or_usage_limits_referenced:
    text: The specific functionalities, technical specifications, and usage limits applicable to the Customer will be detailed in the corresponding Order Form.
  redistribution:
    stance: conditional
    text: The Customer can’t share, resell, or distribute any data from the Services to third parties unless we give written permission in advance.
  termination_notice:
    period: thirty (30) days
    text: Either Party may terminate this Agreement for convenience by providing the other Party with no less than thirty (30) days’ prior written notice.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Prometeo
provenance_date: '2026-11-10'
provider_name: Prometeo
provider_slug: prometeo
slug: prometeo-terms-of-service
source_date: '2026-11-10'
source_filename: prometeo-terms-of-service.yml
source_heading: Terms of Service
source_page: https://prometeoapi.com/en/legal/msa
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Prometeo\naid: prometeo\nurl: https://prometeoapi.com/en/legal/msa\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Revised: August 2026'\npermitted_use:\n- summary: Use as contracted and authorized\n  text: The Customer may only use the Services as contracted and authorized.\n- summary: Data services for payee validation\n  text: The data services may be used solely for the purpose of validating bank account details of payees or beneficiaries\n    in connection with payments or transfers to be made by the Customer.\nprohibited_use:\n- summary: Resale, third-party access, modification\n  text: Unauthorized use,\
  \ including resale, third-party access, modification, competitive use, or prohibited activities,\n    is strictly forbidden.\n- summary: Profiling or marketing use of data\n  text: Under no circumstances may the data be used for profiling, marketing, or any other purposes not expressly\n    authorized under this Agreement.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: The Customer can’t share, resell, or distribute any data from the Services to third parties unless we give\n    written permission in advance.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Varies by contracting Provider entity\n  text: The governing law and jurisdiction applicable to this Agreement shall depend on the contracting Provider\n    entity.\nliability_cap:\n  text: 'The Provider’s total liability related to a specific order form won’t be more than the greater of:'\ntermination_notice:\n  period: thirty (30) days\n\
  \  text: Either Party may terminate this Agreement for convenience by providing the other Party with no less than\n    thirty (30) days’ prior written notice.\nchange_notice:\n  period: 30 calendar days\n  text: If we make changes, we will notify you at least 30 calendar days in advance via email or the platform where\n    the Services are accessed.\nrate_or_usage_limits_referenced:\n  text: The specific functionalities, technical specifications, and usage limits applicable to the Customer will\n    be detailed in the corresponding Order Form.\n"
source_yaml_url: https://artifacts.apis.io/prometeo/terms/prometeo-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 10 quoted statements, read from Prometeo's own page on 2026-11-10.
synthetic: false
tags:
- Open Banking
- Payments
- Fintech
- Latin America
- Financial Data
- Account Validation
- Cross-Border
---
