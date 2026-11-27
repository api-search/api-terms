---
api_specs:
- filename: chicago-transit-authority-arrivals-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority Arrivals API
  slug: chicago-transit-authority-arrivals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-arrivals-api-openapi.yml
- filename: chicago-transit-authority-bulletins-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority Bulletins API
  slug: chicago-transit-authority-bulletins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-bulletins-api-openapi.yml
- filename: chicago-transit-authority-follow-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority Follow API
  slug: chicago-transit-authority-follow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-follow-api-openapi.yml
- filename: chicago-transit-authority-locations-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority Locations API
  slug: chicago-transit-authority-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-locations-api-openapi.yml
- filename: chicago-transit-authority-predictions-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority Predictions API
  slug: chicago-transit-authority-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-predictions-api-openapi.yml
- filename: chicago-transit-authority-routes-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority Routes API
  slug: chicago-transit-authority-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-routes-api-openapi.yml
- filename: chicago-transit-authority-stops-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority Stops API
  slug: chicago-transit-authority-stops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-stops-api-openapi.yml
- filename: chicago-transit-authority-system-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority System API
  slug: chicago-transit-authority-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-system-api-openapi.yml
- filename: chicago-transit-authority-vehicles-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority Vehicles API
  slug: chicago-transit-authority-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-vehicles-api-openapi.yml
claim_count: 11
description: ''
doc:
  attribution:
    required: false
    text: When using the CTA Data, you have the option, but not the obligation, to credit CTA.
  caching:
    max_duration: null
    stance: allowed
    text: You may cache CTA Data you receive from CTA in order to improve your application’s user experience, but you agree to take reasonable efforts to keep the CTA Data up to date.
  change_notice:
    period: null
    text: CTA can change this Agreement at any time by posting a revised Agreement as CTA deems necessary.
  governing_law:
    jurisdiction: Illinois, USA
    text: The laws of the State of Illinois govern all rights and obligations under this Agreement, without giving effect to any principles of conflicts of laws.
  liability_cap:
    text: IN NO EVENT WILL THE CTA PARTIES’ TOTAL LIABILITY TO YOU FOR LOSS OR DAMAGES EXCEED TEN U.S. DOLLARS.
  permitted_use:
  - summary: Limited license for rider/transit purposes
    text: CTA grants you a limited, non-exclusive, non-assignable, non-transferable and revocable license to use, reproduce, distribute, display, process and create derivative works of CTA Data
  - summary: Sole purpose of assisting transit riders
    text: for the sole purpose of assisting mass transportation (i.e., bus or rail) riders or in furtherance of promoting public transportation
  prohibited_use:
  - summary: Other purposes without permission
    text: Except as expressly provided in this Agreement, CTA Data may not be used, in whole or in part, for any other purpose, without the express permission of CTA.
  - summary: Selling data separately
    text: You will not sell, auction or barter any CTA Data separate from your application.
  - summary: Implying affiliation with CTA
    text: You and your application must not express or imply any affiliation or relationship with or sponsorship or endorsement by CTA.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: conditional
    text: you may not transfer the CTA Data outside your application.
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Chicago Transit Authority
provenance_date: '2026-11-09'
provider_name: Chicago Transit Authority
provider_slug: chicago-transit-authority
slug: chicago-transit-authority-terms-of-service
source_date: '2026-11-09'
source_filename: chicago-transit-authority-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.transitchicago.com/developers/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Chicago Transit Authority\naid: chicago-transit-authority\nurl: https://www.transitchicago.com/developers/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Limited license for rider/transit purposes\n  text: CTA grants you a limited, non-exclusive, non-assignable, non-transferable and revocable license to use,\n    reproduce, distribute, display, process and create derivative works of CTA Data\n- summary: Sole purpose of assisting transit riders\n  text: for the sole purpose of assisting mass transportation (i.e., bus or rail) riders or in furtherance of promoting\n    public\
  \ transportation\nprohibited_use:\n- summary: Other purposes without permission\n  text: Except as expressly provided in this Agreement, CTA Data may not be used, in whole or in part, for any other\n    purpose, without the express permission of CTA.\n- summary: Selling data separately\n  text: You will not sell, auction or barter any CTA Data separate from your application.\n- summary: Implying affiliation with CTA\n  text: You and your application must not express or imply any affiliation or relationship with or sponsorship or\n    endorsement by CTA.\ncaching:\n  stance: allowed\n  max_duration: null\n  text: You may cache CTA Data you receive from CTA in order to improve your application’s user experience, but\n    you agree to take reasonable efforts to keep the CTA Data up to date.\nredistribution:\n  stance: conditional\n  text: you may not transfer the CTA Data outside your application.\nattribution:\n  required: false\n  text: When using the CTA Data, you have the option, but\
  \ not the obligation, to credit CTA.\ngoverning_law:\n  jurisdiction: Illinois, USA\n  text: The laws of the State of Illinois govern all rights and obligations under this Agreement, without giving\n    effect to any principles of conflicts of laws.\nliability_cap:\n  text: IN NO EVENT WILL THE CTA PARTIES’ TOTAL LIABILITY TO YOU FOR LOSS OR DAMAGES EXCEED TEN U.S. DOLLARS.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: CTA can change this Agreement at any time by posting a revised Agreement as CTA deems necessary.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/chicago-transit-authority/terms/chicago-transit-authority-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- governing_law
- liability_cap
- change_notice
summary_line: 11 quoted statements, read from Chicago Transit Authority's own page on 2026-11-09.
synthetic: false
tags:
- Bus
- Bus Tracker
- Chicago
- CTA
- Customer Alerts
- GTFS
- L Train
- Open Data
- Public Transit
- Real-Time
- Trains
- Train Tracker
- Transit
- Transportation
---
