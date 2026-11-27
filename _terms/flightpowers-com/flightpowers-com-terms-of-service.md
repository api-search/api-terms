---
api_specs:
- filename: flightpowers-com-account-api-openapi.yml
  format: yaml
  label: flightpowers-com Account API
  slug: flightpowers-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightpowers-com/openapi/flightpowers-com-account-api-openapi.yml
- filename: flightpowers-com-flights-api-openapi.yml
  format: yaml
  label: flightpowers-com Flights API
  slug: flightpowers-com-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightpowers-com/openapi/flightpowers-com-flights-api-openapi.yml
- filename: flightpowers-com-hotels-api-openapi.yml
  format: yaml
  label: flightpowers-com Hotels API
  slug: flightpowers-com-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightpowers-com/openapi/flightpowers-com-hotels-api-openapi.yml
- filename: flightpowers-com-verify-api-openapi.yml
  format: yaml
  label: flightpowers-com Verify API
  slug: flightpowers-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightpowers-com/openapi/flightpowers-com-verify-api-openapi.yml
claim_count: 3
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
    period: null
    text: null
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Evaluate demos and free tools
    text: The demos are for humans evaluating the product.
  prohibited_use:
  - summary: Scripting or abusing demo endpoints
    text: Scripting them, rotating IPs around the caps, or using them as a free data feed defeats the reason they exist and will get the caps tightened for everyone.
  rate_or_usage_limits_referenced:
    text: 'they are capped: per-visitor limits, a daily overall budget, and short-lived caching of repeated queries.'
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
name: flightpowers-com
provenance_date: '2026-11-09'
provider_name: flightpowers-com
provider_slug: flightpowers-com
slug: flightpowers-com-terms-of-service
source_date: '2026-11-09'
source_filename: flightpowers-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://flightpowers.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: flightpowers-com\naid: flightpowers-com\nurl: https://flightpowers.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Evaluate demos and free tools\n  text: The demos are for humans evaluating the product.\nprohibited_use:\n- summary: Scripting or abusing demo endpoints\n  text: Scripting them, rotating IPs around the caps, or using them as a free data feed defeats the reason they\n    exist and will get the caps tightened for everyone.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n \
  \ required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: 'they are capped: per-visitor limits, a daily overall budget, and short-lived caching of repeated queries.'\n"
source_yaml_url: https://artifacts.apis.io/flightpowers-com/terms/flightpowers-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- rate_or_usage_limits_referenced
summary_line: 3 quoted statements, read from flightpowers-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Travel
- Data
- Flights
- Hotels
---
