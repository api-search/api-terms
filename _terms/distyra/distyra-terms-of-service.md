---
api_specs:
- filename: distyra-authentication-api-openapi.yml
  format: yaml
  label: Brightfield Software Authentication API
  slug: distyra-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-authentication-api-openapi.yml
- filename: distyra-billing-api-openapi.yml
  format: yaml
  label: Brightfield Software Billing API
  slug: distyra-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-billing-api-openapi.yml
- filename: distyra-catalog-api-openapi.yml
  format: yaml
  label: Brightfield Software Catalog API
  slug: distyra-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-catalog-api-openapi.yml
- filename: distyra-connect-api-openapi.yml
  format: yaml
  label: Brightfield Software Connect API
  slug: distyra-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-connect-api-openapi.yml
- filename: distyra-enrichment-api-openapi.yml
  format: yaml
  label: Brightfield Software Enrichment API
  slug: distyra-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-enrichment-api-openapi.yml
- filename: distyra-feedback-api-openapi.yml
  format: yaml
  label: Brightfield Software Feedback API
  slug: distyra-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-feedback-api-openapi.yml
- filename: distyra-system-api-openapi.yml
  format: yaml
  label: Brightfield Software System API
  slug: distyra-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-system-api-openapi.yml
- filename: distyra-underwriting-api-openapi.yml
  format: yaml
  label: Brightfield Software Underwriting API
  slug: distyra-underwriting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-underwriting-api-openapi.yml
- filename: distyra-webhooks-api-openapi.yml
  format: yaml
  label: Brightfield Software Webhooks API
  slug: distyra-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-webhooks-api-openapi.yml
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
    period: thirty (30) days
    text: Material changes will be notified at least thirty (30) days in advance by email to your registered contact and by an in-portal notice
  effective_date: 'LAST UPDATED: 25 OCTOBER 2026 · VERSION 1.4'
  governing_law:
    jurisdiction: Netherlands
    text: These terms are governed by the laws of the Netherlands.
  liability_cap:
    text: Each party's total aggregate liability arising under or in connection with these terms (whether in contract, tort, or otherwise) is limited to the total fees paid by the Customer under these terms in the three (3) months preceding the event giving rise to the claim.
  permitted_use:
  - summary: Use of Connect, Enrichment, Underwriting services
    text: 'These terms govern your use of the Distyra services: Connect, Enrichment, and Underwriting.'
  - summary: Non-exclusive licence to use Service
    text: You receive a non-exclusive, non-transferable, revocable licence to use the Service per these terms during the term of the contract.
  prohibited_use:
  - summary: Scraping catalog / extracting merchant database
    text: attempt to reverse-engineer the Service (except to the extent applicable law permits and that right cannot lawfully be excluded), scrape the catalog, or otherwise extract the global merchant database beyond what your API plan permits
  - summary: Building competing dataset
    text: use the Service's output or catalog to build a competing dataset, or a product whose primary purpose is to displace the Service
  - summary: Excessive traffic
    text: send traffic at a rate that materially exceeds your tier's rate limits, or generate volume designed to harm Service availability for other customers
  - summary: Submitting card, government ID or biometric data
    text: submit payment card data, government-issued identifiers, or biometric data (the Service is not designed to receive these)
  rate_or_usage_limits_referenced:
    text: send traffic at a rate that materially exceeds your tier's rate limits
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: thirty (30) days' notice
    text: We may terminate for convenience on thirty (30) days' notice.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Brightfield Software
provenance_date: '2026-11-09'
provider_name: Brightfield Software
provider_slug: distyra
slug: distyra-terms-of-service
source_date: '2026-11-09'
source_filename: distyra-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.distyra.eu/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Brightfield Software\naid: distyra\nurl: https://www.distyra.eu/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'LAST UPDATED: 25 OCTOBER 2026 · VERSION 1.4'\npermitted_use:\n- summary: Use of Connect, Enrichment, Underwriting services\n  text: 'These terms govern your use of the Distyra services: Connect, Enrichment, and Underwriting.'\n- summary: Non-exclusive licence to use Service\n  text: You receive a non-exclusive, non-transferable, revocable licence to use the Service per these terms during\n    the term of the contract.\nprohibited_use:\n- summary: Scraping catalog / extracting merchant database\n\
  \  text: attempt to reverse-engineer the Service (except to the extent applicable law permits and that right cannot\n    lawfully be excluded), scrape the catalog, or otherwise extract the global merchant database beyond what your\n    API plan permits\n- summary: Building competing dataset\n  text: use the Service's output or catalog to build a competing dataset, or a product whose primary purpose is\n    to displace the Service\n- summary: Excessive traffic\n  text: send traffic at a rate that materially exceeds your tier's rate limits, or generate volume designed to harm\n    Service availability for other customers\n- summary: Submitting card, government ID or biometric data\n  text: submit payment card data, government-issued identifiers, or biometric data (the Service is not designed\n    to receive these)\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n\
  \  jurisdiction: Netherlands\n  text: These terms are governed by the laws of the Netherlands.\nliability_cap:\n  text: Each party's total aggregate liability arising under or in connection with these terms (whether in contract,\n    tort, or otherwise) is limited to the total fees paid by the Customer under these terms in the three (3) months\n    preceding the event giving rise to the claim.\ntermination_notice:\n  period: thirty (30) days' notice\n  text: We may terminate for convenience on thirty (30) days' notice.\nchange_notice:\n  period: thirty (30) days\n  text: Material changes will be notified at least thirty (30) days in advance by email to your registered contact\n    and by an in-portal notice\nrate_or_usage_limits_referenced:\n  text: send traffic at a rate that materially exceeds your tier's rate limits\n"
source_yaml_url: https://artifacts.apis.io/distyra/terms/distyra-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from Brightfield Software's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Banking
- Fintech
- European
---
