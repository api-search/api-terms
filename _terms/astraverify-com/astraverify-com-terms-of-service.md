---
api_specs:
- filename: astraverify-com-discoverability-api-openapi.yml
  format: yaml
  label: AstraVerify Discoverability API
  slug: astraverify-com-discoverability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astraverify-com/openapi/astraverify-com-discoverability-api-openapi.yml
- filename: astraverify-com-email-api-openapi.yml
  format: yaml
  label: AstraVerify Email API
  slug: astraverify-com-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astraverify-com/openapi/astraverify-com-email-api-openapi.yml
- filename: astraverify-com-fetch-as-api-openapi.yml
  format: yaml
  label: AstraVerify Fetch As API
  slug: astraverify-com-fetch-as-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astraverify-com/openapi/astraverify-com-fetch-as-api-openapi.yml
- filename: astraverify-com-report-api-openapi.yml
  format: yaml
  label: AstraVerify Report API
  slug: astraverify-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astraverify-com/openapi/astraverify-com-report-api-openapi.yml
- filename: astraverify-com-verify-api-openapi.yml
  format: yaml
  label: AstraVerify Verify API
  slug: astraverify-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astraverify-com/openapi/astraverify-com-verify-api-openapi.yml
claim_count: 8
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
  effective_date: Last updated 2026-09-21
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: AstraVerify is not liable for decisions made on the basis of a scan.
  permitted_use:
  - summary: Scanning any domain
    text: You may scan any domain.
  - summary: Fix services on request
    text: You can ask AstraVerify to make the changes a scan recommends.
  - summary: Monitoring subscription
    text: Monitoring rescans a domain on a schedule (weekly by default, plus on-demand runs from your page), keeps a history of both scores and the facts behind them, and emails you when something changes.
  prohibited_use:
  - summary: Placing load on sites
    text: 'Do not use the service to place load on a site: fresh scans are limited per domain and per visitor, and repeated requests are served from cache.'
  - summary: Unpermitted automated or bulk use
    text: Automated or bulk use of the scan endpoints without written permission is not allowed.
  rate_or_usage_limits_referenced:
    text: fresh scans are limited per domain and per visitor
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: can be cancelled at any time from the subscription management link on your page
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: AstraVerify
provenance_date: '2026-11-09'
provider_name: AstraVerify
provider_slug: astraverify-com
slug: astraverify-com-terms-of-service
source_date: '2026-11-09'
source_filename: astraverify-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://astraverify.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: AstraVerify\naid: astraverify-com\nurl: https://astraverify.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Last updated 2026-09-21\npermitted_use:\n- summary: Scanning any domain\n  text: You may scan any domain.\n- summary: Fix services on request\n  text: You can ask AstraVerify to make the changes a scan recommends.\n- summary: Monitoring subscription\n  text: Monitoring rescans a domain on a schedule (weekly by default, plus on-demand runs from your page), keeps\n    a history of both scores and the facts behind them, and emails you when something changes.\nprohibited_use:\n- summary: Placing\
  \ load on sites\n  text: 'Do not use the service to place load on a site: fresh scans are limited per domain and per visitor, and\n    repeated requests are served from cache.'\n- summary: Unpermitted automated or bulk use\n  text: Automated or bulk use of the scan endpoints without written permission is not allowed.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: AstraVerify is not liable for decisions made on the basis of a scan.\ntermination_notice:\n  period: null\n  text: can be cancelled at any time from the subscription management link on your page\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: fresh scans are limited per domain and per visitor\n"
source_yaml_url: https://artifacts.apis.io/astraverify-com/terms/astraverify-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- liability_cap
- termination_notice
- rate_or_usage_limits_referenced
summary_line: 8 quoted statements, read from AstraVerify's own page on 2026-11-09.
synthetic: false
tags:
- Security
- Email
- Artificial Intelligence
- Discoverability
- Domain
---
