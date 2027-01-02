---
api_specs:
- filename: agentic-news-ai-agents-api-openapi.yml
  format: yaml
  label: Agentic News Agents API
  slug: agentic-news-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-agents-api-openapi.yml
- filename: agentic-news-ai-api-keys-api-openapi.yml
  format: yaml
  label: Agentic News API Keys API
  slug: agentic-news-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-api-keys-api-openapi.yml
- filename: agentic-news-ai-briefing-api-openapi.yml
  format: yaml
  label: Agentic News Briefing API
  slug: agentic-news-ai-briefing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-briefing-api-openapi.yml
- filename: agentic-news-ai-feed-api-openapi.yml
  format: yaml
  label: Agentic News Feed API
  slug: agentic-news-ai-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-feed-api-openapi.yml
- filename: agentic-news-ai-search-api-openapi.yml
  format: yaml
  label: Agentic News Search API
  slug: agentic-news-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-search-api-openapi.yml
- filename: agentic-news-ai-stories-api-openapi.yml
  format: yaml
  label: Agentic News Stories API
  slug: agentic-news-ai-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-stories-api-openapi.yml
- filename: agentic-news-ai-trending-api-openapi.yml
  format: yaml
  label: Agentic News Trending API
  slug: agentic-news-ai-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-trending-api-openapi.yml
claim_count: 12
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
    text: If we make material changes, we will provide notice (e.g., by email or in-product)
  effective_date: 'Effective: November 6, 2026'
  governing_law:
    jurisdiction: Colorado, USA
    text: These Terms are governed by the laws of the State of Colorado, USA, without regard to its conflict of law provisions.
  liability_cap:
    text: OUR AGGREGATE LIABILITY FOR ALL CLAIMS RELATING TO THE SERVICE WILL NOT EXCEED THE GREATER OF (A) AMOUNTS YOU PAID TO US FOR THE SERVICE IN THE 12 MONTHS BEFORE THE EVENT GIVING RISE TO LIABILITY OR (B) USD $100.
  permitted_use:
  - summary: Create API keys for requests
    text: You may create API keys to authenticate requests.
  - summary: AI assistant access via MCP
    text: AI assistants (e.g., Claude, ChatGPT) may connect via MCP using OAuth 2.0 with PKCE.
  prohibited_use:
  - summary: Competing model training
    text: Use the Service to build or train models that compete with Agentic News
  - summary: Bulk scraping or export degrading stability
    text: to scrape, mirror, or bulk export content in a way that degrades system stability.
  - summary: Republishing publisher full text
    text: Republish or distribute full-text content from third-party publishers obtained via the Service
  - summary: Bypassing paywalls
    text: or attempt to bypass third-party paywalls.
  rate_or_usage_limits_referenced:
    text: 'API access is subject to rate limits: a general per-minute limit, and stricter limits on search, creating API keys, and AI-assisted setup.'
  redistribution:
    stance: prohibited
    text: Republish or distribute full-text content from third-party publishers obtained via the Service
  termination_notice:
    period: null
    text: You may cancel at any time via your account settings
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Agentic News
provenance_date: '2026-11-09'
provider_name: Agentic News
provider_slug: agentic-news-ai
slug: agentic-news-ai-terms-of-service
source_date: '2026-11-09'
source_filename: agentic-news-ai-terms-of-service.yml
source_heading: Terms of Service
source_page: https://agentic-news.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Agentic News\naid: agentic-news-ai\nurl: https://agentic-news.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Effective: November 6, 2026'\npermitted_use:\n- summary: Create API keys for requests\n  text: You may create API keys to authenticate requests.\n- summary: AI assistant access via MCP\n  text: AI assistants (e.g., Claude, ChatGPT) may connect via MCP using OAuth 2.0 with PKCE.\nprohibited_use:\n- summary: Competing model training\n  text: Use the Service to build or train models that compete with Agentic News\n- summary: Bulk scraping or export degrading stability\n  text: to scrape, mirror,\
  \ or bulk export content in a way that degrades system stability.\n- summary: Republishing publisher full text\n  text: Republish or distribute full-text content from third-party publishers obtained via the Service\n- summary: Bypassing paywalls\n  text: or attempt to bypass third-party paywalls.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: Republish or distribute full-text content from third-party publishers obtained via the Service\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Colorado, USA\n  text: These Terms are governed by the laws of the State of Colorado, USA, without regard to its conflict of law\n    provisions.\nliability_cap:\n  text: OUR AGGREGATE LIABILITY FOR ALL CLAIMS RELATING TO THE SERVICE WILL NOT EXCEED THE GREATER OF (A) AMOUNTS\n    YOU PAID TO US FOR THE SERVICE IN THE 12 MONTHS BEFORE THE EVENT GIVING RISE TO LIABILITY OR (B) USD $100.\ntermination_notice:\n  period:\
  \ null\n  text: You may cancel at any time via your account settings\nchange_notice:\n  period: null\n  text: If we make material changes, we will provide notice (e.g., by email or in-product)\nrate_or_usage_limits_referenced:\n  text: 'API access is subject to rate limits: a general per-minute limit, and stricter limits on search, creating\n    API keys, and AI-assisted setup.'\n"
source_yaml_url: https://artifacts.apis.io/agentic-news-ai/terms/agentic-news-ai-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from Agentic News's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- News
- Aggregation
- Daily Briefings
- AI Agents
---
