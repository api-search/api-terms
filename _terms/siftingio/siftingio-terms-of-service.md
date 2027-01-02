---
api_specs:
- filename: siftingio-asyncapi.yaml
  format: yaml
  label: SiftingIO Live Stream
  slug: siftingio-live-stream
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/siftingio/asyncapi/siftingio-asyncapi.yaml
- filename: siftingio-commodities-api-openapi.yml
  format: yaml
  label: SiftingIO Commodities API
  slug: siftingio-commodities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siftingio/openapi/siftingio-commodities-api-openapi.yml
- filename: siftingio-convert-api-openapi.yml
  format: yaml
  label: SiftingIO Convert API
  slug: siftingio-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siftingio/openapi/siftingio-convert-api-openapi.yml
- filename: siftingio-crypto-api-openapi.yml
  format: yaml
  label: SiftingIO Crypto API
  slug: siftingio-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siftingio/openapi/siftingio-crypto-api-openapi.yml
- filename: siftingio-dex-api-openapi.yml
  format: yaml
  label: SiftingIO DEX API
  slug: siftingio-dex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siftingio/openapi/siftingio-dex-api-openapi.yml
- filename: siftingio-filers-api-openapi.yml
  format: yaml
  label: SiftingIO Filers API
  slug: siftingio-filers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siftingio/openapi/siftingio-filers-api-openapi.yml
- filename: siftingio-forex-api-openapi.yml
  format: yaml
  label: SiftingIO Forex API
  slug: siftingio-forex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siftingio/openapi/siftingio-forex-api-openapi.yml
- filename: siftingio-live-api-openapi.yml
  format: yaml
  label: SiftingIO Live API
  slug: siftingio-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siftingio/openapi/siftingio-live-api-openapi.yml
- filename: siftingio-markets-api-openapi.yml
  format: yaml
  label: SiftingIO Markets API
  slug: siftingio-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siftingio/openapi/siftingio-markets-api-openapi.yml
- filename: siftingio-signals-api-openapi.yml
  format: yaml
  label: SiftingIO Signals API
  slug: siftingio-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siftingio/openapi/siftingio-signals-api-openapi.yml
- filename: siftingio-stocks-api-openapi.yml
  format: yaml
  label: SiftingIO Stocks API
  slug: siftingio-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siftingio/openapi/siftingio-stocks-api-openapi.yml
- filename: siftingio-symbols-api-openapi.yml
  format: yaml
  label: SiftingIO Symbols API
  slug: siftingio-symbols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siftingio/openapi/siftingio-symbols-api-openapi.yml
