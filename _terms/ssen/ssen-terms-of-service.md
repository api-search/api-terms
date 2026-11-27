---
api_specs:
- filename: ssen-catalog-api-openapi.yml
  format: yaml
  label: Scottish and Southern Electricity Networks Catalog API
  slug: ssen-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssen/openapi/ssen-catalog-api-openapi.yml
- filename: ssen-dataset-api-openapi.yml
  format: yaml
  label: Scottish and Southern Electricity Networks Dataset API
  slug: ssen-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ssen/openapi/ssen-dataset-api-openapi.yml
claim_count: 4
description: ''
doc:
  attribution:
    required: true
    text: Attribution when using SSEN Distribution’s Data, should be visible as below;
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
    text: We do not accept responsibility for any errors or omissions in the information and data or for any results obtained, decisions made or actions taken following review and use of this information and data.
  permitted_use:
  - summary: Use subject to dataset licence
    text: You can use data from the SSEN Distribution Data Portal if you commit to the terms of the individual dataset licence.
  prohibited_use:
  - summary: Logo use prohibited
    text: The use of the SSEN Distribution logo is strictly prohibited.
  rate_or_usage_limits_referenced:
    text: null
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
name: Scottish and Southern Electricity Networks
provenance_date: '2026-11-10'
provider_name: Scottish and Southern Electricity Networks
provider_slug: ssen
slug: ssen-terms-of-service
source_date: '2026-11-10'
source_filename: ssen-terms-of-service.yml
source_heading: Terms of Service
source_page: https://data.ssen.co.uk/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Scottish and Southern Electricity Networks\naid: ssen\nurl: https://data.ssen.co.uk/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Use subject to dataset licence\n  text: You can use data from the SSEN Distribution Data Portal if you commit to the terms of the individual dataset\n    licence.\nprohibited_use:\n- summary: Logo use prohibited\n  text: The use of the SSEN Distribution logo is strictly prohibited.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: true\n\
  \  text: Attribution when using SSEN Distribution’s Data, should be visible as below;\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: We do not accept responsibility for any errors or omissions in the information and data or for any results\n    obtained, decisions made or actions taken following review and use of this information and data.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/ssen/terms/ssen-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- attribution
- liability_cap
summary_line: 4 quoted statements, read from Scottish and Southern Electricity Networks's own page on 2026-11-10.
synthetic: false
tags:
- Energy
- United Kingdom
- Utilities
- Electricity
- Grid
- Distribution Network Operator
- Transmission
- Smart Metering
- Open Data
- Flexibility
- Renewables
- DER
---
