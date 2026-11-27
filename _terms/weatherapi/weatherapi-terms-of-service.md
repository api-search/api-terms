---
api_specs:
- filename: weatherapi-alerts-api-openapi.yml
  format: yaml
  label: WeatherAPI Alerts API
  slug: weatherapi-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherapi/openapi/weatherapi-alerts-api-openapi.yml
- filename: weatherapi-future-api-openapi.yml
  format: yaml
  label: WeatherAPI Future API
  slug: weatherapi-future-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherapi/openapi/weatherapi-future-api-openapi.yml
- filename: weatherapi-geo-api-openapi.yml
  format: yaml
  label: WeatherAPI Geo API
  slug: weatherapi-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherapi/openapi/weatherapi-geo-api-openapi.yml
- filename: weatherapi-history-api-openapi.yml
  format: yaml
  label: WeatherAPI History API
  slug: weatherapi-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherapi/openapi/weatherapi-history-api-openapi.yml
- filename: weatherapi-marine-api-openapi.yml
  format: yaml
  label: WeatherAPI Marine API
  slug: weatherapi-marine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherapi/openapi/weatherapi-marine-api-openapi.yml
- filename: weatherapi-sports-api-openapi.yml
  format: yaml
  label: WeatherAPI Sports API
  slug: weatherapi-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherapi/openapi/weatherapi-sports-api-openapi.yml
- filename: weatherapi-weather-api-openapi.yml
  format: yaml
  label: WeatherAPI Weather API
  slug: weatherapi-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherapi/openapi/weatherapi-weather-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: true
    text: If you are a Free API user then for all uses of the data, you will credit WeatherAPI.com by name or brand logo as the source of the data.
  caching:
    max_duration: 24 hours
    stance: conditional
    text: 'You may cache API responses for performance optimisation subject to the following limits: current conditions data — maximum 60 minutes; forecast data — maximum 24 hours; historical data — no restriction.'
  change_notice:
    period: ninety days
    text: You will receive no less than ninety days notice in writing of any change to your rights to access and/or use the data that is made available through the Services.
  governing_law:
    jurisdiction: England and Wales
    text: shall be governed by and construed in accordance with the law of England and Wales
  liability_cap:
    text: null
  permitted_use:
  - summary: API data use, personal or commercial
    text: You may access, view and make copies of the data in the API for your personal or commercial use
  - summary: Making API data available in apps/services
    text: including making the data in the API available in online and/or mobile applications/services (a single API key/subscription may be used in respect of one online or mobile application/service only)
  prohibited_use:
  - summary: Selling weather data to third parties
    text: You agree not to sell our weather data to any third party.
  - summary: Scraping or bulk extraction beyond plan
    text: Scraping, bulk downloading, or systematic extraction of data beyond your subscribed plan limits.
  - summary: Illegal activity or infrastructure interference
    text: Using the API in any application or service that facilitates illegal activity. Interfering with or disrupting the integrity or performance of the API infrastructure.
  - summary: Reverse engineering
    text: Attempting to reverse-engineer, decompile, or derive source code from the API.
  rate_or_usage_limits_referenced:
    text: Current rate limits by plan are published at weatherapi.com/pricing .
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: WeatherAPI.com reserves the right to modify or terminate any of the Services at any time.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: WeatherAPI
provenance_date: '2026-11-10'
provider_name: WeatherAPI
provider_slug: weatherapi
slug: weatherapi-terms-of-service
source_date: '2026-11-10'
source_filename: weatherapi-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.weatherapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: WeatherAPI\naid: weatherapi\nurl: https://www.weatherapi.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: API data use, personal or commercial\n  text: You may access, view and make copies of the data in the API for your personal or commercial use\n- summary: Making API data available in apps/services\n  text: including making the data in the API available in online and/or mobile applications/services (a single API\n    key/subscription may be used in respect of one online or mobile application/service only)\nprohibited_use:\n- summary: Selling weather data to third\
  \ parties\n  text: You agree not to sell our weather data to any third party.\n- summary: Scraping or bulk extraction beyond plan\n  text: Scraping, bulk downloading, or systematic extraction of data beyond your subscribed plan limits.\n- summary: Illegal activity or infrastructure interference\n  text: Using the API in any application or service that facilitates illegal activity. Interfering with or disrupting\n    the integrity or performance of the API infrastructure.\n- summary: Reverse engineering\n  text: Attempting to reverse-engineer, decompile, or derive source code from the API.\ncaching:\n  stance: conditional\n  max_duration: 24 hours\n  text: 'You may cache API responses for performance optimisation subject to the following limits: current conditions\n    data — maximum 60 minutes; forecast data — maximum 24 hours; historical data — no restriction.'\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: true\n  text: If you are a Free API user then for\
  \ all uses of the data, you will credit WeatherAPI.com by name or brand\n    logo as the source of the data.\ngoverning_law:\n  jurisdiction: England and Wales\n  text: shall be governed by and construed in accordance with the law of England and Wales\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: WeatherAPI.com reserves the right to modify or terminate any of the Services at any time.\nchange_notice:\n  period: ninety days\n  text: You will receive no less than ninety days notice in writing of any change to your rights to access and/or\n    use the data that is made available through the Services.\nrate_or_usage_limits_referenced:\n  text: Current rate limits by plan are published at weatherapi.com/pricing .\n"
source_yaml_url: https://artifacts.apis.io/weatherapi/terms/weatherapi-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- attribution
- governing_law
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from WeatherAPI's own page on 2026-11-10.
synthetic: false
tags:
- Weather
- Forecast
- History
- Marine
- Astronomy
- Geolocation
- Sports
- Alerts
- Public APIs
---
