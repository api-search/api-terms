---
api_specs:
- filename: scryfall-bulk-data-api-openapi.yml
  format: yaml
  label: Scryfall Bulk Data API
  slug: scryfall-bulk-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scryfall/openapi/scryfall-bulk-data-api-openapi.yml
- filename: scryfall-cards-api-openapi.yml
  format: yaml
  label: Scryfall Cards API
  slug: scryfall-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scryfall/openapi/scryfall-cards-api-openapi.yml
- filename: scryfall-catalogs-api-openapi.yml
  format: yaml
  label: Scryfall Catalogs API
  slug: scryfall-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scryfall/openapi/scryfall-catalogs-api-openapi.yml
- filename: scryfall-migrations-api-openapi.yml
  format: yaml
  label: Scryfall Migrations API
  slug: scryfall-migrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scryfall/openapi/scryfall-migrations-api-openapi.yml
- filename: scryfall-rulings-api-openapi.yml
  format: yaml
  label: Scryfall Rulings API
  slug: scryfall-rulings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scryfall/openapi/scryfall-rulings-api-openapi.yml
- filename: scryfall-sets-api-openapi.yml
  format: yaml
  label: Scryfall Sets API
  slug: scryfall-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scryfall/openapi/scryfall-sets-api-openapi.yml
- filename: scryfall-symbology-api-openapi.yml
  format: yaml
  label: Scryfall Symbology API
  slug: scryfall-symbology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scryfall/openapi/scryfall-symbology-api-openapi.yml
claim_count: 9
description: ''
doc:
  attribution:
    required: true
    text: Do not cover, crop, or clip off the copyright or artist name on card images.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: null
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Free data for Magic software, research, community content
    text: Scryfall provides our card data and image database free of charge for the primary purpose of creating additional Magic software, performing research, or creating community content
  prohibited_use:
  - summary: No paywalling Scryfall data
    text: You may not “paywall” access to Scryfall data.
  - summary: No payment or sign-up requirements for access
    text: You may not require anyone to make payments, take surveys, agree to subscriptions, rate your content, join chat servers, or follow channels in exchange for access to Scryfall data.
  - summary: No repackaging or proxying data
    text: You may not simply repackage, republish, or proxy Scryfall data.
  - summary: No new games or implying other games
    text: 'You may not use Scryfall data to create new games, or to imply the information and images are from any other game besides Magic: The Gathering .'
  - summary: No altering card images
    text: Do not distort, skew, or stretch card images.
  rate_or_usage_limits_referenced:
    text: Endpoints (especially for card data) have specific hard rate limits .
  redistribution:
    stance: prohibited
    text: You may not simply repackage, republish, or proxy Scryfall data.
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Scryfall
provenance_date: '2026-11-10'
provider_name: Scryfall
provider_slug: scryfall
slug: scryfall-terms-of-service
source_date: '2026-11-10'
source_filename: scryfall-terms-of-service.yml
source_heading: Terms of Service
source_page: https://scryfall.com/docs/api
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Scryfall\naid: scryfall\nurl: https://scryfall.com/docs/api\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Free data for Magic software, research, community content\n  text: Scryfall provides our card data and image database free of charge for the primary purpose of creating additional\n    Magic software, performing research, or creating community content\nprohibited_use:\n- summary: No paywalling Scryfall data\n  text: You may not “paywall” access to Scryfall data.\n- summary: No payment or sign-up requirements for access\n  text: You may not require anyone to make payments,\
  \ take surveys, agree to subscriptions, rate your content, join\n    chat servers, or follow channels in exchange for access to Scryfall data.\n- summary: No repackaging or proxying data\n  text: You may not simply repackage, republish, or proxy Scryfall data.\n- summary: No new games or implying other games\n  text: 'You may not use Scryfall data to create new games, or to imply the information and images are from any\n    other game besides Magic: The Gathering .'\n- summary: No altering card images\n  text: Do not distort, skew, or stretch card images.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: You may not simply repackage, republish, or proxy Scryfall data.\nattribution:\n  required: true\n  text: Do not cover, crop, or clip off the copyright or artist name on card images.\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n\
  \  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: Endpoints (especially for card data) have specific hard rate limits .\n"
source_yaml_url: https://artifacts.apis.io/scryfall/terms/scryfall-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from Scryfall's own page on 2026-11-10.
synthetic: false
tags:
- Magic The Gathering
- Card Data
- Open Data
- Free
- Community Funded
- Public APIs
- Gaming
- Card Games
---
