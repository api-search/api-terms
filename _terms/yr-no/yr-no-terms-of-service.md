---
api_specs:
- filename: yr-no-alerts-api-openapi.yml
  format: yaml
  label: Yr Alerts API
  slug: yr-no-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yr-no/openapi/yr-no-alerts-api-openapi.yml
- filename: yr-no-data-api-openapi.yml
  format: yaml
  label: Yr Data API
  slug: yr-no-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yr-no/openapi/yr-no-data-api-openapi.yml
- filename: yr-no-metadata-api-openapi.yml
  format: yaml
  label: Yr Metadata API
  slug: yr-no-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yr-no/openapi/yr-no-metadata-api-openapi.yml
claim_count: 8
description: ''
doc:
  attribution:
    required: true
    text: 'All open data require attribution as specified in the CC BY 4.0 license: You must give appropriate credit, provide a link to the license, and indicate if changes were made.'
  caching:
    max_duration: null
    stance: allowed
    text: Web servers and mobile apps should cache all API responses to avoid repeatedly asking for the same data.
  change_notice:
    period: null
    text: Changes to the terms will be announced on the mailing list
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Open data under CC BY 4.0
    text: All open data require attribution as specified in the CC BY 4.0 license
  prohibited_use:
  - summary: Circumventing rate limits or impersonating clients
    text: trying to circumvent traffic rate limiting measures and/or impersonating traffic from other clients will result in a permanent ban in the use of our services
  - summary: Missing or fake identification
    text: This includes fake or random strings as identification in the User-Agent header.
  rate_or_usage_limits_referenced:
    text: Anything over 20 requests/second per application (total, not per client) requires special agreement.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: If we cannot contact you in case of problems, you risk being blocked without warning.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Yr
provenance_date: '2026-11-10'
provider_name: Yr
provider_slug: yr-no
slug: yr-no-terms-of-service
source_date: '2026-11-10'
source_filename: yr-no-terms-of-service.yml
source_heading: Terms of Service
source_page: https://developer.yr.no/doc/TermsOfService/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Yr\naid: yr-no\nurl: https://developer.yr.no/doc/TermsOfService/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Open data under CC BY 4.0\n  text: All open data require attribution as specified in the CC BY 4.0 license\nprohibited_use:\n- summary: Circumventing rate limits or impersonating clients\n  text: trying to circumvent traffic rate limiting measures and/or impersonating traffic from other clients will\n    result in a permanent ban in the use of our services\n- summary: Missing or fake identification\n  text: This includes fake or random strings as identification in\
  \ the User-Agent header.\ncaching:\n  stance: allowed\n  max_duration: null\n  text: Web servers and mobile apps should cache all API responses to avoid repeatedly asking for the same data.\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: true\n  text: 'All open data require attribution as specified in the CC BY 4.0 license: You must give appropriate credit,\n    provide a link to the license, and indicate if changes were made.'\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: If we cannot contact you in case of problems, you risk being blocked without warning.\nchange_notice:\n  period: null\n  text: Changes to the terms will be announced on the mailing list\nrate_or_usage_limits_referenced:\n  text: Anything over 20 requests/second per application (total, not per client) requires special agreement.\n"
source_yaml_url: https://artifacts.apis.io/yr-no/terms/yr-no-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- attribution
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 8 quoted statements, read from Yr's own page on 2026-11-10.
synthetic: false
tags:
- Weather
- Forecast
- Meteorology
- Climate
- Norway
- Nordic
- Open Data
- Aviation Weather
- Marine Weather
- Alerts
---
