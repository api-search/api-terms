---
api_specs:
- filename: puckapi-com-basic-lookup-api-openapi.yml
  format: yaml
  label: puckapi-com Basic lookup API
  slug: puckapi-com-basic-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puckapi-com/openapi/puckapi-com-basic-lookup-api-openapi.yml
- filename: puckapi-com-model-projections-api-openapi.yml
  format: yaml
  label: puckapi-com Model projections API
  slug: puckapi-com-model-projections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puckapi-com/openapi/puckapi-com-model-projections-api-openapi.yml
- filename: puckapi-com-multi-table-api-openapi.yml
  format: yaml
  label: puckapi-com Multi Table API
  slug: puckapi-com-multi-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puckapi-com/openapi/puckapi-com-multi-table-api-openapi.yml
- filename: puckapi-com-static-reference-api-openapi.yml
  format: yaml
  label: puckapi-com Static reference API
  slug: puckapi-com-static-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puckapi-com/openapi/puckapi-com-static-reference-api-openapi.yml
- filename: puckapi-com-stats-aggregation-api-openapi.yml
  format: yaml
  label: puckapi-com Stats + aggregation API
  slug: puckapi-com-stats-aggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puckapi-com/openapi/puckapi-com-stats-aggregation-api-openapi.yml
- filename: puckapi-com-time-series-api-openapi.yml
  format: yaml
  label: puckapi-com Time Series API
  slug: puckapi-com-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puckapi-com/openapi/puckapi-com-time-series-api-openapi.yml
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
    period: 30 days
    text: For a material change, we email the address on your account and update the date at the top, at least 30 days before it takes effect.
  effective_date: October 17, 2026
  governing_law:
    jurisdiction: New York
    text: New York law governs these terms.
  liability_cap:
    text: OUR TOTAL LIABILITY FOR ALL CLAIMS RELATING TO THE SERVICE IS THE GREATER OF WHAT YOU PAID US IN THE 12 MONTHS BEFORE THE EVENT, OR $100.
  permitted_use:
  - summary: Personal, research, and commercial apps
    text: You may use the Service for personal projects, research, analysis, and commercial apps, websites and tools you build.
  - summary: Show data to own end users
    text: Showing data, including individual odds, to your own end users in your own app, website or dashboard is fine, and so are storing it, deriving values from it and using it for research or model training;
  prohibited_use:
  - summary: No sharing or reselling API keys
    text: 'You may not: share, sell, post or lend your API keys, or let others use your account to avoid paying;'
  - summary: No circumventing rate limits
    text: get around rate limits, credit metering, quotas or other limits, including by making many accounts;
  - summary: No redistribution as standalone product
    text: resell, repackage or redistribute the data as a standalone product, feed, file, dataset or API, or build a service that competes with PuckAPI using our data.
  - summary: No scraping outside API
    text: scrape the website or use automated access outside the API and MCP server;
  rate_or_usage_limits_referenced:
    text: Rate limits and quotas are listed in our documentation and may change; a call that exceeds them may be refused.
  redistribution:
    stance: prohibited
    text: resell, repackage or redistribute the data as a standalone product, feed, file, dataset or API, or build a service that competes with PuckAPI using our data.
  termination_notice:
    period: 14 days
    text: otherwise on 14 days' email notice, or at once if we retire the Service.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: puckapi-com
provenance_date: '2026-11-10'
provider_name: puckapi-com
provider_slug: puckapi-com
slug: puckapi-com-terms-of-service
source_date: '2026-11-10'
source_filename: puckapi-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://puckapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: puckapi-com\naid: puckapi-com\nurl: https://puckapi.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: October 17, 2026\npermitted_use:\n- summary: Personal, research, and commercial apps\n  text: You may use the Service for personal projects, research, analysis, and commercial apps, websites and tools\n    you build.\n- summary: Show data to own end users\n  text: Showing data, including individual odds, to your own end users in your own app, website or dashboard is\n    fine, and so are storing it, deriving values from it and using it for research or model training;\nprohibited_use:\n- summary: No sharing\
  \ or reselling API keys\n  text: 'You may not: share, sell, post or lend your API keys, or let others use your account to avoid paying;'\n- summary: No circumventing rate limits\n  text: get around rate limits, credit metering, quotas or other limits, including by making many accounts;\n- summary: No redistribution as standalone product\n  text: resell, repackage or redistribute the data as a standalone product, feed, file, dataset or API, or build\n    a service that competes with PuckAPI using our data.\n- summary: No scraping outside API\n  text: scrape the website or use automated access outside the API and MCP server;\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: resell, repackage or redistribute the data as a standalone product, feed, file, dataset or API, or build\n    a service that competes with PuckAPI using our data.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: New York\n  text:\
  \ New York law governs these terms.\nliability_cap:\n  text: OUR TOTAL LIABILITY FOR ALL CLAIMS RELATING TO THE SERVICE IS THE GREATER OF WHAT YOU PAID US IN THE 12\n    MONTHS BEFORE THE EVENT, OR $100.\ntermination_notice:\n  period: 14 days\n  text: otherwise on 14 days' email notice, or at once if we retire the Service.\nchange_notice:\n  period: 30 days\n  text: For a material change, we email the address on your account and update the date at the top, at least 30\n    days before it takes effect.\nrate_or_usage_limits_referenced:\n  text: Rate limits and quotas are listed in our documentation and may change; a call that exceeds them may be refused.\n"
source_yaml_url: https://artifacts.apis.io/puckapi-com/terms/puckapi-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from puckapi-com's own page on 2026-11-10.
synthetic: false
tags:
- Sports
- Hockey
- Data
- Statistics
---
