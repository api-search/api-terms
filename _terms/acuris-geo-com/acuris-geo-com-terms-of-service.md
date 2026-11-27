---
api_specs:
- filename: acuris-geo-com-account-api-openapi.yml
  format: yaml
  label: acuris-geo-com Account API
  slug: acuris-geo-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuris-geo-com/openapi/acuris-geo-com-account-api-openapi.yml
- filename: acuris-geo-com-billing-api-openapi.yml
  format: yaml
  label: acuris-geo-com Billing API
  slug: acuris-geo-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuris-geo-com/openapi/acuris-geo-com-billing-api-openapi.yml
- filename: acuris-geo-com-config-api-openapi.yml
  format: yaml
  label: acuris-geo-com Config API
  slug: acuris-geo-com-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuris-geo-com/openapi/acuris-geo-com-config-api-openapi.yml
- filename: acuris-geo-com-geocoding-api-openapi.yml
  format: yaml
  label: acuris-geo-com Geocoding API
  slug: acuris-geo-com-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuris-geo-com/openapi/acuris-geo-com-geocoding-api-openapi.yml
- filename: acuris-geo-com-postcode-lookup-api-openapi.yml
  format: yaml
  label: acuris-geo-com Postcode lookup API
  slug: acuris-geo-com-postcode-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuris-geo-com/openapi/acuris-geo-com-postcode-lookup-api-openapi.yml
- filename: acuris-geo-com-suggest-api-openapi.yml
  format: yaml
  label: acuris-geo-com Suggest API
  slug: acuris-geo-com-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuris-geo-com/openapi/acuris-geo-com-suggest-api-openapi.yml
- filename: acuris-geo-com-validation-api-openapi.yml
  format: yaml
  label: acuris-geo-com Validation API
  slug: acuris-geo-com-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuris-geo-com/openapi/acuris-geo-com-validation-api-openapi.yml
- filename: acuris-geo-com-versioned-aliases-v1-api-openapi.yml
  format: yaml
  label: acuris-geo-com Versioned aliases (v1) API
  slug: acuris-geo-com-versioned-aliases-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuris-geo-com/openapi/acuris-geo-com-versioned-aliases-v1-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: conditional
    text: You may store, retain, cache and use Output Data for your own internal business purposes — including after your subscription ends
  change_notice:
    period: thirty (30) days
    text: For paid plans, we will provide at least thirty (30) days’ notice via email before changes take effect.
  effective_date: October 22, 2026
  governing_law:
    jurisdiction: Germany
    text: These terms are governed by the laws of Germany. Disputes shall be resolved in the competent courts of Frankfurt, Germany.
  liability_cap:
    text: our total liability arising out of or relating to these terms shall not exceed the fees paid by you to us in the twelve (12) months preceding the event giving rise to the claim.
  permitted_use:
  - summary: Free evaluation allowance
    text: 'Free evaluation: 1,000 lookups, valid 30 days, no daily limit. For testing with your own data.'
  - summary: Use in own customer-facing software
    text: You may use a paid plan inside software you build or operate for your own customers
  - summary: Retain and display Output Data
    text: You may store, retain, cache and use Output Data for your own internal business purposes — including after your subscription ends — and may display an individual result back to the end user it relates to
  prohibited_use:
  - summary: Resale or sharing of keys
    text: You must not resell or share keys in ways that breach your plan.
  - summary: Standalone address service
    text: You may not offer the API or Output Data as a standalone address validation, geocoding or autocomplete service, as a data feed
  - summary: Systematic extraction of reference data
    text: You must not systematically query, scrape, mirror, or otherwise extract Acuris content with the intent of reconstructing all or a material portion of the underlying reference data
  - summary: Supplying Output Data to third parties
    text: You must not, however, resell, sub-licence, publish, or otherwise supply Output Data to any third party as a dataset or data feed, nor use it to build, populate, or train a database, product, model or service made available to third parties.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: You must not, however, resell, sub-licence, publish, or otherwise supply Output Data to any third party as a dataset or data feed
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: acuris-geo-com
provenance_date: '2026-11-09'
provider_name: acuris-geo-com
provider_slug: acuris-geo-com
slug: acuris-geo-com-terms-of-service
source_date: '2026-11-09'
source_filename: acuris-geo-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.acuris-geo.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: acuris-geo-com\naid: acuris-geo-com\nurl: https://www.acuris-geo.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: October 22, 2026\npermitted_use:\n- summary: Free evaluation allowance\n  text: 'Free evaluation: 1,000 lookups, valid 30 days, no daily limit. For testing with your own data.'\n- summary: Use in own customer-facing software\n  text: You may use a paid plan inside software you build or operate for your own customers\n- summary: Retain and display Output Data\n  text: You may store, retain, cache and use Output Data for your own internal business purposes — including after\n    your subscription\
  \ ends — and may display an individual result back to the end user it relates to\nprohibited_use:\n- summary: Resale or sharing of keys\n  text: You must not resell or share keys in ways that breach your plan.\n- summary: Standalone address service\n  text: You may not offer the API or Output Data as a standalone address validation, geocoding or autocomplete service,\n    as a data feed\n- summary: Systematic extraction of reference data\n  text: You must not systematically query, scrape, mirror, or otherwise extract Acuris content with the intent of\n    reconstructing all or a material portion of the underlying reference data\n- summary: Supplying Output Data to third parties\n  text: You must not, however, resell, sub-licence, publish, or otherwise supply Output Data to any third party\n    as a dataset or data feed, nor use it to build, populate, or train a database, product, model or service made\n    available to third parties.\ncaching:\n  stance: conditional\n  max_duration: null\n\
  \  text: You may store, retain, cache and use Output Data for your own internal business purposes — including after\n    your subscription ends\nredistribution:\n  stance: prohibited\n  text: You must not, however, resell, sub-licence, publish, or otherwise supply Output Data to any third party\n    as a dataset or data feed\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Germany\n  text: These terms are governed by the laws of Germany. Disputes shall be resolved in the competent courts of Frankfurt,\n    Germany.\nliability_cap:\n  text: our total liability arising out of or relating to these terms shall not exceed the fees paid by you to us\n    in the twelve (12) months preceding the event giving rise to the claim.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: thirty (30) days\n  text: For paid plans, we will provide at least thirty (30) days’ notice via email before changes take effect.\nrate_or_usage_limits_referenced:\n\
  \  text: null\n"
source_yaml_url: https://artifacts.apis.io/acuris-geo-com/terms/acuris-geo-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- governing_law
- liability_cap
- change_notice
summary_line: 12 quoted statements, read from acuris-geo-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Geocoding
- Address Validation
- Location Data
---
