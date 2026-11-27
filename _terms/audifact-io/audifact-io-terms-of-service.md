---
api_specs:
- filename: audifact-io-account-api-openapi.yml
  format: yaml
  label: Audifact Account API
  slug: audifact-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-account-api-openapi.yml
- filename: audifact-io-admin-api-openapi.yml
  format: yaml
  label: Audifact Admin API
  slug: audifact-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-admin-api-openapi.yml
- filename: audifact-io-agents-api-openapi.yml
  format: yaml
  label: Audifact Agents API
  slug: audifact-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-agents-api-openapi.yml
- filename: audifact-io-auth-api-openapi.yml
  format: yaml
  label: Audifact Auth API
  slug: audifact-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-auth-api-openapi.yml
- filename: audifact-io-events-api-openapi.yml
  format: yaml
  label: Audifact Events API
  slug: audifact-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-events-api-openapi.yml
- filename: audifact-io-explorer-api-openapi.yml
  format: yaml
  label: Audifact Explorer API
  slug: audifact-io-explorer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-explorer-api-openapi.yml
- filename: audifact-io-internal-api-openapi.yml
  format: yaml
  label: Audifact Internal API
  slug: audifact-io-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-internal-api-openapi.yml
- filename: audifact-io-ledger-api-openapi.yml
  format: yaml
  label: Audifact Ledger API
  slug: audifact-io-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-ledger-api-openapi.yml
- filename: audifact-io-mcp-api-openapi.yml
  format: yaml
  label: Audifact MCP API
  slug: audifact-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-mcp-api-openapi.yml
- filename: audifact-io-org-api-openapi.yml
  format: yaml
  label: Audifact Org API
  slug: audifact-io-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-org-api-openapi.yml
- filename: audifact-io-verification-api-openapi.yml
  format: yaml
  label: Audifact Verification API
  slug: audifact-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-verification-api-openapi.yml
- filename: audifact-io-web-api-openapi.yml
  format: yaml
  label: Audifact Web API
  slug: audifact-io-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-web-api-openapi.yml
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
    text: We will post the revised Terms on this page and update the effective date. Material changes may also be communicated by email or through the Service.
  effective_date: 'Effective date: 13 August 2026.'
  governing_law:
    jurisdiction: Wyoming, United States
    text: these Terms are governed by the laws of the State of Wyoming , United States, without regard to conflict-of-law rules
  liability_cap:
    text: OUR TOTAL LIABILITY FOR ANY CLAIM ARISING FROM OR RELATED TO THE SERVICE IS LIMITED TO THE GREATER OF (A) US $100 OR (B) THE AMOUNT YOU PAID US FOR THE SERVICE IN THE TWELVE (12) MONTHS BEFORE THE EVENT GIVING RISE TO THE CLAIM.
  permitted_use:
  - summary: Record events via API and SDKs
    text: You can record events via our API and SDKs, verify integrity independently (Explorer, verify API, snapshots), and share proof links for individual events.
  prohibited_use:
  - summary: API abuse, including excessive scraping
    text: Do not abuse the API (excessive automated scraping of the Service, credential stuffing, or attempts to disrupt integrity verification).
  - summary: Reselling or sublicensing API access
    text: Do not resell or sublicense API access without our written permission.
  rate_or_usage_limits_referenced:
    text: Features, limits, pricing, and availability may change.
  redistribution:
    stance: conditional
    text: Do not resell or sublicense API access without our written permission.
  termination_notice:
    period: null
    text: You may stop using the Service at any time.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Audifact
provenance_date: '2026-11-09'
provider_name: Audifact
provider_slug: audifact-io
slug: audifact-io-terms-of-service
source_date: '2026-11-09'
source_filename: audifact-io-terms-of-service.yml
source_heading: Terms of Service
source_page: https://audifact.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Audifact\naid: audifact-io\nurl: https://audifact.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Effective date: 13 August 2026.'\npermitted_use:\n- summary: Record events via API and SDKs\n  text: You can record events via our API and SDKs, verify integrity independently (Explorer, verify API, snapshots),\n    and share proof links for individual events.\nprohibited_use:\n- summary: API abuse, including excessive scraping\n  text: Do not abuse the API (excessive automated scraping of the Service, credential stuffing, or attempts to disrupt\n    integrity verification).\n- summary: Reselling or sublicensing\
  \ API access\n  text: Do not resell or sublicense API access without our written permission.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: Do not resell or sublicense API access without our written permission.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Wyoming, United States\n  text: these Terms are governed by the laws of the State of Wyoming , United States, without regard to conflict-of-law\n    rules\nliability_cap:\n  text: OUR TOTAL LIABILITY FOR ANY CLAIM ARISING FROM OR RELATED TO THE SERVICE IS LIMITED TO THE GREATER OF (A)\n    US $100 OR (B) THE AMOUNT YOU PAID US FOR THE SERVICE IN THE TWELVE (12) MONTHS BEFORE THE EVENT GIVING RISE\n    TO THE CLAIM.\ntermination_notice:\n  period: null\n  text: You may stop using the Service at any time.\nchange_notice:\n  period: null\n  text: We will post the revised Terms on this page and update the effective date. Material changes\
  \ may also be\n    communicated by email or through the Service.\nrate_or_usage_limits_referenced:\n  text: Features, limits, pricing, and availability may change.\n"
source_yaml_url: https://artifacts.apis.io/audifact-io/terms/audifact-io-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from Audifact's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Auditing
- Ledger
- Compliance
- Agents
- Platform
---
