---
api_specs:
- filename: ignav-com-airports-api-openapi.yml
  format: yaml
  label: ignav-com Airports API
  slug: ignav-com-airports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignav-com/openapi/ignav-com-airports-api-openapi.yml
- filename: ignav-com-fares-api-openapi.yml
  format: yaml
  label: ignav-com Fares API
  slug: ignav-com-fares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignav-com/openapi/ignav-com-fares-api-openapi.yml
- filename: ignav-com-health-api-openapi.yml
  format: yaml
  label: ignav-com Health API
  slug: ignav-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignav-com/openapi/ignav-com-health-api-openapi.yml
claim_count: 9
description: ''
doc:
  attribution:
    required: false
    text: Ignav requires no attribution, additional permission, or additional fee for these uses.
  caching:
    max_duration: indefinitely
    stance: allowed
    text: You may retain flight and itinerary data returned by the Service, including prices, indefinitely
  change_notice:
    period: null
    text: Material changes will be communicated via email or the website.
  effective_date: October 1, 2026
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: To the maximum extent permitted by law, Ignav is not liable for any indirect, incidental, or consequential damages arising from your use of the Service.
  permitted_use:
  - summary: Lawful use of the Service
    text: You may use the Service for lawful purposes.
  - summary: Retain and reuse returned flight data
    text: You may retain flight and itinerary data returned by the Service, including prices, indefinitely and use, copy, modify, combine, analyze, publish, redistribute, and sell that data for any lawful purpose.
  prohibited_use:
  - summary: Reverse engineering
    text: You may not reverse engineer the Service, resell raw API access, or use it to violate any law or third-party right.
  rate_or_usage_limits_referenced:
    text: Usage beyond the free tier is billed monthly.
  redistribution:
    stance: allowed
    text: use, copy, modify, combine, analyze, publish, redistribute, and sell that data for any lawful purpose.
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: ignav-com
provenance_date: '2026-11-09'
provider_name: ignav-com
provider_slug: ignav-com
slug: ignav-com-terms-of-service
source_date: '2026-11-09'
source_filename: ignav-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://ignav.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: ignav-com\naid: ignav-com\nurl: https://ignav.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: October 1, 2026\npermitted_use:\n- summary: Lawful use of the Service\n  text: You may use the Service for lawful purposes.\n- summary: Retain and reuse returned flight data\n  text: You may retain flight and itinerary data returned by the Service, including prices, indefinitely and use,\n    copy, modify, combine, analyze, publish, redistribute, and sell that data for any lawful purpose.\nprohibited_use:\n- summary: Reverse engineering\n  text: You may not reverse engineer the Service, resell raw API access,\
  \ or use it to violate any law or third-party\n    right.\ncaching:\n  stance: allowed\n  max_duration: indefinitely\n  text: You may retain flight and itinerary data returned by the Service, including prices, indefinitely\nredistribution:\n  stance: allowed\n  text: use, copy, modify, combine, analyze, publish, redistribute, and sell that data for any lawful purpose.\nattribution:\n  required: false\n  text: Ignav requires no attribution, additional permission, or additional fee for these uses.\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: To the maximum extent permitted by law, Ignav is not liable for any indirect, incidental, or consequential\n    damages arising from your use of the Service.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: Material changes will be communicated via email or the website.\nrate_or_usage_limits_referenced:\n  text: Usage beyond the free tier is billed monthly.\n"
source_yaml_url: https://artifacts.apis.io/ignav-com/terms/ignav-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from ignav-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Flights
- Travel
- Pricing
- Data
---
