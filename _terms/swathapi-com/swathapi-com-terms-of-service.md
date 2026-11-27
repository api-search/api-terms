---
api_specs:
- filename: swathapi-com-billing-api-openapi.yml
  format: yaml
  label: swathapi-com Billing API
  slug: swathapi-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-billing-api-openapi.yml
- filename: swathapi-com-monitors-api-openapi.yml
  format: yaml
  label: swathapi-com Monitors API
  slug: swathapi-com-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-monitors-api-openapi.yml
- filename: swathapi-com-property-api-openapi.yml
  format: yaml
  label: swathapi-com Property API
  slug: swathapi-com-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-property-api-openapi.yml
- filename: swathapi-com-signup-api-openapi.yml
  format: yaml
  label: swathapi-com Signup API
  slug: swathapi-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-signup-api-openapi.yml
- filename: swathapi-com-storms-api-openapi.yml
  format: yaml
  label: swathapi-com Storms API
  slug: swathapi-com-storms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-storms-api-openapi.yml
- filename: swathapi-com-swaths-api-openapi.yml
  format: yaml
  label: swathapi-com Swaths API
  slug: swathapi-com-swaths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-swaths-api-openapi.yml
- filename: swathapi-com-usage-api-openapi.yml
  format: yaml
  label: swathapi-com Usage API
  slug: swathapi-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-usage-api-openapi.yml
claim_count: 11
description: ''
doc:
  attribution:
    required: true
    text: Storm detection outputs derived from NOAA MRMS (event timing, severity, swath geometry) may be displayed publicly with attribution to Swath.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: We may update these Terms; material changes will be announced on this page with a new effective date.
  effective_date: Effective July 19, 2026
  governing_law:
    jurisdiction: Texas
    text: These Terms are governed by the laws of the State of Texas, without regard to conflict-of-law rules.
  liability_cap:
    text: our aggregate liability arising out of the Service is limited to the amounts you paid us in the twelve months preceding the claim
  permitted_use:
  - summary: Use returned data in own applications
    text: You receive a non-exclusive, non-transferable license to use data returned by the Service inside your own applications and workflows, including white-label products where the data is materially transformed or combined with your own.
  prohibited_use:
  - summary: No reverse engineering or bulk extraction to build competitors
    text: You may not reverse engineer, decompile, or systematically extract the Service, its storm-detection outputs, or its datasets — including bulk-harvesting swath geometries, storm records, or map data from any endpoint or page to build, train, seed, or benchmark a competing product.
  - summary: No circumventing limits or scraping in place of API
    text: Circumventing metering, rotating accounts to avoid limits, scraping the public site in place of the API, or probing the Service for vulnerabilities is prohibited.
  - summary: No resale of raw parcel records
    text: You may not resell, redistribute, or sublicense raw parcel or property records obtained from the Service as a standalone dataset, or use them to build or seed a competing property-data product.
  rate_or_usage_limits_referenced:
    text: Respect the published rate limits and credit allowances for your plan.
  redistribution:
    stance: conditional
    text: Storm detection outputs derived from NOAA MRMS (event timing, severity, swath geometry) may be displayed publicly with attribution to Swath.
  termination_notice:
    period: null
    text: We may suspend or terminate access for breach of these Terms with notice where practicable.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: swathapi-com
provenance_date: '2026-11-10'
provider_name: swathapi-com
provider_slug: swathapi-com
slug: swathapi-com-terms-of-service
source_date: '2026-11-10'
source_filename: swathapi-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://swathapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: swathapi-com\naid: swathapi-com\nurl: https://swathapi.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Effective July 19, 2026\npermitted_use:\n- summary: Use returned data in own applications\n  text: You receive a non-exclusive, non-transferable license to use data returned by the Service inside your own\n    applications and workflows, including white-label products where the data is materially transformed or combined\n    with your own.\nprohibited_use:\n- summary: No reverse engineering or bulk extraction to build competitors\n  text: You may not reverse engineer, decompile, or systematically\
  \ extract the Service, its storm-detection outputs,\n    or its datasets — including bulk-harvesting swath geometries, storm records, or map data from any endpoint or\n    page to build, train, seed, or benchmark a competing product.\n- summary: No circumventing limits or scraping in place of API\n  text: Circumventing metering, rotating accounts to avoid limits, scraping the public site in place of the API,\n    or probing the Service for vulnerabilities is prohibited.\n- summary: No resale of raw parcel records\n  text: You may not resell, redistribute, or sublicense raw parcel or property records obtained from the Service\n    as a standalone dataset, or use them to build or seed a competing property-data product.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: Storm detection outputs derived from NOAA MRMS (event timing, severity, swath geometry) may be displayed\n    publicly with attribution to Swath.\nattribution:\n\
  \  required: true\n  text: Storm detection outputs derived from NOAA MRMS (event timing, severity, swath geometry) may be displayed\n    publicly with attribution to Swath.\ngoverning_law:\n  jurisdiction: Texas\n  text: These Terms are governed by the laws of the State of Texas, without regard to conflict-of-law rules.\nliability_cap:\n  text: our aggregate liability arising out of the Service is limited to the amounts you paid us in the twelve months\n    preceding the claim\ntermination_notice:\n  period: null\n  text: We may suspend or terminate access for breach of these Terms with notice where practicable.\nchange_notice:\n  period: null\n  text: We may update these Terms; material changes will be announced on this page with a new effective date.\nrate_or_usage_limits_referenced:\n  text: Respect the published rate limits and credit allowances for your plan.\n"
source_yaml_url: https://artifacts.apis.io/swathapi-com/terms/swathapi-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from swathapi-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Weather
- Storm
- Artificial Intelligence
- NOAA
---
