---
api_specs:
- filename: tradingview-account-api-openapi.yml
  format: yaml
  label: TradingView Account API
  slug: tradingview-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingview/openapi/tradingview-account-api-openapi.yml
- filename: tradingview-authorization-api-openapi.yml
  format: yaml
  label: TradingView Authorization API
  slug: tradingview-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingview/openapi/tradingview-authorization-api-openapi.yml
- filename: tradingview-broker-configuration-api-openapi.yml
  format: yaml
  label: TradingView Broker Configuration API
  slug: tradingview-broker-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingview/openapi/tradingview-broker-configuration-api-openapi.yml
- filename: tradingview-data-integration-api-openapi.yml
  format: yaml
  label: TradingView Data Integration API
  slug: tradingview-data-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingview/openapi/tradingview-data-integration-api-openapi.yml
- filename: tradingview-data-permissions-api-openapi.yml
  format: yaml
  label: TradingView Data Permissions API
  slug: tradingview-data-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingview/openapi/tradingview-data-permissions-api-openapi.yml
- filename: tradingview-market-data-api-openapi.yml
  format: yaml
  label: TradingView Market Data API
  slug: tradingview-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingview/openapi/tradingview-market-data-api-openapi.yml
- filename: tradingview-trading-api-openapi.yml
  format: yaml
  label: TradingView Trading API
  slug: tradingview-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingview/openapi/tradingview-trading-api-openapi.yml
