---
api_specs:
- filename: atmospore-pollen-forecasts-pollen-api-openapi.yml
  format: yaml
  label: Atmospore Pollen Forecasts Pollen API
  slug: atmospore-pollen-forecasts-pollen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atmospore-pollen-forecasts/openapi/atmospore-pollen-forecasts-pollen-api-openapi.yml
- filename: atmospore-pollen-forecasts-pollen-area-api-openapi.yml
  format: yaml
  label: Atmospore Pollen Forecasts Pollen Area API
  slug: atmospore-pollen-forecasts-pollen-area-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atmospore-pollen-forecasts/openapi/atmospore-pollen-forecasts-pollen-area-api-openapi.yml
- filename: atmospore-pollen-forecasts-pollen-top-api-openapi.yml
  format: yaml
  label: Atmospore Pollen Forecasts Pollen Top API
  slug: atmospore-pollen-forecasts-pollen-top-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atmospore-pollen-forecasts/openapi/atmospore-pollen-forecasts-pollen-top-api-openapi.yml
- filename: atmospore-pollen-forecasts-species-api-openapi.yml
  format: yaml
  label: Atmospore Pollen Forecasts Species API
  slug: atmospore-pollen-forecasts-species-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atmospore-pollen-forecasts/openapi/atmospore-pollen-forecasts-species-api-openapi.yml
claim_count: 15
description: ''
doc:
  attribution:
    required: true
    text: Applications and websites displaying Atmospore data must include a visible link back to atmospore.com
  caching:
    max_duration: 24 hours
    stance: conditional
    text: You may cache API responses locally for up to 24 hours to improve performance. Longer-term storage requires a separate agreement.
  change_notice:
    period: null
    text: If any major changes are on the horizon, we'll do our best to keep you informed in advance.
  effective_date: '2025-01-10'
  governing_law:
    jurisdiction: Norway
    text: These Terms are governed by the laws of Norway.
  liability_cap:
    text: Atmospore is not liable for indirect or consequential losses.
  permitted_use:
  - summary: Build products and features on API data
    text: Building products and features on top of the data is encouraged.
  - summary: Display forecast on a map in app or website
    text: Map tiles (/v1/map-tiles) are for displaying the forecast on a map in your app or website.
  - source: https://github.com/atmospore/atmospore-mcp/blob/main/LICENSE
    summary: use, copy, modify, merge, publish, distribute, sell
    text: to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software
  prohibited_use:
  - summary: ML/AI training or evaluation without agreement
    text: You may not use API data to train, fine-tune, or evaluate machine learning or AI models without prior written agreement.
  - summary: Resale or sublicensing of raw API data
    text: You may not resell, sublicense, or redistribute raw API data to third parties.
  - summary: Bulk extraction of map tiles
    text: You may not extract, scrape or decode tile contents in bulk to store, resell or rebuild the forecast data, or use tiles as a substitute for the API's point data.
  - summary: Scraping, spamming, reverse-engineering
    text: Please use Atmospore responsibly—no scraping, spamming, or reverse-engineering.
  rate_or_usage_limits_referenced:
    text: Each plan comes with its own usage limits, which help us maintain a fast and stable experience for everyone.
  redistribution:
    stance: prohibited
    text: You may not resell, sublicense, or redistribute raw API data to third parties.
  termination_notice:
    period: null
    text: You can cancel your plan at any time.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Atmospore Pollen Forecasts
provenance_date: '2026-11-09'
provider_name: Atmospore Pollen Forecasts
provider_slug: atmospore-pollen-forecasts
slug: atmospore-pollen-forecasts-terms-of-service
source_date: '2026-11-09'
source_filename: atmospore-pollen-forecasts-terms-of-service.yml
source_heading: Terms of Service
source_page: https://atmospore.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Atmospore Pollen Forecasts\naid: atmospore-pollen-forecasts\nurl: https://atmospore.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://atmospore.com/terms-of-service\n  - https://github.com/atmospore/atmospore-mcp/blob/main/LICENSE\neffective_date: '2025-01-10'\npermitted_use:\n- summary: Build products and features on API data\n  text: Building products and features on top of the data is encouraged.\n- summary: Display forecast on a map in app or website\n  text: Map tiles (/v1/map-tiles) are for displaying the forecast on a map in your app or website.\n- summary: use, copy, modify,\
  \ merge, publish, distribute, sell\n  text: to deal in the Software without restriction, including without limitation the rights to use, copy, modify,\n    merge, publish, distribute, sublicense, and/or sell copies of the Software\n  source: https://github.com/atmospore/atmospore-mcp/blob/main/LICENSE\nprohibited_use:\n- summary: ML/AI training or evaluation without agreement\n  text: You may not use API data to train, fine-tune, or evaluate machine learning or AI models without prior written\n    agreement.\n- summary: Resale or sublicensing of raw API data\n  text: You may not resell, sublicense, or redistribute raw API data to third parties.\n- summary: Bulk extraction of map tiles\n  text: You may not extract, scrape or decode tile contents in bulk to store, resell or rebuild the forecast data,\n    or use tiles as a substitute for the API's point data.\n- summary: Scraping, spamming, reverse-engineering\n  text: Please use Atmospore responsibly—no scraping, spamming, or reverse-engineering.\n\
  caching:\n  stance: conditional\n  max_duration: 24 hours\n  text: You may cache API responses locally for up to 24 hours to improve performance. Longer-term storage requires\n    a separate agreement.\nredistribution:\n  stance: prohibited\n  text: You may not resell, sublicense, or redistribute raw API data to third parties.\nattribution:\n  required: true\n  text: Applications and websites displaying Atmospore data must include a visible link back to atmospore.com\ngoverning_law:\n  jurisdiction: Norway\n  text: These Terms are governed by the laws of Norway.\nliability_cap:\n  text: Atmospore is not liable for indirect or consequential losses.\ntermination_notice:\n  period: null\n  text: You can cancel your plan at any time.\nchange_notice:\n  period: null\n  text: If any major changes are on the horizon, we'll do our best to keep you informed in advance.\nrate_or_usage_limits_referenced:\n  text: Each plan comes with its own usage limits, which help us maintain a fast and stable\
  \ experience for everyone.\n"
source_yaml_url: https://artifacts.apis.io/atmospore-pollen-forecasts/terms/atmospore-pollen-forecasts-terms-of-service.yml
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
summary_line: 15 quoted statements, read from Atmospore Pollen Forecasts's own page on 2026-11-09.
synthetic: false
tags:
- Weather
- Pollen
- Allergy
- Environmental Data
- Health
- Geospatial
- Forecasting
- Smart Home
- MCP
- OpenAPI
- Norway
- Climate
---
