---
api_specs:
- filename: alphaai-calendar-api-openapi.yml
  format: yaml
  label: AlphAI Calendar API
  slug: alphaai-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-calendar-api-openapi.yml
- filename: alphaai-news-api-openapi.yml
  format: yaml
  label: AlphAI News API
  slug: alphaai-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-news-api-openapi.yml
- filename: alphaai-symbols-api-openapi.yml
  format: yaml
  label: AlphAI Symbols API
  slug: alphaai-symbols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-symbols-api-openapi.yml
- filename: alphaai-coverage-api-openapi.yml
  format: yaml
  label: AlphAI Coverage API
  slug: alphaai-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-coverage-api-openapi.yml
- filename: alphaai-radar-api-openapi.yml
  format: yaml
  label: AlphAI Radar API
  slug: alphaai-radar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-radar-api-openapi.yml
- filename: alphaai-stories-api-openapi.yml
  format: yaml
  label: AlphAI Stories API
  slug: alphaai-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-stories-api-openapi.yml
- filename: alphaai-oauth-api-openapi.yml
  format: yaml
  label: AlphAI OAuth API
  slug: alphaai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-oauth-api-openapi.yml
- filename: alphaai-well-known-api-openapi.yml
  format: yaml
  label: AlphAI .well Known API
  slug: alphaai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaai/openapi/alphaai-well-known-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: true
    text: with visible attribution to alphai.io
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: Material changes will be communicated via email or platform notice
  effective_date: 'Effective Date : July 5, 2026'
  governing_law:
    jurisdiction: Bulgaria
    text: These Terms are governed by the laws of Bulgaria, without regard to conflict of law principles.
  liability_cap:
    text: Our total liability is limited to the amount you paid for the Service in the 12 months preceding the claim
  permitted_use:
  - summary: Personal investment research
    text: Personal investment research and analysis
  - summary: AI agents and trading bots
    text: 'Permitted use: building AI agents, trading bots, dashboards, internal research and monitoring tools.'
  prohibited_use:
  - summary: Training models to compete
    text: Use our data to train, fine-tune, or build models or datasets intended to replicate, compete with, or substitute for the Service
  - summary: Scraping outside API
    text: Scrape, extract, or systematically download our content outside the documented API within your plan's limits
  - summary: Reselling data beyond plan
    text: Resell, redistribute, or commercialize our data or insights, except as expressly licensed by your plan (§6.1)
  rate_or_usage_limits_referenced:
    text: REST API and MCP for evaluation / personal, non-commercial use at 20 requests/minute and 100 requests/day
  redistribution:
    stance: conditional
    text: On Pro, redistribution is licensed only as an integrated part of your own product, with visible attribution to alphai.io.
  termination_notice:
    period: 30 days
    text: We may also close accounts that have been inactive for more than 12 months, with at least 30 days' notice to the account email.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: AlphAI
provenance_date: '2026-11-09'
provider_name: AlphAI
provider_slug: alphaai
slug: alphaai-terms-of-service
source_date: '2026-11-09'
source_filename: alphaai-terms-of-service.yml
source_heading: Terms of Service
source_page: https://alphai.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: AlphAI\naid: alphaai\nurl: https://alphai.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Effective Date : July 5, 2026'\npermitted_use:\n- summary: Personal investment research\n  text: Personal investment research and analysis\n- summary: AI agents and trading bots\n  text: 'Permitted use: building AI agents, trading bots, dashboards, internal research and monitoring tools.'\nprohibited_use:\n- summary: Training models to compete\n  text: Use our data to train, fine-tune, or build models or datasets intended to replicate, compete with, or substitute\n    for the Service\n- summary: Scraping outside\
  \ API\n  text: Scrape, extract, or systematically download our content outside the documented API within your plan's limits\n- summary: Reselling data beyond plan\n  text: Resell, redistribute, or commercialize our data or insights, except as expressly licensed by your plan (§6.1)\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: On Pro, redistribution is licensed only as an integrated part of your own product, with visible attribution\n    to alphai.io.\nattribution:\n  required: true\n  text: with visible attribution to alphai.io\ngoverning_law:\n  jurisdiction: Bulgaria\n  text: These Terms are governed by the laws of Bulgaria, without regard to conflict of law principles.\nliability_cap:\n  text: Our total liability is limited to the amount you paid for the Service in the 12 months preceding the claim\ntermination_notice:\n  period: 30 days\n  text: We may also close accounts that have been inactive for more than 12 months,\
  \ with at least 30 days' notice\n    to the account email.\nchange_notice:\n  period: null\n  text: Material changes will be communicated via email or platform notice\nrate_or_usage_limits_referenced:\n  text: REST API and MCP for evaluation / personal, non-commercial use at 20 requests/minute and 100 requests/day\n"
source_yaml_url: https://artifacts.apis.io/alphaai/terms/alphaai-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from AlphAI's own page on 2026-11-09.
synthetic: false
tags:
- Financial News
- Stock Market
- SEC Filings
- Insider Trading
- Fintech
- Market Data
- Sentiment
- AI Agents
- MCP
- LLM
- Trading
---