claim_count: 17
description: ''
doc:
  attribution:
    required: true
    text: Attribution must include a reference to TradingView, including, but not limited to, the use cases described herein.
  caching:
    max_duration: null
    stance: prohibited
    text: systematically retrieve, download, scrape, cache or store data or content through the MCP Server to build, supplement or maintain any database, dataset, archive or data feed
  change_notice:
    period: at least 30 days
    text: If a change would negatively affect your use of the MCP Server in more than a minor way, we will notify you at least 30 days in advance
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    source: https://github.com/tradingview/lightweight-charts/blob/master/LICENSE
    text: 8. Limitation of Liability. In no event and under no legal theory, whether in tort (including negligence), contract, or otherwise, unless required by applicable law (such as deliberate and grossly negligent acts) or agreed to in writing, shall any Contributor be liable to You for damages
  permitted_use:
  - summary: Personal or internal business display use of market data
    text: The content and market data provided on the TradingView platform, including but not limited to charts, alerts, webhooks, and any other forms of information, are licensed for exclusive display-only use.
  - summary: Use of snapshots and charts with attribution
    text: TradingView grants all users of tradingview.com, and all other available versions of the site, the ability to use snapshots of TradingView charts in analysis, press releases, books, articles, blog posts and other publications.
  - summary: Personal AI Client exception
    text: you may allow an AI Client that you personally use to process data and content obtained through the MCP Server solely to answer your own requests and to display the results to you in human-readable form.
  - source: https://github.com/tradingview/lightweight-charts/blob/master/LICENSE
    summary: copyright license grant
    text: each Contributor hereby grants to You a perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable copyright license to reproduce, prepare Derivative Works of, publicly display, publicly perform, sublicense, and distribute the Work and such Derivative Works in Source or Object form.
  prohibited_use:
  - summary: Non-display and automated trading use
    text: Such prohibited uses include, but are not limited to, any form of automated trading, automated order generation, price referencing, order verification, algorithmic decision-making, algorithmic trading, smart order routing
  - summary: AI training on platform content
    text: use any content, data, or market data obtained from TradingView or our services, including charts, indicators, scripts, publications, and output from AI Features, to train, fine-tune, test, or improve any artificial intelligence or machine-learning model
  - summary: Automated scraping and data extraction
    text: use any robot, spider, scraper, crawler, data mining tool, or other automated means or similar data gathering and extraction tool to access, monitor, copy, collect, or extract any content, data, or market data from TradingView or our services
  - summary: Commercial use of services and APIs
    text: we do not permit commercial usage of any of our services or APIs.
  - summary: Unsolicited competitor promotion
    text: Unauthorized soliciting on TradingView is strictly prohibited, including advertising, promoting, or otherwise directing users to the products or services of a direct competitor of TradingView
  - source: https://github.com/tradingview/lightweight-charts/blob/master/LICENSE
    summary: no trademark rights
    text: This License does not grant permission to use the trade names, trademarks, service marks, or product names of the Licensor, except as required for reasonable and customary use in describing the origin of the Work and reproducing the content of the NOTICE file.
  rate_or_usage_limits_referenced:
    text: MCP Server access is available only on the subscription plans shown on our Pricing page and is subject to usage limits, including rate limits.
  redistribution:
    stance: prohibited
    text: redistribute, publish, sublicense, sell, resell, or otherwise make available to anyone else any data or content obtained through the MCP Server
  termination_notice:
    period: null
    text: You agree that TradingView may, without prior notice, immediately terminate, limit your access to or suspend your TradingView account
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: TradingView
provenance_date: '2026-11-10'
provider_name: TradingView
provider_slug: tradingview
slug: tradingview-terms-of-service
source_date: '2026-11-10'
source_filename: tradingview-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.tradingview.com/policies/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: TradingView\naid: tradingview\nurl: https://www.tradingview.com/policies/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\n  sources:\n  - https://github.com/tradingview/lightweight-charts/blob/master/LICENSE\n  - https://www.tradingview.com/policies/\neffective_date: null\npermitted_use:\n- summary: Personal or internal business display use of market data\n  text: The content and market data provided on the TradingView platform, including but not limited to charts, alerts,\n    webhooks, and any other forms of information, are licensed for exclusive display-only use.\n- summary: Use of snapshots and charts\
  \ with attribution\n  text: TradingView grants all users of tradingview.com, and all other available versions of the site, the ability\n    to use snapshots of TradingView charts in analysis, press releases, books, articles, blog posts and other publications.\n- summary: Personal AI Client exception\n  text: you may allow an AI Client that you personally use to process data and content obtained through the MCP\n    Server solely to answer your own requests and to display the results to you in human-readable form.\n- summary: copyright license grant\n  text: each Contributor hereby grants to You a perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable\n    copyright license to reproduce, prepare Derivative Works of, publicly display, publicly perform, sublicense,\n    and distribute the Work and such Derivative Works in Source or Object form.\n  source: https://github.com/tradingview/lightweight-charts/blob/master/LICENSE\nprohibited_use:\n- summary: Non-display and automated\
  \ trading use\n  text: Such prohibited uses include, but are not limited to, any form of automated trading, automated order generation,\n    price referencing, order verification, algorithmic decision-making, algorithmic trading, smart order routing\n- summary: AI training on platform content\n  text: use any content, data, or market data obtained from TradingView or our services, including charts, indicators,\n    scripts, publications, and output from AI Features, to train, fine-tune, test, or improve any artificial intelligence\n    or machine-learning model\n- summary: Automated scraping and data extraction\n  text: use any robot, spider, scraper, crawler, data mining tool, or other automated means or similar data gathering\n    and extraction tool to access, monitor, copy, collect, or extract any content, data, or market data from TradingView\n    or our services\n- summary: Commercial use of services and APIs\n  text: we do not permit commercial usage of any of our services or APIs.\n\
  - summary: Unsolicited competitor promotion\n  text: Unauthorized soliciting on TradingView is strictly prohibited, including advertising, promoting, or otherwise\n    directing users to the products or services of a direct competitor of TradingView\n- summary: no trademark rights\n  text: This License does not grant permission to use the trade names, trademarks, service marks, or product names\n    of the Licensor, except as required for reasonable and customary use in describing the origin of the Work and\n    reproducing the content of the NOTICE file.\n  source: https://github.com/tradingview/lightweight-charts/blob/master/LICENSE\ncaching:\n  stance: prohibited\n  max_duration: null\n  text: systematically retrieve, download, scrape, cache or store data or content through the MCP Server to build,\n    supplement or maintain any database, dataset, archive or data feed\nredistribution:\n  stance: prohibited\n  text: redistribute, publish, sublicense, sell, resell, or otherwise make\
  \ available to anyone else any data or\n    content obtained through the MCP Server\nattribution:\n  required: true\n  text: Attribution must include a reference to TradingView, including, but not limited to, the use cases described\n    herein.\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: 8. Limitation of Liability. In no event and under no legal theory, whether in tort (including negligence),\n    contract, or otherwise, unless required by applicable law (such as deliberate and grossly negligent acts) or\n    agreed to in writing, shall any Contributor be liable to You for damages\n  source: https://github.com/tradingview/lightweight-charts/blob/master/LICENSE\ntermination_notice:\n  period: null\n  text: You agree that TradingView may, without prior notice, immediately terminate, limit your access to or suspend\n    your TradingView account\nchange_notice:\n  period: at least 30 days\n  text: If a change would negatively affect your use of the MCP Server\
  \ in more than a minor way, we will notify\n    you at least 30 days in advance\nrate_or_usage_limits_referenced:\n  text: MCP Server access is available only on the subscription plans shown on our Pricing page and is subject to\n    usage limits, including rate limits.\n"
source_yaml_url: https://artifacts.apis.io/tradingview/terms/tradingview-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 17 quoted statements, read from TradingView's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Charts
- Charting Library
- Financial Data
- Market Data
- Widgets
- Trading
- Fintech
- Embeddable Components
---