- filename: siftingio-economic-calendar-api-openapi.yml
  format: yaml
  label: SiftingIO Economic Calendar API
  slug: siftingio-economic-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siftingio/openapi/siftingio-economic-calendar-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: true
    text: remove, alter, or obscure any attribution, source identifier, or disclaimer that the Service or the Agreement requires you to display.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: 14 days
    text: Material changes will be communicated through the Service or by email at least 14 days before they take effect
  effective_date: 'Effective: 2026-04-26'
  governing_law:
    jurisdiction: Wyoming, United States
    text: The Agreement is governed by the laws of the State of Wyoming, United States, without regard to its conflict-of-laws principles.
  liability_cap:
    text: OUR AGGREGATE LIABILITY FOR ALL CLAIMS ARISING OUT OF OR RELATING TO THE AGREEMENT OR THE SERVICE WILL NOT EXCEED THE GREATER OF (A) THE AMOUNTS PAID BY YOU TO SALTINGIO FOR THE SERVICE IN THE TWELVE (12) MONTHS IMMEDIATELY PRECEDING THE EVENT GIVING RISE TO THE CLAIM, OR (B) ONE HUNDRED U.S. DOLLARS (US$100).
  permitted_use:
  - summary: Internal business use under plan
    text: to access the Service and to use the data delivered through it (the “Data”) solely for your internal business purposes and within the scope of your active plan tier.
  prohibited_use:
  - summary: Competing data product
    text: use the Service to build a directly competing market data product
  - summary: Scraping outside APIs
    text: scrape, crawl, or use automated means to access the Service outside the documented APIs
  - summary: Reverse engineering
    text: reverse engineer, decompile, disassemble, or otherwise attempt to derive source code, models, or trade secrets from the Service
  - summary: Historical dataset republishing
    text: store and republish historical Data as a standalone dataset
  rate_or_usage_limits_referenced:
    text: You must not attempt to circumvent rate limits, authentication, quotas, anti-abuse mechanisms, or usage tracking
  redistribution:
    stance: conditional
    text: 'Unless your plan or order form expressly authorizes it in writing, you may not : redistribute, resell, sublicense, broadcast, syndicate'
  termination_notice:
    period: 30 days
    text: We may terminate the Agreement for convenience on 30 days’ notice
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: SiftingIO
provenance_date: '2026-11-10'
provider_name: SiftingIO
provider_slug: siftingio
slug: siftingio-terms-of-service
source_date: '2026-11-10'
source_filename: siftingio-terms-of-service.yml
source_heading: Terms of Service
source_page: https://sifting.io/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: SiftingIO\naid: siftingio\nurl: https://sifting.io/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Effective: 2026-04-26'\npermitted_use:\n- summary: Internal business use under plan\n  text: to access the Service and to use the data delivered through it (the “Data”) solely for your internal business\n    purposes and within the scope of your active plan tier.\nprohibited_use:\n- summary: Competing data product\n  text: use the Service to build a directly competing market data product\n- summary: Scraping outside APIs\n  text: scrape, crawl, or use automated means to access the Service outside\
  \ the documented APIs\n- summary: Reverse engineering\n  text: reverse engineer, decompile, disassemble, or otherwise attempt to derive source code, models, or trade secrets\n    from the Service\n- summary: Historical dataset republishing\n  text: store and republish historical Data as a standalone dataset\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: 'Unless your plan or order form expressly authorizes it in writing, you may not : redistribute, resell,\n    sublicense, broadcast, syndicate'\nattribution:\n  required: true\n  text: remove, alter, or obscure any attribution, source identifier, or disclaimer that the Service or the Agreement\n    requires you to display.\ngoverning_law:\n  jurisdiction: Wyoming, United States\n  text: The Agreement is governed by the laws of the State of Wyoming, United States, without regard to its conflict-of-laws\n    principles.\nliability_cap:\n  text: OUR AGGREGATE LIABILITY FOR\
  \ ALL CLAIMS ARISING OUT OF OR RELATING TO THE AGREEMENT OR THE SERVICE WILL NOT\n    EXCEED THE GREATER OF (A) THE AMOUNTS PAID BY YOU TO SALTINGIO FOR THE SERVICE IN THE TWELVE (12) MONTHS IMMEDIATELY\n    PRECEDING THE EVENT GIVING RISE TO THE CLAIM, OR (B) ONE HUNDRED U.S. DOLLARS (US$100).\ntermination_notice:\n  period: 30 days\n  text: We may terminate the Agreement for convenience on 30 days’ notice\nchange_notice:\n  period: 14 days\n  text: Material changes will be communicated through the Service or by email at least 14 days before they take\n    effect\nrate_or_usage_limits_referenced:\n  text: You must not attempt to circumvent rate limits, authentication, quotas, anti-abuse mechanisms, or usage\n    tracking\n"
source_yaml_url: https://artifacts.apis.io/siftingio/terms/siftingio-terms-of-service.yml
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
summary_line: 12 quoted statements, read from SiftingIO's own page on 2026-11-10.
synthetic: false
tags:
- Financial market data
- Stocks/equities
- Foreign Exchange
- Cryptocurrency
- DeFi/on-chain
- Commodities
- SEC Filings
- XBRL
- Fundamentals
- Fintech
- Quant/trading infrastructure
- Real-Time Streaming
- WebSocket
- FIX
- Financial Data
- Market Data
- Stocks
- DeFi
- Real-Time
- REST API
- MCP Server
- Agent-Native
---
