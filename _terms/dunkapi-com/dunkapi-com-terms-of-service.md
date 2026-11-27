---
api_specs:
- filename: dunkapi-com-basic-lookup-api-openapi.yml
  format: yaml
  label: dunkapi-com Basic lookup API
  slug: dunkapi-com-basic-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dunkapi-com/openapi/dunkapi-com-basic-lookup-api-openapi.yml
- filename: dunkapi-com-multi-table-api-openapi.yml
  format: yaml
  label: dunkapi-com Multi Table API
  slug: dunkapi-com-multi-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dunkapi-com/openapi/dunkapi-com-multi-table-api-openapi.yml
- filename: dunkapi-com-static-reference-api-openapi.yml
  format: yaml
  label: dunkapi-com Static reference API
  slug: dunkapi-com-static-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dunkapi-com/openapi/dunkapi-com-static-reference-api-openapi.yml
- filename: dunkapi-com-stats-aggregation-api-openapi.yml
  format: yaml
  label: dunkapi-com Stats + aggregation API
  slug: dunkapi-com-stats-aggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dunkapi-com/openapi/dunkapi-com-stats-aggregation-api-openapi.yml
- filename: dunkapi-com-time-series-api-openapi.yml
  format: yaml
  label: dunkapi-com Time Series API
  slug: dunkapi-com-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dunkapi-com/openapi/dunkapi-com-time-series-api-openapi.yml
claim_count: 13
description: ''
doc:
  attribution:
    required: true
    text: If you republish nflverse data, credit nflverse as its license requires.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: 30 days
    text: For a material change, we email the address on your account and update the date at the top, at least 30 days before it takes effect.
  effective_date: October 17, 2026
  governing_law:
    jurisdiction: New York
    text: New York law governs these terms.
  liability_cap:
    text: OUR TOTAL LIABILITY FOR ALL CLAIMS RELATING TO THE SERVICE IS THE GREATER OF WHAT YOU PAID US IN THE 12 MONTHS BEFORE THE EVENT, OR $100.
  permitted_use:
  - summary: Personal, research, and commercial apps built on the data
    text: You may use the Service for personal projects, research, analysis, and commercial apps, websites and tools you build.
  - summary: Showing data to own end users; storing, deriving, research and model training
    text: Showing data, including individual odds, to your own end users in your own app, website or dashboard is fine, and so are storing it, deriving values from it and using it for research or model training;
  prohibited_use:
  - summary: No reselling or redistributing data as a standalone product
    text: resell, repackage or redistribute the data as a standalone product, feed, file, dataset or API, or build a service that competes with DunkAPI using our data.
  - summary: No raw or bulk odds feeds
    text: redistribute odds, lines or prices as a raw or bulk feed, API, export, file or dataset
  - summary: No scraping outside the API and MCP server
    text: scrape the website or use automated access outside the API and MCP server;
  - summary: No sharing API keys or evading limits
    text: share, sell, post or lend your API keys, or let others use your account to avoid paying; get around rate limits, credit metering, quotas or other limits, including by making many accounts;
  rate_or_usage_limits_referenced:
    text: Rate limits and quotas are listed in our documentation and may change; a call that exceeds them may be refused.
  redistribution:
    stance: prohibited
    text: resell, repackage or redistribute the data as a standalone product, feed, file, dataset or API, or build a service that competes with DunkAPI using our data.
  termination_notice:
    period: 14 days
    text: otherwise on 14 days' email notice, or at once if we retire the Service.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: dunkapi-com
provenance_date: '2026-11-09'
provider_name: dunkapi-com
provider_slug: dunkapi-com
slug: dunkapi-com-terms-of-service
source_date: '2026-11-09'
source_filename: dunkapi-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://dunkapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: dunkapi-com\naid: dunkapi-com\nurl: https://dunkapi.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: October 17, 2026\npermitted_use:\n- summary: Personal, research, and commercial apps built on the data\n  text: You may use the Service for personal projects, research, analysis, and commercial apps, websites and tools\n    you build.\n- summary: Showing data to own end users; storing, deriving, research and model training\n  text: Showing data, including individual odds, to your own end users in your own app, website or dashboard is\n    fine, and so are storing it, deriving values from it and using\
  \ it for research or model training;\nprohibited_use:\n- summary: No reselling or redistributing data as a standalone product\n  text: resell, repackage or redistribute the data as a standalone product, feed, file, dataset or API, or build\n    a service that competes with DunkAPI using our data.\n- summary: No raw or bulk odds feeds\n  text: redistribute odds, lines or prices as a raw or bulk feed, API, export, file or dataset\n- summary: No scraping outside the API and MCP server\n  text: scrape the website or use automated access outside the API and MCP server;\n- summary: No sharing API keys or evading limits\n  text: share, sell, post or lend your API keys, or let others use your account to avoid paying; get around rate\n    limits, credit metering, quotas or other limits, including by making many accounts;\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: resell, repackage or redistribute the data as a standalone product,\
  \ feed, file, dataset or API, or build\n    a service that competes with DunkAPI using our data.\nattribution:\n  required: true\n  text: If you republish nflverse data, credit nflverse as its license requires.\ngoverning_law:\n  jurisdiction: New York\n  text: New York law governs these terms.\nliability_cap:\n  text: OUR TOTAL LIABILITY FOR ALL CLAIMS RELATING TO THE SERVICE IS THE GREATER OF WHAT YOU PAID US IN THE 12\n    MONTHS BEFORE THE EVENT, OR $100.\ntermination_notice:\n  period: 14 days\n  text: otherwise on 14 days' email notice, or at once if we retire the Service.\nchange_notice:\n  period: 30 days\n  text: For a material change, we email the address on your account and update the date at the top, at least 30\n    days before it takes effect.\nrate_or_usage_limits_referenced:\n  text: Rate limits and quotas are listed in our documentation and may change; a call that exceeds them may be refused.\n"
source_yaml_url: https://artifacts.apis.io/dunkapi-com/terms/dunkapi-com-terms-of-service.yml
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
summary_line: 13 quoted statements, read from dunkapi-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Sports
- Basketball
- NBA
- Data
---
