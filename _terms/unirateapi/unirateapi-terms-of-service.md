---
api_specs:
- filename: unirateapi-commodity-api-openapi.yml
  format: yaml
  label: UniRate API Commodity API
  slug: unirateapi-commodity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unirateapi/openapi/unirateapi-commodity-api-openapi.yml
- filename: unirateapi-currency-api-openapi.yml
  format: yaml
  label: UniRate API Currency API
  slug: unirateapi-currency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unirateapi/openapi/unirateapi-currency-api-openapi.yml
- filename: unirateapi-historical-currency-api-openapi.yml
  format: yaml
  label: UniRate API Historical Currency API
  slug: unirateapi-historical-currency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unirateapi/openapi/unirateapi-historical-currency-api-openapi.yml
- filename: unirateapi-vat-rates-api-openapi.yml
  format: yaml
  label: UniRate API VAT Rates API
  slug: unirateapi-vat-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unirateapi/openapi/unirateapi-vat-rates-api-openapi.yml
claim_count: 6
description: ''
doc:
  attribution:
    required: true
    text: You must include attribution on any pages or applications where you display exchange rates obtained from our service.
  caching:
    max_duration: null
    stance: allowed
    text: You are welcome to cache our response data and utilize it for both personal and commercial currency conversion applications.
  change_notice:
    period: null
    text: null
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Cache and use data in currency conversion apps
    text: You are welcome to cache our response data and utilize it for both personal and commercial currency conversion applications.
  prohibited_use:
  - summary: Redistribution or resale of data
    text: redistribution or resale of our data to third parties is strictly prohibited.
  - summary: Redistributing displayed information
    text: You must not redistribute information displayed on or provided by UniRateAPI.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: redistribution or resale of our data to third parties is strictly prohibited.
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: UniRate API
provenance_date: '2026-11-10'
provider_name: UniRate API
provider_slug: unirateapi
slug: unirateapi-terms-of-service
source_date: '2026-11-10'
source_filename: unirateapi-terms-of-service.yml
source_heading: Terms of Service
source_page: https://unirateapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: UniRate API\naid: unirateapi\nurl: https://unirateapi.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Cache and use data in currency conversion apps\n  text: You are welcome to cache our response data and utilize it for both personal and commercial currency conversion\n    applications.\nprohibited_use:\n- summary: Redistribution or resale of data\n  text: redistribution or resale of our data to third parties is strictly prohibited.\n- summary: Redistributing displayed information\n  text: You must not redistribute information displayed on or provided by UniRateAPI.\n\
  caching:\n  stance: allowed\n  max_duration: null\n  text: You are welcome to cache our response data and utilize it for both personal and commercial currency conversion\n    applications.\nredistribution:\n  stance: prohibited\n  text: redistribution or resale of our data to third parties is strictly prohibited.\nattribution:\n  required: true\n  text: You must include attribution on any pages or applications where you display exchange rates obtained from\n    our service.\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/unirateapi/terms/unirateapi-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
summary_line: 6 quoted statements, read from UniRate API's own page on 2026-11-10.
synthetic: false
tags:
- Currency
- Exchange Rates
- Foreign Exchange
- Currency Conversion
- VAT
- Finance
- Financial Data
---
