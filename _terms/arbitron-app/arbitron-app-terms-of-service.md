---
api_specs:
- filename: arbitron-app-account-api-openapi.yml
  format: yaml
  label: Arbitron Account API
  slug: arbitron-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arbitron-app/openapi/arbitron-app-account-api-openapi.yml
- filename: arbitron-app-funding-api-openapi.yml
  format: yaml
  label: Arbitron Funding API
  slug: arbitron-app-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arbitron-app/openapi/arbitron-app-funding-api-openapi.yml
- filename: arbitron-app-platform-api-openapi.yml
  format: yaml
  label: Arbitron Platform API
  slug: arbitron-app-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arbitron-app/openapi/arbitron-app-platform-api-openapi.yml
- filename: arbitron-app-reference-data-api-openapi.yml
  format: yaml
  label: Arbitron Reference data API
  slug: arbitron-app-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arbitron-app/openapi/arbitron-app-reference-data-api-openapi.yml
- filename: arbitron-app-spreads-api-openapi.yml
  format: yaml
  label: Arbitron Spreads API
  slug: arbitron-app-spreads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arbitron-app/openapi/arbitron-app-spreads-api-openapi.yml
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
    period: null
    text: null
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: API and MCP access for programs and AI assistants
    text: The same data over REST for your programs and over MCP for Claude, ChatGPT and Cursor, with request limits per plan.
  prohibited_use:
  - summary: Exclusive use of connected accounts with Arbitron
    text: Your connected exchange accounts must be used exclusively with Arbitron.
  - summary: No manual trading on connected accounts
    text: Please refrain from placing manual trades on accounts linked to Arbitron.
  rate_or_usage_limits_referenced:
    text: with request limits per plan.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: Any time
    text: Any time Cancel Close your positions, revoke the keys, cancel.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Arbitron
provenance_date: '2026-11-09'
provider_name: Arbitron
provider_slug: arbitron-app
slug: arbitron-app-terms-of-service
source_date: '2026-11-09'
source_filename: arbitron-app-terms-of-service.yml
source_heading: Terms of Service
source_page: https://arbitron.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Arbitron\naid: arbitron-app\nurl: https://arbitron.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: API and MCP access for programs and AI assistants\n  text: The same data over REST for your programs and over MCP for Claude, ChatGPT and Cursor, with request limits\n    per plan.\nprohibited_use:\n- summary: Exclusive use of connected accounts with Arbitron\n  text: Your connected exchange accounts must be used exclusively with Arbitron.\n- summary: No manual trading on connected accounts\n  text: Please refrain from placing manual trades on accounts linked to Arbitron.\n\
  caching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: Any time\n  text: Any time Cancel Close your positions, revoke the keys, cancel.\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: with request limits per plan.\n"
source_yaml_url: https://artifacts.apis.io/arbitron-app/terms/arbitron-app-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- termination_notice
- rate_or_usage_limits_referenced
summary_line: 5 quoted statements, read from Arbitron's own page on 2026-11-09.
synthetic: false
tags:
- Cryptocurrency
- Arbitrage
- Finance
- Platform
---
