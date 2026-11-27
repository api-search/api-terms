---
api_specs:
- filename: factline-dev-free-api-openapi.yml
  format: yaml
  label: factline-dev Free API
  slug: factline-dev-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factline-dev/openapi/factline-dev-free-api-openapi.yml
- filename: factline-dev-paid-x402-api-openapi.yml
  format: yaml
  label: factline-dev Paid (x402) API
  slug: factline-dev-paid-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factline-dev/openapi/factline-dev-paid-x402-api-openapi.yml
claim_count: 9
description: ''
doc:
  attribution:
    required: true
    text: 'Credit them as Source: Factline (factline.dev) , with a link where you can.'
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: null
  governing_law:
    jurisdiction: Netherlands
    text: Law. Dutch law applies.
  liability_cap:
    text: To the extent the law allows, liability is limited to the amount paid for the report concerned.
  permitted_use:
  - summary: Reuse of x402 feeds
    text: may be reused, also commercially, under Creative Commons Attribution 4.0 (CC BY 4.0)
  - summary: Paid API access for agents
    text: Agent access costs the listed USDC amount per request via the x402 protocol; requests that fail are not charged.
  prohibited_use:
  - summary: Scraping free tier
    text: No automated scraping of the free tier beyond the published rate limits.
  - summary: Insolvency data beyond permitted purpose
    text: may only be used to inform yourself or other parties in business dealings about an insolvency.
  rate_or_usage_limits_referenced:
    text: No automated scraping of the free tier beyond the published rate limits.
  redistribution:
    stance: conditional
    text: 'Credit them as Source: Factline (factline.dev)'
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: factline-dev
provenance_date: '2026-11-09'
provider_name: factline-dev
provider_slug: factline-dev
slug: factline-dev-terms-of-service
source_date: '2026-11-09'
source_filename: factline-dev-terms-of-service.yml
source_heading: Terms of Service
source_page: https://factline.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: factline-dev\naid: factline-dev\nurl: https://factline.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Reuse of x402 feeds\n  text: may be reused, also commercially, under Creative Commons Attribution 4.0 (CC BY 4.0)\n- summary: Paid API access for agents\n  text: Agent access costs the listed USDC amount per request via the x402 protocol; requests that fail are not\n    charged.\nprohibited_use:\n- summary: Scraping free tier\n  text: No automated scraping of the free tier beyond the published rate limits.\n- summary: Insolvency data beyond permitted purpose\n  text:\
  \ may only be used to inform yourself or other parties in business dealings about an insolvency.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: 'Credit them as Source: Factline (factline.dev)'\nattribution:\n  required: true\n  text: 'Credit them as Source: Factline (factline.dev) , with a link where you can.'\ngoverning_law:\n  jurisdiction: Netherlands\n  text: Law. Dutch law applies.\nliability_cap:\n  text: To the extent the law allows, liability is limited to the amount paid for the report concerned.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: No automated scraping of the free tier beyond the published rate limits.\n"
source_yaml_url: https://artifacts.apis.io/factline-dev/terms/factline-dev-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- governing_law
- liability_cap
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from factline-dev's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- Compliance
- KYB
---
