---
api_specs:
- filename: legendtrade-ws-asyncapi.yml
  format: yaml
  label: Legend WebSocket API
  slug: websocket
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/legendtrade/asyncapi/legendtrade-ws-asyncapi.yml
- filename: legendtrade-health-api-openapi.yml
  format: yaml
  label: LegendTrade Health API
  slug: legendtrade-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legendtrade/openapi/legendtrade-health-api-openapi.yml
- filename: legendtrade-info-api-openapi.yml
  format: yaml
  label: LegendTrade Info API
  slug: legendtrade-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legendtrade/openapi/legendtrade-info-api-openapi.yml
- filename: legendtrade-market-data-api-openapi.yml
  format: yaml
  label: LegendTrade Market Data API
  slug: legendtrade-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legendtrade/openapi/legendtrade-market-data-api-openapi.yml
- filename: legendtrade-wallets-api-openapi.yml
  format: yaml
  label: LegendTrade Wallets API
  slug: legendtrade-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legendtrade/openapi/legendtrade-wallets-api-openapi.yml
claim_count: 11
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
    text: the Company reserves the right to modify these Terms at any time , at the Company’s sole discretion. Any changes will take effect immediately upon posting on the Platform.
  effective_date: 'Last Updated : November 6, 2026'
  governing_law:
    jurisdiction: Panama
    text: These Terms shall be governed by and construed in accordance with the laws of Repuplic of Panama, without regard to its conflict of law provisions.
  liability_cap:
    text: COMPANY’S TOTAL LIABILITY FOR ANY CLAIMS ARISING FROM OR RELATED TO THESE TERMS OR THE SERVICES IS LIMITED TO THE AMOUNT THE USER PAID COMPANY FOR THE SERVICES AND ACCESS TO THE PLATFORM IN THE SIX MONTHS PRECEDING THE CLAIM
  permitted_use:
  - summary: Limited personal or internal business license
    text: the Company grants User a limited, revocable, non-exclusive, non-transferable, and non-sublicensable license to access and use the Services and Platform
  prohibited_use:
  - summary: Automated access without consent
    text: use automated tools, bots, or scripts to access the Platform without Company's express written consent
  - summary: Scraping or data mining
    text: use scraping or data-mining techniques except as expressly permitted under an applicable plan
  - summary: Market manipulation and fraud
    text: use the Services or Platform for market manipulation (such as pump and dump schemes, wash trading, self- trading, front running, quote stuffing, and spoofing or layering, regardless of whether prohibited by law), fraud, or other deceptive, misleading, or manipulative activity
  - summary: Resale or sublicensing
    text: resell, sublicense, assign, or otherwise transfer rights to the Services without prior written consent
  rate_or_usage_limits_referenced:
    text: access or use the Services to circumvent fees, quotas, or usage limits
  redistribution:
    stance: prohibited
    text: copy, modify, distribute, create derivative works of, alter, tamper with, or repair the Services or Services Materials
  termination_notice:
    period: null
    text: These Terms commence upon User’s first access to or use of Platform and continue until terminated by Company or User without notice.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: LegendTrade
provenance_date: '2026-11-09'
provider_name: LegendTrade
provider_slug: legendtrade
slug: legendtrade-terms-of-service
source_date: '2026-11-09'
source_filename: legendtrade-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.legend.trade/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: LegendTrade\naid: legendtrade\nurl: https://www.legend.trade/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last Updated : November 6, 2026'\npermitted_use:\n- summary: Limited personal or internal business license\n  text: the Company grants User a limited, revocable, non-exclusive, non-transferable, and non-sublicensable license\n    to access and use the Services and Platform\nprohibited_use:\n- summary: Automated access without consent\n  text: use automated tools, bots, or scripts to access the Platform without Company's express written consent\n- summary: Scraping or data mining\n  text: use scraping\
  \ or data-mining techniques except as expressly permitted under an applicable plan\n- summary: Market manipulation and fraud\n  text: use the Services or Platform for market manipulation (such as pump and dump schemes, wash trading, self-\n    trading, front running, quote stuffing, and spoofing or layering, regardless of whether prohibited by law),\n    fraud, or other deceptive, misleading, or manipulative activity\n- summary: Resale or sublicensing\n  text: resell, sublicense, assign, or otherwise transfer rights to the Services without prior written consent\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: copy, modify, distribute, create derivative works of, alter, tamper with, or repair the Services or Services\n    Materials\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Panama\n  text: These Terms shall be governed by and construed in accordance with the laws of Repuplic of Panama, without\n\
  \    regard to its conflict of law provisions.\nliability_cap:\n  text: COMPANY’S TOTAL LIABILITY FOR ANY CLAIMS ARISING FROM OR RELATED TO THESE TERMS OR THE SERVICES IS LIMITED\n    TO THE AMOUNT THE USER PAID COMPANY FOR THE SERVICES AND ACCESS TO THE PLATFORM IN THE SIX MONTHS PRECEDING\n    THE CLAIM\ntermination_notice:\n  period: null\n  text: These Terms commence upon User’s first access to or use of Platform and continue until terminated by Company\n    or User without notice.\nchange_notice:\n  period: null\n  text: the Company reserves the right to modify these Terms at any time , at the Company’s sole discretion. Any\n    changes will take effect immediately upon posting on the Platform.\nrate_or_usage_limits_referenced:\n  text: access or use the Services to circumvent fees, quotas, or usage limits\n"
source_yaml_url: https://artifacts.apis.io/legendtrade/terms/legendtrade-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from LegendTrade's own page on 2026-11-09.
synthetic: false
tags:
- Company
- DeFi
- Trading
- Cryptocurrency
- Perpetual Futures
- Social Trading
- Copy Trading
- Market Data
- Hyperliquid
- WebSocket
- Real-Time
---
