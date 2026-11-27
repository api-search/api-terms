---
api_specs:
- filename: endzoneapi-com-basic-lookup-api-openapi.yml
  format: yaml
  label: endzoneapi-com Basic lookup API
  slug: endzoneapi-com-basic-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endzoneapi-com/openapi/endzoneapi-com-basic-lookup-api-openapi.yml
- filename: endzoneapi-com-multi-table-api-openapi.yml
  format: yaml
  label: endzoneapi-com Multi Table API
  slug: endzoneapi-com-multi-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endzoneapi-com/openapi/endzoneapi-com-multi-table-api-openapi.yml
- filename: endzoneapi-com-static-reference-api-openapi.yml
  format: yaml
  label: endzoneapi-com Static reference API
  slug: endzoneapi-com-static-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endzoneapi-com/openapi/endzoneapi-com-static-reference-api-openapi.yml
- filename: endzoneapi-com-stats-aggregation-api-openapi.yml
  format: yaml
  label: endzoneapi-com Stats + aggregation API
  slug: endzoneapi-com-stats-aggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endzoneapi-com/openapi/endzoneapi-com-stats-aggregation-api-openapi.yml
- filename: endzoneapi-com-time-series-api-openapi.yml
  format: yaml
  label: endzoneapi-com Time Series API
  slug: endzoneapi-com-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endzoneapi-com/openapi/endzoneapi-com-time-series-api-openapi.yml
claim_count: 15
description: ''
doc:
  attribution:
    required: true
    text: If you republish nflverse data, credit nflverse as its license requires.
  caching:
    max_duration: null
    stance: allowed
    text: and so are storing it, deriving values from it and using it for research or model training
  change_notice:
    period: 30 days
    text: For a material change, we email the address on your account and update the date at the top, at least 30 days before it takes effect.
  effective_date: 'Effective: October 17, 2026'
  governing_law:
    jurisdiction: New York
    text: New York law governs these terms.
  liability_cap:
    text: OUR TOTAL LIABILITY FOR ALL CLAIMS RELATING TO THE SERVICE IS THE GREATER OF WHAT YOU PAID US IN THE 12 MONTHS BEFORE THE EVENT, OR $100.
  permitted_use:
  - summary: Personal, research and commercial apps
    text: You may use the Service for personal projects, research, analysis, and commercial apps, websites and tools you build.
  - summary: Show data to own end users
    text: Showing data, including individual odds, to your own end users in your own app, website or dashboard is fine
  prohibited_use:
  - summary: Resell or redistribute data
    text: resell, repackage or redistribute the data as a standalone product, feed, file, dataset or API
  - summary: Share or sell API keys
    text: share, sell, post or lend your API keys, or let others use your account to avoid paying
  - summary: Circumvent rate limits
    text: get around rate limits, credit metering, quotas or other limits, including by making many accounts
  - summary: Scraping or automated access outside API
    text: scrape the website or use automated access outside the API and MCP server
  - summary: Imply official league data or endorsement
    text: say or suggest that the data is official league data
  rate_or_usage_limits_referenced:
    text: Rate limits and quotas are listed in our documentation and may change; a call that exceeds them may be refused.
  redistribution:
    stance: prohibited
    text: resell, repackage or redistribute the data as a standalone product, feed, file, dataset or API
  termination_notice:
    period: 14 days' email notice
    text: otherwise on 14 days' email notice, or at once if we retire the Service.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: endzoneapi-com
provenance_date: '2026-11-09'
provider_name: endzoneapi-com
provider_slug: endzoneapi-com
slug: endzoneapi-com-terms-of-service
source_date: '2026-11-09'
source_filename: endzoneapi-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://endzoneapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: endzoneapi-com\naid: endzoneapi-com\nurl: https://endzoneapi.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Effective: October 17, 2026'\npermitted_use:\n- summary: Personal, research and commercial apps\n  text: You may use the Service for personal projects, research, analysis, and commercial apps, websites and tools\n    you build.\n- summary: Show data to own end users\n  text: Showing data, including individual odds, to your own end users in your own app, website or dashboard is\n    fine\nprohibited_use:\n- summary: Resell or redistribute data\n  text: resell, repackage or redistribute the data\
  \ as a standalone product, feed, file, dataset or API\n- summary: Share or sell API keys\n  text: share, sell, post or lend your API keys, or let others use your account to avoid paying\n- summary: Circumvent rate limits\n  text: get around rate limits, credit metering, quotas or other limits, including by making many accounts\n- summary: Scraping or automated access outside API\n  text: scrape the website or use automated access outside the API and MCP server\n- summary: Imply official league data or endorsement\n  text: say or suggest that the data is official league data\ncaching:\n  stance: allowed\n  max_duration: null\n  text: and so are storing it, deriving values from it and using it for research or model training\nredistribution:\n  stance: prohibited\n  text: resell, repackage or redistribute the data as a standalone product, feed, file, dataset or API\nattribution:\n  required: true\n  text: If you republish nflverse data, credit nflverse as its license requires.\ngoverning_law:\n\
  \  jurisdiction: New York\n  text: New York law governs these terms.\nliability_cap:\n  text: OUR TOTAL LIABILITY FOR ALL CLAIMS RELATING TO THE SERVICE IS THE GREATER OF WHAT YOU PAID US IN THE 12\n    MONTHS BEFORE THE EVENT, OR $100.\ntermination_notice:\n  period: 14 days' email notice\n  text: otherwise on 14 days' email notice, or at once if we retire the Service.\nchange_notice:\n  period: 30 days\n  text: For a material change, we email the address on your account and update the date at the top, at least 30\n    days before it takes effect.\nrate_or_usage_limits_referenced:\n  text: Rate limits and quotas are listed in our documentation and may change; a call that exceeds them may be refused.\n"
source_yaml_url: https://artifacts.apis.io/endzoneapi-com/terms/endzoneapi-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 15 quoted statements, read from endzoneapi-com's own page on 2026-11-09.
synthetic: false
tags:
- Sports
- Football
- NFL
- Data API
- Odds
- MCP
---
