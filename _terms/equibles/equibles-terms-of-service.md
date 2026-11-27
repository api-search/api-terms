---
api_specs:
- filename: equibles-equibles-api-api-openapi.yml
  format: yaml
  label: Equibles Equibles API
  slug: equibles-equibles-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-equibles-api-api-openapi.yml
- filename: equibles-etfs-api-openapi.yml
  format: yaml
  label: Equibles Etfs API
  slug: equibles-etfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-etfs-api-openapi.yml
- filename: equibles-fda-api-openapi.yml
  format: yaml
  label: Equibles Fda API
  slug: equibles-fda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-fda-api-openapi.yml
- filename: equibles-funds-api-openapi.yml
  format: yaml
  label: Equibles Funds API
  slug: equibles-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-funds-api-openapi.yml
- filename: equibles-investment-advisers-api-openapi.yml
  format: yaml
  label: Equibles Investment Advisers API
  slug: equibles-investment-advisers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-investment-advisers-api-openapi.yml
- filename: equibles-ipos-api-openapi.yml
  format: yaml
  label: Equibles Ipos API
  slug: equibles-ipos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-ipos-api-openapi.yml
- filename: equibles-short-interest-api-openapi.yml
  format: yaml
  label: Equibles Short Interest API
  slug: equibles-short-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-short-interest-api-openapi.yml
- filename: equibles-short-volume-api-openapi.yml
  format: yaml
  label: Equibles Short Volume API
  slug: equibles-short-volume-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-short-volume-api-openapi.yml
- filename: equibles-stocks-api-openapi.yml
  format: yaml
  label: Equibles Stocks API
  slug: equibles-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-stocks-api-openapi.yml
claim_count: 11
description: ''
doc:
  attribution:
    required: true
    text: Attribution is a condition of this permission. Wherever you display or present data obtained from the Service, you must identify Equibles as the source of that data, clearly and close to the data itself.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: For a material change affecting an existing paid subscription, we will provide reasonable advance notice by email or through the Service and explain when the change takes effect.
  effective_date: 'Last updated: November 8, 2026'
  governing_law:
    jurisdiction: Portugal
    text: Portuguese law governs these Terms, without regard to conflict-of-law rules.
  liability_cap:
    text: our total aggregate liability for all claims arising in any twelve-month period will not exceed the greater of EUR 100 or the amount you paid Equibles for the Service during the twelve months before the event giving rise to the claim.
  permitted_use:
  - summary: Pro redistribution to end users
    text: While your Pro subscription is active, you may display, share, and otherwise redistribute data obtained from the Service to your end users through a website, software application, or AI agent that you operate, including as part of a paid product.
  - summary: Embedded earnings call widgets
    text: Anyone may place the earnings call widgets we provide on their own website using the embed code we supply, without Pro.
  prohibited_use:
  - summary: Scraping or crawling the website
    text: scrape or crawl the website outside the API, MCP server, or another method we expressly provide;
  - summary: Redistributing data without permission
    text: redistribute, resell, or sublicense data obtained from the Service except as expressly permitted under Section 6 (Pro Distribution Rights)
  - summary: Bulk or programmatic data exposure
    text: You may not expose the data through your own API, data feed, downloadable dataset, database, bulk export, or similar service;
  rate_or_usage_limits_referenced:
    text: API and MCP requests share the applicable daily quota, and ALVIS uses the credit allowances shown for your plan.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: Where reasonable, we will provide notice and an opportunity to cure before termination, but we may act immediately for serious security, legal, fraud, or abuse risks.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Equibles
provenance_date: '2026-11-09'
provider_name: Equibles
provider_slug: equibles
slug: equibles-terms-of-service
source_date: '2026-11-09'
source_filename: equibles-terms-of-service.yml
source_heading: Terms of Service
source_page: https://equibles.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Equibles\naid: equibles\nurl: https://equibles.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: November 8, 2026'\npermitted_use:\n- summary: Pro redistribution to end users\n  text: While your Pro subscription is active, you may display, share, and otherwise redistribute data obtained\n    from the Service to your end users through a website, software application, or AI agent that you operate, including\n    as part of a paid product.\n- summary: Embedded earnings call widgets\n  text: Anyone may place the earnings call widgets we provide on their own website using the embed code\
  \ we supply,\n    without Pro.\nprohibited_use:\n- summary: Scraping or crawling the website\n  text: scrape or crawl the website outside the API, MCP server, or another method we expressly provide;\n- summary: Redistributing data without permission\n  text: redistribute, resell, or sublicense data obtained from the Service except as expressly permitted under Section\n    6 (Pro Distribution Rights)\n- summary: Bulk or programmatic data exposure\n  text: You may not expose the data through your own API, data feed, downloadable dataset, database, bulk export,\n    or similar service;\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: true\n  text: Attribution is a condition of this permission. Wherever you display or present data obtained from the Service,\n    you must identify Equibles as the source of that data, clearly and close to the data itself.\ngoverning_law:\n  jurisdiction: Portugal\n\
  \  text: Portuguese law governs these Terms, without regard to conflict-of-law rules.\nliability_cap:\n  text: our total aggregate liability for all claims arising in any twelve-month period will not exceed the greater\n    of EUR 100 or the amount you paid Equibles for the Service during the twelve months before the event giving\n    rise to the claim.\ntermination_notice:\n  period: null\n  text: Where reasonable, we will provide notice and an opportunity to cure before termination, but we may act immediately\n    for serious security, legal, fraud, or abuse risks.\nchange_notice:\n  period: null\n  text: For a material change affecting an existing paid subscription, we will provide reasonable advance notice\n    by email or through the Service and explain when the change takes effect.\nrate_or_usage_limits_referenced:\n  text: API and MCP requests share the applicable daily quota, and ALVIS uses the credit allowances shown for your\n    plan.\n"
source_yaml_url: https://artifacts.apis.io/equibles/terms/equibles-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from Equibles's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- Data
- Stocks
---
