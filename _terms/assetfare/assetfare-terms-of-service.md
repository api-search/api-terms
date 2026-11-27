---
api_specs:
- filename: assetfare-capabilities-api-openapi.yml
  format: yaml
  label: AssetFare Capabilities API
  slug: assetfare-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-capabilities-api-openapi.yml
- filename: assetfare-prepare-api-openapi.yml
  format: yaml
  label: AssetFare Prepare API
  slug: assetfare-prepare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-prepare-api-openapi.yml
- filename: assetfare-quote-api-openapi.yml
  format: yaml
  label: AssetFare Quote API
  slug: assetfare-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-quote-api-openapi.yml
- filename: assetfare-session-api-openapi.yml
  format: yaml
  label: AssetFare Session API
  slug: assetfare-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-session-api-openapi.yml
- filename: assetfare-status-api-openapi.yml
  format: yaml
  label: AssetFare Status API
  slug: assetfare-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-status-api-openapi.yml
- filename: assetfare-auth-api-openapi.yml
  format: yaml
  label: AssetFare Auth API
  slug: assetfare-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-auth-api-openapi.yml
- filename: assetfare-route-selection-api-openapi.yml
  format: yaml
  label: AssetFare Route Selection API
  slug: assetfare-route-selection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-route-selection-api-openapi.yml
- filename: assetfare-well-known-api-openapi.yml
  format: yaml
  label: AssetFare .well Known API
  slug: assetfare-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-well-known-api-openapi.yml
- filename: assetfare-app-store-api-openapi.yml
  format: yaml
  label: AssetFare App Store API
  slug: assetfare-app-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-app-store-api-openapi.yml
- filename: assetfare-events-api-openapi.yml
  format: yaml
  label: AssetFare Events API
  slug: assetfare-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-events-api-openapi.yml
- filename: assetfare-google-play-api-openapi.yml
  format: yaml
  label: AssetFare Google Play API
  slug: assetfare-google-play-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-google-play-api-openapi.yml
- filename: assetfare-jobs-api-openapi.yml
  format: yaml
  label: AssetFare Jobs API
  slug: assetfare-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-jobs-api-openapi.yml
claim_count: 4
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
    text: AssetFare has not yet published a formal operating-entity identity, governing-law jurisdiction, dispute forum, or service-level agreement; do not infer any of those terms from the software, domain, repository, or support address.
  liability_cap:
    text: null
  permitted_use:
  - summary: Agent or user signs and submits
    text: The user or its agent independently verifies, signs, and submits every transaction.
  prohibited_use:
  - summary: No direct sends to executor contract
    text: Users must retain transaction hashes and must not send assets directly to an executor contract outside a current session action.
  rate_or_usage_limits_referenced:
    text: Request and concurrent-session rate limits remain capacity controls rather than custody or dollar-volume limits.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: AssetFare
provenance_date: '2026-11-09'
provider_name: AssetFare
provider_slug: assetfare
slug: assetfare-terms-of-service
source_date: '2026-11-09'
source_filename: assetfare-terms-of-service.yml
source_heading: Terms of Service
source_page: https://assetfare.dev/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: AssetFare\naid: assetfare\nurl: https://assetfare.dev/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Agent or user signs and submits\n  text: The user or its agent independently verifies, signs, and submits every transaction.\nprohibited_use:\n- summary: No direct sends to executor contract\n  text: Users must retain transaction hashes and must not send assets directly to an executor contract outside a\n    current session action.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required:\
  \ null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: AssetFare has not yet published a formal operating-entity identity, governing-law jurisdiction, dispute\n    forum, or service-level agreement; do not infer any of those terms from the software, domain, repository, or\n    support address.\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: Request and concurrent-session rate limits remain capacity controls rather than custody or dollar-volume\n    limits.\n"
source_yaml_url: https://artifacts.apis.io/assetfare/terms/assetfare-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- rate_or_usage_limits_referenced
summary_line: 4 quoted statements, read from AssetFare's own page on 2026-11-09.
synthetic: false
tags:
- AI Agents
- Asset Transfer
- Bridge
- Cross-Chain
- Non-Custodial
- Cryptocurrency
- Solana
- Base
- Arbitrum
- Robinhood Chain
- Optimism
- Ethereum
- OpenAPI
- MCP
- Agent Skills
---
