---
api_specs:
- filename: skipodds-alerts-api-openapi.yml
  format: yaml
  label: SkipOdds Alerts API
  slug: skipodds-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skipodds/openapi/skipodds-alerts-api-openapi.yml
- filename: skipodds-fixtures-api-openapi.yml
  format: yaml
  label: SkipOdds Fixtures API
  slug: skipodds-fixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skipodds/openapi/skipodds-fixtures-api-openapi.yml
- filename: skipodds-golf-api-openapi.yml
  format: yaml
  label: SkipOdds Golf API
  slug: skipodds-golf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skipodds/openapi/skipodds-golf-api-openapi.yml
- filename: skipodds-outrights-api-openapi.yml
  format: yaml
  label: SkipOdds Outrights API
  slug: skipodds-outrights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skipodds/openapi/skipodds-outrights-api-openapi.yml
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
    text: material changes will be announced by email to active subscribers
  effective_date: July 8, 2026
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: To the maximum extent permitted by law, SkipSeek Inc.'s total liability for any claim related to the service is limited to the amount you paid in the month the claim arose.
  prohibited_use:
  - summary: Circumventing quotas or abusing the service
    text: We may throttle, suspend, or revoke keys that exceed limits, abuse the service, or attempt to circumvent quotas
  rate_or_usage_limits_referenced:
    text: Daily request limits apply per tier.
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
name: SkipOdds
provenance_date: '2026-11-10'
provider_name: SkipOdds
provider_slug: skipodds
slug: skipodds-terms-of-service
source_date: '2026-11-10'
source_filename: skipodds-terms-of-service.yml
source_heading: Terms of Service
source_page: https://skipodds.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: SkipOdds\naid: skipodds\nurl: https://skipodds.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: July 8, 2026\npermitted_use: []\nprohibited_use:\n- summary: Circumventing quotas or abusing the service\n  text: We may throttle, suspend, or revoke keys that exceed limits, abuse the service, or attempt to circumvent\n    quotas\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: To the maximum extent permitted by law,\
  \ SkipSeek Inc.'s total liability for any claim related to the service\n    is limited to the amount you paid in the month the claim arose.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: material changes will be announced by email to active subscribers\nrate_or_usage_limits_referenced:\n  text: Daily request limits apply per tier.\n"
source_yaml_url: https://artifacts.apis.io/skipodds/terms/skipodds-terms-of-service.yml
stated_fields:
- prohibited_use
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 4 quoted statements, read from SkipOdds's own page on 2026-11-10.
synthetic: false
tags:
- Sports
- Odds
- Probabilities
- Betting Data
- de-vig
- Sports Data
- Real-Time
- Webhook
- Sports Betting
- MCP
- Market Data
---
