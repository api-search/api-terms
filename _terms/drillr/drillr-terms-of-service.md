---
api_specs:
- filename: drillr-analyst-api-openapi.yml
  format: yaml
  label: drillr Public Data API Analyst API
  slug: drillr-analyst-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-analyst-api-openapi.yml
- filename: drillr-company-api-openapi.yml
  format: yaml
  label: drillr Public Data API Company API
  slug: drillr-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-company-api-openapi.yml
- filename: drillr-contract-api-openapi.yml
  format: yaml
  label: drillr Public Data API Contract API
  slug: drillr-contract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-contract-api-openapi.yml
- filename: drillr-earnings-api-openapi.yml
  format: yaml
  label: drillr Public Data API Earnings API
  slug: drillr-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-earnings-api-openapi.yml
- filename: drillr-events-api-openapi.yml
  format: yaml
  label: drillr Public Data API Events API
  slug: drillr-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-events-api-openapi.yml
- filename: drillr-executives-api-openapi.yml
  format: yaml
  label: drillr Public Data API Executives API
  slug: drillr-executives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-executives-api-openapi.yml
- filename: drillr-filings-api-openapi.yml
  format: yaml
  label: drillr Public Data API Filings API
  slug: drillr-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-filings-api-openapi.yml
- filename: drillr-financials-api-openapi.yml
  format: yaml
  label: drillr Public Data API Financials API
  slug: drillr-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-financials-api-openapi.yml
- filename: drillr-ownership-api-openapi.yml
  format: yaml
  label: drillr Public Data API Ownership API
  slug: drillr-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-ownership-api-openapi.yml
- filename: drillr-prices-api-openapi.yml
  format: yaml
  label: drillr Public Data API Prices API
  slug: drillr-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-prices-api-openapi.yml
- filename: drillr-signal-api-openapi.yml
  format: yaml
  label: drillr Public Data API Signal API
  slug: drillr-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-signal-api-openapi.yml
claim_count: 13
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: conditional
    text: Without drillr's written consent, cache, mirror, or build a derivative database of drillr data as a substitute for live calls to the Service
  change_notice:
    period: null
    text: material changes will be communicated via in-product notice or email; continued use constitutes acceptance
  effective_date: 'Last updated: 2026-09-07'
  governing_law:
    jurisdiction: State of Delaware, USA
    text: These Terms are governed by the laws of the State of Delaware, USA, without regard to its conflict-of-laws principles.
  liability_cap:
    text: drillr's total cumulative liability to you for any claim arising out of the Platform or AI Outputs shall not exceed the fees you paid to drillr in the 12 months preceding the claim, or USD 100, whichever is greater.
  permitted_use:
  - summary: Internal research and decision support
    text: Personal or institutional internal research, analysis, and decision support
  - summary: Integrate outputs into own apps/workflows
    text: Integrating outputs into your own applications, workflows, or internal services, subject to these Terms (especially Sections 5, 6, 7)
  - summary: Internal use of AI Outputs
    text: you may use AI Outputs for your internal business purposes, subject to Section 7 (End-User Distribution Obligations) and Disclaimer Section 2.
  prohibited_use:
  - summary: No redistribution of data
    text: Redistribute, resell, sublicense, or share raw data, aggregated data, or derivatives that can be reverse-engineered into raw data with any third party
  - summary: No reverse engineering
    text: Reverse engineer, decompile, or replicate drillr's data architecture, schema, aggregation algorithms, or scoring models
  - summary: No unconsented caching/mirroring of data
    text: Without drillr's written consent, cache, mirror, or build a derivative database of drillr data as a substitute for live calls to the Service
  - summary: No presenting outputs as own investment advice
    text: Present the Service's outputs directly as your own or your firm's investment advice or recommendations (unless separately licensed)
  - summary: No market manipulation or unlawful use
    text: Use the Service for market manipulation, insider trading, fraud, or any unlawful activity
  rate_or_usage_limits_referenced:
    text: Use the Service as a passthrough layer for any public-facing data API to circumvent rate limits or vendor restrictions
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
name: drillr
provenance_date: '2026-11-09'
provider_name: drillr
provider_slug: drillr
slug: drillr-terms-of-service
source_date: '2026-11-09'
source_filename: drillr-terms-of-service.yml
source_heading: Terms of Service
source_page: https://drillr.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: drillr\naid: drillr\nurl: https://drillr.ai/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: 2026-09-07'\npermitted_use:\n- summary: Internal research and decision support\n  text: Personal or institutional internal research, analysis, and decision support\n- summary: Integrate outputs into own apps/workflows\n  text: Integrating outputs into your own applications, workflows, or internal services, subject to these Terms\n    (especially Sections 5, 6, 7)\n- summary: Internal use of AI Outputs\n  text: you may use AI Outputs for your internal business purposes, subject to Section 7 (End-User\
  \ Distribution\n    Obligations) and Disclaimer Section 2.\nprohibited_use:\n- summary: No redistribution of data\n  text: Redistribute, resell, sublicense, or share raw data, aggregated data, or derivatives that can be reverse-engineered\n    into raw data with any third party\n- summary: No reverse engineering\n  text: Reverse engineer, decompile, or replicate drillr's data architecture, schema, aggregation algorithms, or\n    scoring models\n- summary: No unconsented caching/mirroring of data\n  text: Without drillr's written consent, cache, mirror, or build a derivative database of drillr data as a substitute\n    for live calls to the Service\n- summary: No presenting outputs as own investment advice\n  text: Present the Service's outputs directly as your own or your firm's investment advice or recommendations (unless\n    separately licensed)\n- summary: No market manipulation or unlawful use\n  text: Use the Service for market manipulation, insider trading, fraud, or any unlawful\
  \ activity\ncaching:\n  stance: conditional\n  max_duration: null\n  text: Without drillr's written consent, cache, mirror, or build a derivative database of drillr data as a substitute\n    for live calls to the Service\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: State of Delaware, USA\n  text: These Terms are governed by the laws of the State of Delaware, USA, without regard to its conflict-of-laws\n    principles.\nliability_cap:\n  text: drillr's total cumulative liability to you for any claim arising out of the Platform or AI Outputs shall\n    not exceed the fees you paid to drillr in the 12 months preceding the claim, or USD 100, whichever is greater.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: material changes will be communicated via in-product notice or email; continued use constitutes acceptance\nrate_or_usage_limits_referenced:\n  text: Use the\
  \ Service as a passthrough layer for any public-facing data API to circumvent rate limits or vendor\n    restrictions\n"
source_yaml_url: https://artifacts.apis.io/drillr/terms/drillr-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- governing_law
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 13 quoted statements, read from drillr's own page on 2026-11-09.
synthetic: false
tags:
- Financial Data
- Stocks
- SEC Filings
- Fundamentals
- Earnings
- Ownership
- Corporate Events
- Analyst Ratings
- news-signals
- MCP
- Agent-Native
---
