---
api_specs:
- filename: up-bank-accounts-api-openapi.yml
  format: yaml
  label: Up Accounts API
  slug: up-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-accounts-api-openapi.yml
- filename: up-bank-attachments-api-openapi.yml
  format: yaml
  label: Up Attachments API
  slug: up-bank-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-attachments-api-openapi.yml
- filename: up-bank-banking-account-balances-api-openapi.yml
  format: yaml
  label: Up Banking Account Balances API
  slug: up-bank-banking-account-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-banking-account-balances-api-openapi.yml
- filename: up-bank-banking-account-direct-debits-api-openapi.yml
  format: yaml
  label: Up Banking Account Direct Debits API
  slug: up-bank-banking-account-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-banking-account-direct-debits-api-openapi.yml
- filename: up-bank-banking-account-scheduled-payments-api-openapi.yml
  format: yaml
  label: Up Banking Account Scheduled Payments API
  slug: up-bank-banking-account-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-banking-account-scheduled-payments-api-openapi.yml
- filename: up-bank-banking-account-transactions-api-openapi.yml
  format: yaml
  label: Up Banking Account Transactions API
  slug: up-bank-banking-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-banking-account-transactions-api-openapi.yml
- filename: up-bank-banking-accounts-api-openapi.yml
  format: yaml
  label: Up Banking Accounts API
  slug: up-bank-banking-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-banking-accounts-api-openapi.yml
- filename: up-bank-banking-payees-api-openapi.yml
  format: yaml
  label: Up Banking Payees API
  slug: up-bank-banking-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-banking-payees-api-openapi.yml
- filename: up-bank-banking-products-api-openapi.yml
  format: yaml
  label: Up Banking Products API
  slug: up-bank-banking-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-banking-products-api-openapi.yml
- filename: up-bank-categories-api-openapi.yml
  format: yaml
  label: Up Categories API
  slug: up-bank-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-categories-api-openapi.yml
- filename: up-bank-tags-api-openapi.yml
  format: yaml
  label: Up Tags API
  slug: up-bank-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-tags-api-openapi.yml
- filename: up-bank-transactions-api-openapi.yml
  format: yaml
  label: Up Transactions API
  slug: up-bank-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-transactions-api-openapi.yml
- filename: up-bank-utility-endpoints-api-openapi.yml
  format: yaml
  label: Up Utility endpoints API
  slug: up-bank-utility-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-utility-endpoints-api-openapi.yml
- filename: up-bank-webhooks-api-openapi.yml
  format: yaml
  label: Up Webhooks API
  slug: up-bank-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/up-bank/openapi/up-bank-webhooks-api-openapi.yml
claim_count: 9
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
    text: null
  effective_date: Last updated 30 July, 2020
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: You are responsible for the security of your token and we are not responsible or liable should your token be disclosed, even unintentionally, to a third party.
  permitted_use:
  - summary: Personal use only
    text: At this time the Up API is provided for your personal use only.
  - summary: Personal projects
    text: Provided you’re using your token for personal projects it’s unlikely you’ll come up against any of the following prohibitions.
  prohibited_use:
  - summary: Sharing token with third party
    text: Sharing your token with a 3rd party (including a partner or relative)
  - summary: Excessive request volume or disruption
    text: Exceeding a reasonable request volume or otherwise attempting to disrupt or break the API service
  - summary: Probing undocumented endpoints or others' data
    text: Attempting to probe for undocumented call points or data that’s not your own
  - summary: Extracting data for commercial use
    text: Attempting to extract data (such as merchant data) for use in commercial applications
  rate_or_usage_limits_referenced:
    text: Exceeding a reasonable request volume or otherwise attempting to disrupt or break the API service
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: The following behaviour may result in your token being revoked and/or access to the API suspended
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Up
provenance_date: '2026-11-10'
provider_name: Up
provider_slug: up-bank
slug: up-bank-terms-of-service
source_date: '2026-11-10'
source_filename: up-bank-terms-of-service.yml
source_heading: Terms of Service
source_page: https://up.com.au/api-acceptable-use-policy/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Up\naid: up-bank\nurl: https://up.com.au/api-acceptable-use-policy/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Last updated 30 July, 2020\npermitted_use:\n- summary: Personal use only\n  text: At this time the Up API is provided for your personal use only.\n- summary: Personal projects\n  text: Provided you’re using your token for personal projects it’s unlikely you’ll come up against any of the following\n    prohibitions.\nprohibited_use:\n- summary: Sharing token with third party\n  text: Sharing your token with a 3rd party (including a partner or relative)\n- summary: Excessive request volume or disruption\n\
  \  text: Exceeding a reasonable request volume or otherwise attempting to disrupt or break the API service\n- summary: Probing undocumented endpoints or others' data\n  text: Attempting to probe for undocumented call points or data that’s not your own\n- summary: Extracting data for commercial use\n  text: Attempting to extract data (such as merchant data) for use in commercial applications\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: You are responsible for the security of your token and we are not responsible or liable should your token\n    be disclosed, even unintentionally, to a third party.\ntermination_notice:\n  period: null\n  text: The following behaviour may result in your token being revoked and/or access to the API suspended\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n\
  \  text: Exceeding a reasonable request volume or otherwise attempting to disrupt or break the API service\n"
source_yaml_url: https://artifacts.apis.io/up-bank/terms/up-bank-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- liability_cap
- termination_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from Up's own page on 2026-11-10.
synthetic: false
tags:
- Finance
- Banks
- Open Banking
- CDR
- Consumer Banking
- Australia
- Neobank
- Product Reference Data
---
