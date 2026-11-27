---
api_specs:
- filename: window-sticker-vin-api-sticker-api-openapi.yml
  format: yaml
  label: Window Sticker VIN API Sticker API
  slug: window-sticker-vin-api-sticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/window-sticker-vin-api/openapi/window-sticker-vin-api-sticker-api-openapi.yml
- filename: window-sticker-vin-api-vin-api-openapi.yml
  format: yaml
  label: Window Sticker VIN API Vin API
  slug: window-sticker-vin-api-vin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/window-sticker-vin-api/openapi/window-sticker-vin-api-vin-api-openapi.yml
claim_count: 8
description: ''
doc:
  attribution:
    required: false
    text: If you build something on the API, a link back to windowsticker.org is appreciated. It isn’t required.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: If these terms change, this page changes with them and gets a new date.
  effective_date: 25 September 2026
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Lawful use of site and API
    text: Use it for anything lawful, and don’t make it worse for the next person.
  prohibited_use:
  - summary: Bulk harvesting of PDFs and VIN scraping
    text: 'Don’t bulk-harvest them: no working through lists of VINs, and no scraping result pages for labels.'
  - summary: Rapid VIN lookups
    text: Please don’t work through VINs at speed.
  - summary: Reselling or paywalling PDFs
    text: Don’t resell them, or put them behind a paywall or a signup form.
  rate_or_usage_limits_referenced:
    text: Each IP address gets 10 requests every 10 seconds under /api/ ; past that, it’s blocked for 10 seconds. /api/v1 and the MCP server also have daily limits, set out on the API page .
  redistribution:
    stance: prohibited
    text: Don’t resell them, or put them behind a paywall or a signup form.
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Window Sticker VIN API
provenance_date: '2026-11-10'
provider_name: Window Sticker VIN API
provider_slug: window-sticker-vin-api
slug: window-sticker-vin-api-terms-of-service
source_date: '2026-11-10'
source_filename: window-sticker-vin-api-terms-of-service.yml
source_heading: Terms of Service
source_page: https://windowsticker.org/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Window Sticker VIN API\naid: window-sticker-vin-api\nurl: https://windowsticker.org/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 25 September 2026\npermitted_use:\n- summary: Lawful use of site and API\n  text: Use it for anything lawful, and don’t make it worse for the next person.\nprohibited_use:\n- summary: Bulk harvesting of PDFs and VIN scraping\n  text: 'Don’t bulk-harvest them: no working through lists of VINs, and no scraping result pages for labels.'\n- summary: Rapid VIN lookups\n  text: Please don’t work through VINs at speed.\n- summary: Reselling or paywalling PDFs\n  text: Don’t resell\
  \ them, or put them behind a paywall or a signup form.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: Don’t resell them, or put them behind a paywall or a signup form.\nattribution:\n  required: false\n  text: If you build something on the API, a link back to windowsticker.org is appreciated. It isn’t required.\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: If these terms change, this page changes with them and gets a new date.\nrate_or_usage_limits_referenced:\n  text: Each IP address gets 10 requests every 10 seconds under /api/ ; past that, it’s blocked for 10 seconds.\n    /api/v1 and the MCP server also have daily limits, set out on the API page .\n"
source_yaml_url: https://artifacts.apis.io/window-sticker-vin-api/terms/window-sticker-vin-api-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- change_notice
- rate_or_usage_limits_referenced
summary_line: 8 quoted statements, read from Window Sticker VIN API's own page on 2026-11-10.
synthetic: false
tags:
- Automotive
- Vehicle Data
- VIN Decoding
- Monroney
- Window sticker
- Government open data
- Auto Retail
- Dealer tooling
---
