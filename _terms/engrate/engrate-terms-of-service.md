---
api_specs:
- filename: engrate-audit-logs-api-openapi.yml
  format: yaml
  label: Engrate Audit Logs API
  slug: engrate-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-audit-logs-api-openapi.yml
- filename: engrate-benachrichtigung-api-openapi.yml
  format: yaml
  label: Engrate Benachrichtigung API
  slug: engrate-benachrichtigung-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-benachrichtigung-api-openapi.yml
- filename: engrate-betrieb-api-openapi.yml
  format: yaml
  label: Engrate Betrieb API
  slug: engrate-betrieb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-betrieb-api-openapi.yml
- filename: engrate-clearing-api-openapi.yml
  format: yaml
  label: Engrate Clearing API
  slug: engrate-clearing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-clearing-api-openapi.yml
- filename: engrate-core-api-openapi.yml
  format: yaml
  label: Engrate Core API
  slug: engrate-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-core-api-openapi.yml
- filename: engrate-cost-of-energy-api-openapi.yml
  format: yaml
  label: Engrate Cost Of Energy API
  slug: engrate-cost-of-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-cost-of-energy-api-openapi.yml
- filename: engrate-geo-api-openapi.yml
  format: yaml
  label: Engrate Geo API
  slug: engrate-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-geo-api-openapi.yml
- filename: engrate-holidays-api-openapi.yml
  format: yaml
  label: Engrate Holidays API
  slug: engrate-holidays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-holidays-api-openapi.yml
- filename: engrate-lokationen-api-openapi.yml
  format: yaml
  label: Engrate Lokationen API
  slug: engrate-lokationen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-lokationen-api-openapi.yml
- filename: engrate-lokationsb-ndel-api-openapi.yml
  format: yaml
  label: Engrate Lokationsbündel API
  slug: engrate-lokationsb-ndel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-lokationsb-ndel-api-openapi.yml
- filename: engrate-mabis-api-openapi.yml
  format: yaml
  label: Engrate Mabis API
  slug: engrate-mabis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-mabis-api-openapi.yml
- filename: engrate-netzbetreiberwechsel-api-openapi.yml
  format: yaml
  label: Engrate Netzbetreiberwechsel API
  slug: engrate-netzbetreiberwechsel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-netzbetreiberwechsel-api-openapi.yml
- filename: engrate-nl-settlement-api-openapi.yml
  format: yaml
  label: Engrate Nl Settlement API
  slug: engrate-nl-settlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-nl-settlement-api-openapi.yml
- filename: engrate-profiles-api-openapi.yml
  format: yaml
  label: Engrate Profiles API
  slug: engrate-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-profiles-api-openapi.yml
- filename: engrate-reference-api-openapi.yml
  format: yaml
  label: Engrate Reference API
  slug: engrate-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-reference-api-openapi.yml
- filename: engrate-schedules-api-openapi.yml
  format: yaml
  label: Engrate Schedules API
  slug: engrate-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-schedules-api-openapi.yml
- filename: engrate-status-request-api-openapi.yml
  format: yaml
  label: Engrate Status Request API
  slug: engrate-status-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-status-request-api-openapi.yml
- filename: engrate-time-series-api-openapi.yml
  format: yaml
  label: Engrate Time Series API
  slug: engrate-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engrate/openapi/engrate-time-series-api-openapi.yml
claim_count: 9
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: conditional
    text: Cache Cost of Energy Sweden output data for their own internal use, as long as they are an active paying customer.
  change_notice:
    period: 60 days
    text: Any pricing updates will be communicated with a minimum of 60 days’ advance notice.
  effective_date: Last updated April 9, 2026
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Internal caching of output data
    text: Cache Cost of Energy Sweden output data for their own internal use, as long as they are an active paying customer.
  - summary: Display rendered outputs to own customers
    text: Display rendered outputs to their own customers, including Cost of Energy Sweden breakdowns per asset, cost component summaries, and AI-generated summaries of tariff information
  prohibited_use:
  - summary: Displaying full tariff structure
    text: Displaying or distributing the full tariff structure (i.e., the complete set of tariff components, rules, and pricing parameters) to their own customers or any third parties.
  - summary: Bulk copying or replicating data
    text: Copying, downloading, or extracting data from the Platform in bulk, or attempting to replicate or recreate Engrate’s data, data models, or integrations independently.
  - summary: Redistribution without updated subscription
    text: Sharing raw tariff data or cost model outputs with third parties for redistribution purposes without an updated subscription.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: conditional
    text: Sharing raw tariff data or cost model outputs with third parties for redistribution purposes without an updated subscription.
  termination_notice:
    period: 30 days
    text: The subscription automatically renews for an additional 12-month term unless either Party provides written notice of cancellation at least 30 days prior to the end of the current subscription period.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Engrate
provenance_date: '2026-11-09'
provider_name: Engrate
provider_slug: engrate
slug: engrate-terms-of-service
source_date: '2026-11-09'
source_filename: engrate-terms-of-service.yml
source_heading: Terms of Service
source_page: https://engrate.io/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Engrate\naid: engrate\nurl: https://engrate.io/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Last updated April 9, 2026\npermitted_use:\n- summary: Internal caching of output data\n  text: Cache Cost of Energy Sweden output data for their own internal use, as long as they are an active paying\n    customer.\n- summary: Display rendered outputs to own customers\n  text: Display rendered outputs to their own customers, including Cost of Energy Sweden breakdowns per asset, cost\n    component summaries, and AI-generated summaries of tariff information\nprohibited_use:\n- summary: Displaying\
  \ full tariff structure\n  text: Displaying or distributing the full tariff structure (i.e., the complete set of tariff components, rules,\n    and pricing parameters) to their own customers or any third parties.\n- summary: Bulk copying or replicating data\n  text: Copying, downloading, or extracting data from the Platform in bulk, or attempting to replicate or recreate\n    Engrate’s data, data models, or integrations independently.\n- summary: Redistribution without updated subscription\n  text: Sharing raw tariff data or cost model outputs with third parties for redistribution purposes without an\n    updated subscription.\ncaching:\n  stance: conditional\n  max_duration: null\n  text: Cache Cost of Energy Sweden output data for their own internal use, as long as they are an active paying\n    customer.\nredistribution:\n  stance: conditional\n  text: Sharing raw tariff data or cost model outputs with third parties for redistribution purposes without an\n    updated subscription.\n\
  attribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: 30 days\n  text: The subscription automatically renews for an additional 12-month term unless either Party provides written\n    notice of cancellation at least 30 days prior to the end of the current subscription period.\nchange_notice:\n  period: 60 days\n  text: Any pricing updates will be communicated with a minimum of 60 days’ advance notice.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/engrate/terms/engrate-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- termination_notice
- change_notice
summary_line: 9 quoted statements, read from Engrate's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Energy
- Platform
- Integration
- Markets
---
