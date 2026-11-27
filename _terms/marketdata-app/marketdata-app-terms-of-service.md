---
api_specs:
- filename: marketdata-app-indices-api-openapi.yml
  format: yaml
  label: Market Data Indices API
  slug: marketdata-app-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketdata-app/openapi/marketdata-app-indices-api-openapi.yml
- filename: marketdata-app-markets-api-openapi.yml
  format: yaml
  label: Market Data Markets API
  slug: marketdata-app-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketdata-app/openapi/marketdata-app-markets-api-openapi.yml
- filename: marketdata-app-options-api-openapi.yml
  format: yaml
  label: Market Data Options API
  slug: marketdata-app-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketdata-app/openapi/marketdata-app-options-api-openapi.yml
- filename: marketdata-app-stocks-api-openapi.yml
  format: yaml
  label: Market Data Stocks API
  slug: marketdata-app-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketdata-app/openapi/marketdata-app-stocks-api-openapi.yml
claim_count: 14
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
    period: 30 days
    text: If you are a current customer and have an existing subscription, the new Terms of Service will be effective 30 days after their posting on this webpage.
  effective_date: 'Last Updated: November 6, 2026'
  governing_law:
    jurisdiction: Argentina
    text: This Agreement, its interpretation, performance, enforcement, and any disputes arising out of or relating to this Agreement, including any Arbitration, will be governed by and construed in accordance with the laws of the Republic of Argentina
  liability_cap:
    text: ANY LIABILITY STEMMING FROM OR CONNECTED TO THIS AGREEMENT, THE DATA, OR ANY RESOURCES, REGARDLESS OF THE BASIS OF LIABILITY, WILL UNDER NO CIRCUMSTANCES SURPASS THE CUMULATIVE TOTAL OF FEES PAID OR DUE BY THE CUSTOMER UNDER THIS AGREEMENT DURING THE CONTRACT PERIOD THAT LED UP TO THE INCIDENT THAT INITIATED THE CLAIM.
  permitted_use:
  - summary: Personal non-professional use of data under limited license
    text: Market Data grants you a limited, non-exclusive, non-transferrable, non-sublicensable license to access and use our data on an unlimited number of computers and mobile devices that you own or control for your own personal non-professional use.
  - summary: Automated use of public API and SDKs
    text: You may automate your use of the public API and our SDKs, and you may use our Sheets formulas.
  - summary: Storage of downloaded data
    text: You may store, use and back up the data on any computer or device that you own or control.
  prohibited_use:
  - summary: Selling or redistributing data
    text: You may not sell, resell, retransmit, or redistribute or make our data or any third-party data available to anyone.
  - summary: Distributing data programmatically
    text: You may not distribute the data programmatically as a data feed, an API, or an export file.
  - summary: Building a copy of the database
    text: Download and keep data for all or nearly all the stocks, options or funds that we cover, to build a copy of our database.
  - summary: Scraping website or tools
    text: You may not use automated tools to collect market data, such as prices, quotes, option chains or Greeks, from our website, the dashboard, the Sheets add-on or our web tools.
  - summary: Reverse engineering
    text: You will not, nor allow any third party to, translate, reverse engineer, decompile or disassemble our servers, website, dashboard or Sheets add-on, or take any other steps intended to produce their source code.
  - summary: Sharing storage access
    text: A shared folder, a public link, or an account that another person can open is sharing, and sharing is not allowed.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: You may not sell, resell, retransmit, or redistribute or make our data or any third-party data available to anyone.
  termination_notice:
    period: null
    text: We may terminate this Agreement at any time for any reason or no reason immediately upon notice to you.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Market Data
provenance_date: '2026-11-10'
provider_name: Market Data
provider_slug: marketdata-app
slug: marketdata-app-terms-of-service
source_date: '2026-11-10'
source_filename: marketdata-app-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.marketdata.app/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Market Data\naid: marketdata-app\nurl: https://www.marketdata.app/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last Updated: November 6, 2026'\npermitted_use:\n- summary: Personal non-professional use of data under limited license\n  text: Market Data grants you a limited, non-exclusive, non-transferrable, non-sublicensable license to access\n    and use our data on an unlimited number of computers and mobile devices that you own or control for your own\n    personal non-professional use.\n- summary: Automated use of public API and SDKs\n  text: You may automate your use of the public API and our\
  \ SDKs, and you may use our Sheets formulas.\n- summary: Storage of downloaded data\n  text: You may store, use and back up the data on any computer or device that you own or control.\nprohibited_use:\n- summary: Selling or redistributing data\n  text: You may not sell, resell, retransmit, or redistribute or make our data or any third-party data available\n    to anyone.\n- summary: Distributing data programmatically\n  text: You may not distribute the data programmatically as a data feed, an API, or an export file.\n- summary: Building a copy of the database\n  text: Download and keep data for all or nearly all the stocks, options or funds that we cover, to build a copy\n    of our database.\n- summary: Scraping website or tools\n  text: You may not use automated tools to collect market data, such as prices, quotes, option chains or Greeks,\n    from our website, the dashboard, the Sheets add-on or our web tools.\n- summary: Reverse engineering\n  text: You will not, nor allow any third\
  \ party to, translate, reverse engineer, decompile or disassemble our servers,\n    website, dashboard or Sheets add-on, or take any other steps intended to produce their source code.\n- summary: Sharing storage access\n  text: A shared folder, a public link, or an account that another person can open is sharing, and sharing is not\n    allowed.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: You may not sell, resell, retransmit, or redistribute or make our data or any third-party data available\n    to anyone.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Argentina\n  text: This Agreement, its interpretation, performance, enforcement, and any disputes arising out of or relating\n    to this Agreement, including any Arbitration, will be governed by and construed in accordance with the laws\n    of the Republic of Argentina\nliability_cap:\n  text: ANY LIABILITY STEMMING FROM OR CONNECTED\
  \ TO THIS AGREEMENT, THE DATA, OR ANY RESOURCES, REGARDLESS OF THE\n    BASIS OF LIABILITY, WILL UNDER NO CIRCUMSTANCES SURPASS THE CUMULATIVE TOTAL OF FEES PAID OR DUE BY THE CUSTOMER\n    UNDER THIS AGREEMENT DURING THE CONTRACT PERIOD THAT LED UP TO THE INCIDENT THAT INITIATED THE CLAIM.\ntermination_notice:\n  period: null\n  text: We may terminate this Agreement at any time for any reason or no reason immediately upon notice to you.\nchange_notice:\n  period: 30 days\n  text: If you are a current customer and have an existing subscription, the new Terms of Service will be effective\n    30 days after their posting on this webpage.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/marketdata-app/terms/marketdata-app-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
summary_line: 14 quoted statements, read from Market Data's own page on 2026-11-10.
synthetic: false
tags:
- Market Data
- Financial Data
- Stocks
- Options
- Indices
- Real-Time Data
- Historical Data
- Quotes
---
