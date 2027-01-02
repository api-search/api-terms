---
api_specs:
- filename: georgiaautoquotes-com-agency-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Agency API
  slug: georgiaautoquotes-com-agency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-agency-api-openapi.yml
- filename: georgiaautoquotes-com-benchmark-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Benchmark API
  slug: georgiaautoquotes-com-benchmark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-benchmark-api-openapi.yml
- filename: georgiaautoquotes-com-consent-record-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Consent Record API
  slug: georgiaautoquotes-com-consent-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-consent-record-api-openapi.yml
- filename: georgiaautoquotes-com-contact-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Contact API
  slug: georgiaautoquotes-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-contact-api-openapi.yml
- filename: georgiaautoquotes-com-dataset-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Dataset API
  slug: georgiaautoquotes-com-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-dataset-api-openapi.yml
- filename: georgiaautoquotes-com-eligibility-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Eligibility API
  slug: georgiaautoquotes-com-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-eligibility-api-openapi.yml
- filename: georgiaautoquotes-com-forget-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Forget API
  slug: georgiaautoquotes-com-forget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-forget-api-openapi.yml
- filename: georgiaautoquotes-com-join-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Join API
  slug: georgiaautoquotes-com-join-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-join-api-openapi.yml
- filename: georgiaautoquotes-com-prices-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Prices API
  slug: georgiaautoquotes-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-prices-api-openapi.yml
- filename: georgiaautoquotes-com-pull-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Pull API
  slug: georgiaautoquotes-com-pull-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-pull-api-openapi.yml
- filename: georgiaautoquotes-com-quotes-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Quotes API
  slug: georgiaautoquotes-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-quotes-api-openapi.yml
- filename: georgiaautoquotes-com-terms-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Terms API
  slug: georgiaautoquotes-com-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-terms-api-openapi.yml
- filename: georgiaautoquotes-com-verify-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Verify API
  slug: georgiaautoquotes-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-verify-api-openapi.yml
- filename: georgiaautoquotes-com-top-up-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Top Up API
  slug: georgiaautoquotes-com-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-top-up-api-openapi.yml
claim_count: 2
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
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: conditional
    text: Sold To Third Parties Only under sell_identity, only with that consent.
  termination_notice:
    period: Immediate
    text: 'Revocation POST https://georgiaautoquotes.com/forget with {"id": "<request id or lead id>"}, or https://georgiaautoquotes.com/forget in a browser. Immediate.'
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: georgiaautoquotes-com
provenance_date: '2026-11-09'
provider_name: georgiaautoquotes-com
provider_slug: georgiaautoquotes-com
slug: georgiaautoquotes-com-terms-of-service
source_date: '2026-11-09'
source_filename: georgiaautoquotes-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://georgiaautoquotes.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: georgiaautoquotes-com\naid: georgiaautoquotes-com\nurl: https://georgiaautoquotes.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use: []\nprohibited_use: []\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: Sold To Third Parties Only under sell_identity, only with that consent.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: Immediate\n  text: 'Revocation POST https://georgiaautoquotes.com/forget with {\"id\"\
  : \"<request id or lead id>\"}, or https://georgiaautoquotes.com/forget\n    in a browser. Immediate.'\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/georgiaautoquotes-com/terms/georgiaautoquotes-com-terms-of-service.yml
stated_fields:
- redistribution
- termination_notice
summary_line: 2 quoted statements, read from georgiaautoquotes-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Insurance
- Auto Quotes
- Georgia
- AI Integration
---
