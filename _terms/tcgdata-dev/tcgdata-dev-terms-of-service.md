---
api_specs:
- filename: tcgdata-dev-account-api-openapi.yml
  format: yaml
  label: tcgdata-dev Account API
  slug: tcgdata-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tcgdata-dev/openapi/tcgdata-dev-account-api-openapi.yml
- filename: tcgdata-dev-cards-api-openapi.yml
  format: yaml
  label: tcgdata-dev Cards API
  slug: tcgdata-dev-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tcgdata-dev/openapi/tcgdata-dev-cards-api-openapi.yml
- filename: tcgdata-dev-catalogue-api-openapi.yml
  format: yaml
  label: tcgdata-dev Catalogue API
  slug: tcgdata-dev-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tcgdata-dev/openapi/tcgdata-dev-catalogue-api-openapi.yml
- filename: tcgdata-dev-history-api-openapi.yml
  format: yaml
  label: tcgdata-dev History API
  slug: tcgdata-dev-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tcgdata-dev/openapi/tcgdata-dev-history-api-openapi.yml
- filename: tcgdata-dev-images-api-openapi.yml
  format: yaml
  label: tcgdata-dev Images API
  slug: tcgdata-dev-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tcgdata-dev/openapi/tcgdata-dev-images-api-openapi.yml
- filename: tcgdata-dev-japanese-catalogue-api-openapi.yml
  format: yaml
  label: tcgdata-dev Japanese catalogue API
  slug: tcgdata-dev-japanese-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tcgdata-dev/openapi/tcgdata-dev-japanese-catalogue-api-openapi.yml
- filename: tcgdata-dev-prices-api-openapi.yml
  format: yaml
  label: tcgdata-dev Prices API
  slug: tcgdata-dev-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tcgdata-dev/openapi/tcgdata-dev-prices-api-openapi.yml
- filename: tcgdata-dev-readable-urls-api-openapi.yml
  format: yaml
  label: tcgdata-dev Readable URLs API
  slug: tcgdata-dev-readable-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tcgdata-dev/openapi/tcgdata-dev-readable-urls-api-openapi.yml
claim_count: 11
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: 24 hours
    stance: allowed
    text: You may cache prices for up to 24 hours to serve your users.
  change_notice:
    period: 14 days
    text: If we change these terms materially, we'll email you at least 14 days in advance.
  effective_date: Updated 8 October 2026
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: To the maximum extent permitted by law, our total liability is limited to the amount you paid us in the 12 months before the claim.
  permitted_use:
  - summary: Free test account use
    text: After account verification, eligible accounts receive a one-time free test with 500 admitted API calls, valid for 30 days from activation.
  - summary: Server-side image download and caching
    text: Download images server-side with your API key and cache them within your application.
  prohibited_use:
  - summary: Circumventing limits or reselling raw API access
    text: Don't try to circumvent these limits or resell raw access to the API.
  - summary: Exposing API keys publicly
    text: Never embed an API key in a public image URL or expose it in browser code.
  - summary: Multiple accounts to evade test
    text: Creating another account to evade the test allowance is not permitted.
  rate_or_usage_limits_referenced:
    text: Plans have monthly, daily and per-minute request limits shared across all API keys and games.
  redistribution:
    stance: conditional
    text: Bulk exports are for internal use within your product.
  termination_notice:
    period: null
    text: cancel at the end of the current paid period.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: tcgdata-dev
provenance_date: '2026-11-10'
provider_name: tcgdata-dev
provider_slug: tcgdata-dev
slug: tcgdata-dev-terms-of-service
source_date: '2026-11-10'
source_filename: tcgdata-dev-terms-of-service.yml
source_heading: Terms of Service
source_page: https://tcgdata.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: tcgdata-dev\naid: tcgdata-dev\nurl: https://tcgdata.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Updated 8 October 2026\npermitted_use:\n- summary: Free test account use\n  text: After account verification, eligible accounts receive a one-time free test with 500 admitted API calls,\n    valid for 30 days from activation.\n- summary: Server-side image download and caching\n  text: Download images server-side with your API key and cache them within your application.\nprohibited_use:\n- summary: Circumventing limits or reselling raw API access\n  text: Don't try to circumvent these limits or resell\
  \ raw access to the API.\n- summary: Exposing API keys publicly\n  text: Never embed an API key in a public image URL or expose it in browser code.\n- summary: Multiple accounts to evade test\n  text: Creating another account to evade the test allowance is not permitted.\ncaching:\n  stance: allowed\n  max_duration: 24 hours\n  text: You may cache prices for up to 24 hours to serve your users.\nredistribution:\n  stance: conditional\n  text: Bulk exports are for internal use within your product.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: To the maximum extent permitted by law, our total liability is limited to the amount you paid us in the\n    12 months before the claim.\ntermination_notice:\n  period: null\n  text: cancel at the end of the current paid period.\nchange_notice:\n  period: 14 days\n  text: If we change these terms materially, we'll email you at least 14 days in advance.\nrate_or_usage_limits_referenced:\n\
  \  text: Plans have monthly, daily and per-minute request limits shared across all API keys and games.\n"
source_yaml_url: https://artifacts.apis.io/tcgdata-dev/terms/tcgdata-dev-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from tcgdata-dev's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Trading Cards
- Pricing
- Europe
---
