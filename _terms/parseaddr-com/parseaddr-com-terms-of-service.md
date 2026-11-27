---
api_specs:
- filename: parseaddr-com-checkout-api-openapi.yml
  format: yaml
  label: parseaddr-com Checkout API
  slug: parseaddr-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseaddr-com/openapi/parseaddr-com-checkout-api-openapi.yml
- filename: parseaddr-com-credits-api-openapi.yml
  format: yaml
  label: parseaddr-com Credits API
  slug: parseaddr-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseaddr-com/openapi/parseaddr-com-credits-api-openapi.yml
- filename: parseaddr-com-expand-api-openapi.yml
  format: yaml
  label: parseaddr-com Expand API
  slug: parseaddr-com-expand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseaddr-com/openapi/parseaddr-com-expand-api-openapi.yml
- filename: parseaddr-com-health-api-openapi.yml
  format: yaml
  label: parseaddr-com Health API
  slug: parseaddr-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseaddr-com/openapi/parseaddr-com-health-api-openapi.yml
- filename: parseaddr-com-parse-api-openapi.yml
  format: yaml
  label: parseaddr-com Parse API
  slug: parseaddr-com-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseaddr-com/openapi/parseaddr-com-parse-api-openapi.yml
- filename: parseaddr-com-signup-api-openapi.yml
  format: yaml
  label: parseaddr-com Signup API
  slug: parseaddr-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseaddr-com/openapi/parseaddr-com-signup-api-openapi.yml
- filename: parseaddr-com-usage-api-openapi.yml
  format: yaml
  label: parseaddr-com Usage API
  slug: parseaddr-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseaddr-com/openapi/parseaddr-com-usage-api-openapi.yml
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
    text: material changes will be posted here with a new date.
  effective_date: 'Last updated: 24 July 2026'
  governing_law:
    jurisdiction: England and Wales
    text: These terms are governed by the laws of England and Wales, and the courts of England and Wales have exclusive jurisdiction.
  liability_cap:
    text: our total liability arising out of or relating to the Service is limited to the amount you paid us in the three months preceding the claim.
  permitted_use:
  - summary: Free evaluation key
    text: One free key per organisation is intended for evaluation
  prohibited_use:
  - summary: Reselling raw API access
    text: You must not resell raw API access as a substantially similar competing parsing API.
  - summary: Unlawful or disruptive use
    text: You must not use the Service to break the law, to process data you have no right to process, or to attempt to disrupt, overload, reverse-engineer, or gain unauthorised access to the Service.
  rate_or_usage_limits_referenced:
    text: Each plan includes a monthly call allowance. On reaching your cap, requests return 429 until you upgrade or the next period begins.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: You may stop using the Service and cancel at any time.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: parseaddr-com
provenance_date: '2026-11-10'
provider_name: parseaddr-com
provider_slug: parseaddr-com
slug: parseaddr-com-terms-of-service
source_date: '2026-11-10'
source_filename: parseaddr-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://parseaddr.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: parseaddr-com\naid: parseaddr-com\nurl: https://parseaddr.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: 24 July 2026'\npermitted_use:\n- summary: Free evaluation key\n  text: One free key per organisation is intended for evaluation\nprohibited_use:\n- summary: Reselling raw API access\n  text: You must not resell raw API access as a substantially similar competing parsing API.\n- summary: Unlawful or disruptive use\n  text: You must not use the Service to break the law, to process data you have no right to process, or to attempt\n    to disrupt, overload, reverse-engineer, or gain\
  \ unauthorised access to the Service.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: England and Wales\n  text: These terms are governed by the laws of England and Wales, and the courts of England and Wales have exclusive\n    jurisdiction.\nliability_cap:\n  text: our total liability arising out of or relating to the Service is limited to the amount you paid us in the\n    three months preceding the claim.\ntermination_notice:\n  period: null\n  text: You may stop using the Service and cancel at any time.\nchange_notice:\n  period: null\n  text: material changes will be posted here with a new date.\nrate_or_usage_limits_referenced:\n  text: Each plan includes a monthly call allowance. On reaching your cap, requests return 429 until you upgrade\n    or the next period begins.\n"
source_yaml_url: https://artifacts.apis.io/parseaddr-com/terms/parseaddr-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 8 quoted statements, read from parseaddr-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Address
- Parsing
- libpostal
---
