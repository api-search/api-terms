---
api_specs:
- filename: aviationweather-navigational-data-api-openapi.yml
  format: yaml
  label: Aviation Weather Center Navigational Data API
  slug: aviationweather-navigational-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationweather/openapi/aviationweather-navigational-data-api-openapi.yml
- filename: aviationweather-weather-data-api-openapi.yml
  format: yaml
  label: Aviation Weather Center Weather Data API
  slug: aviationweather-weather-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationweather/openapi/aviationweather-weather-data-api-openapi.yml
claim_count: 5
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: unstated
    text: The following files provide access to routinely updated full datasets.
  change_notice:
    period: null
    text: null
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Machine-to-machine access
    text: This service facilitates machine-to-machine access to aviation weather information.
  - summary: Standard clients allowed
    text: Requests may be made using most web browsers, command line utilities, and programming language libraries using modern HTTPS connections.
  prohibited_use:
  - summary: Undocumented query parameters
    text: Undocumented query parameter requests are restricted and will result in an error.
  - summary: No cross-origin requests
    text: Cross-origin resource sharing is not permitted at this time.
  rate_or_usage_limits_referenced:
    text: All requests are rate limited to 100 requests per minute.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Aviation Weather Center
provenance_date: '2026-11-09'
provider_name: Aviation Weather Center
provider_slug: aviationweather
slug: aviationweather-terms-of-service
source_date: '2026-11-09'
source_filename: aviationweather-terms-of-service.yml
source_heading: Terms of Service
source_page: https://aviationweather.gov/data/api/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Aviation Weather Center\naid: aviationweather\nurl: https://aviationweather.gov/data/api/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Machine-to-machine access\n  text: This service facilitates machine-to-machine access to aviation weather information.\n- summary: Standard clients allowed\n  text: Requests may be made using most web browsers, command line utilities, and programming language libraries\n    using modern HTTPS connections.\nprohibited_use:\n- summary: Undocumented query parameters\n  text: Undocumented query parameter requests are restricted and will result\
  \ in an error.\n- summary: No cross-origin requests\n  text: Cross-origin resource sharing is not permitted at this time.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: The following files provide access to routinely updated full datasets.\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: All requests are rate limited to 100 requests per minute.\n"
source_yaml_url: https://artifacts.apis.io/aviationweather/terms/aviationweather-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- rate_or_usage_limits_referenced
summary_line: 5 quoted statements, read from Aviation Weather Center's own page on 2026-11-09.
synthetic: false
tags:
- Aviation
- Weather
- Government
- NOAA
- NWS
- METAR
- TAF
- PIREP
- SIGMET
- AIRMET
- Open Data
- Public APIs
---
