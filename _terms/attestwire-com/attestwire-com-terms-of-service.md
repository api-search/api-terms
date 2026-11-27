---
api_specs:
- filename: attestwire-com-billing-api-openapi.yml
  format: yaml
  label: Attestwire Billing API
  slug: attestwire-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-billing-api-openapi.yml
- filename: attestwire-com-diagnose-api-openapi.yml
  format: yaml
  label: Attestwire Diagnose API
  slug: attestwire-com-diagnose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-diagnose-api-openapi.yml
- filename: attestwire-com-invoices-api-openapi.yml
  format: yaml
  label: Attestwire Invoices API
  slug: attestwire-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-invoices-api-openapi.yml
- filename: attestwire-com-keys-api-openapi.yml
  format: yaml
  label: Attestwire Keys API
  slug: attestwire-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-keys-api-openapi.yml
- filename: attestwire-com-meta-api-openapi.yml
  format: yaml
  label: Attestwire Meta API
  slug: attestwire-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-meta-api-openapi.yml
- filename: attestwire-com-peppol-api-openapi.yml
  format: yaml
  label: Attestwire Peppol API
  slug: attestwire-com-peppol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-peppol-api-openapi.yml
- filename: attestwire-com-recipient-api-openapi.yml
  format: yaml
  label: Attestwire Recipient API
  slug: attestwire-com-recipient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-recipient-api-openapi.yml
- filename: attestwire-com-records-api-openapi.yml
  format: yaml
  label: Attestwire Records API
  slug: attestwire-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-records-api-openapi.yml
- filename: attestwire-com-vat-api-openapi.yml
  format: yaml
  label: Attestwire Vat API
  slug: attestwire-com-vat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-vat-api-openapi.yml
claim_count: 11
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
    period: 30 days
    text: 'Breaking API changes: 30 days'' notice by email to the address on the account, before the change takes effect.'
  effective_date: Last updated 31 October 2026
  governing_law:
    jurisdiction: California, USA
    text: These terms are governed by the laws of the State of California , USA, without regard to its conflict-of-laws rules.
  liability_cap:
    text: Our total liability to you, for everything, is capped at the fees you paid us in the 12 months before the claim.
  permitted_use:
  - summary: Use the hosted API with a key
    text: You accept these terms by creating an API key or by calling the API.
  prohibited_use:
  - summary: Attacks and quota scraping
    text: 'Do not: attack the service — denial of service, scraping the quota, probing for vulnerabilities outside the reporting process'
  - summary: Circumventing metering or limits
    text: circumventing metering, rate limits or the free tier
  - summary: Competing resale of the API
    text: use it to build a product whose main purpose is to compete with the hosted API by reselling it
  - summary: Multiple free keys
    text: create multiple free keys to avoid paying
  rate_or_usage_limits_referenced:
    text: Quota is documents per calendar month, counted per key, resetting at 00:00 UTC on the 1st .
  redistribution:
    stance: conditional
    text: Do not share one key across unrelated customers or resell access as if it were your own API without telling us.
  termination_notice:
    period: 60 days
    text: If the hosted API is discontinued, every account gets at least 60 days' notice by email before it stops answering
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Attestwire
provenance_date: '2026-11-09'
provider_name: Attestwire
provider_slug: attestwire-com
slug: attestwire-com-terms-of-service
source_date: '2026-11-09'
source_filename: attestwire-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://attestwire.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Attestwire\naid: attestwire-com\nurl: https://attestwire.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Last updated 31 October 2026\npermitted_use:\n- summary: Use the hosted API with a key\n  text: You accept these terms by creating an API key or by calling the API.\nprohibited_use:\n- summary: Attacks and quota scraping\n  text: 'Do not: attack the service — denial of service, scraping the quota, probing for vulnerabilities outside\n    the reporting process'\n- summary: Circumventing metering or limits\n  text: circumventing metering, rate limits or the free tier\n- summary: Competing resale of\
  \ the API\n  text: use it to build a product whose main purpose is to compete with the hosted API by reselling it\n- summary: Multiple free keys\n  text: create multiple free keys to avoid paying\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: Do not share one key across unrelated customers or resell access as if it were your own API without telling\n    us.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: California, USA\n  text: These terms are governed by the laws of the State of California , USA, without regard to its conflict-of-laws\n    rules.\nliability_cap:\n  text: Our total liability to you, for everything, is capped at the fees you paid us in the 12 months before the\n    claim.\ntermination_notice:\n  period: 60 days\n  text: If the hosted API is discontinued, every account gets at least 60 days' notice by email before it stops\n    answering\nchange_notice:\n  period: 30 days\n\
  \  text: 'Breaking API changes: 30 days'' notice by email to the address on the account, before the change takes\n    effect.'\nrate_or_usage_limits_referenced:\n  text: Quota is documents per calendar month, counted per key, resetting at 00:00 UTC on the 1st .\n"
source_yaml_url: https://artifacts.apis.io/attestwire-com/terms/attestwire-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from Attestwire's own page on 2026-11-09.
synthetic: false
tags:
- Attestwire
- e-invoice
- Validation
- XRechnung
- Peppol
- MCP
---
