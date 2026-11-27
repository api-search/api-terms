---
api_specs:
- filename: counterpartycheck-com-account-api-openapi.yml
  format: yaml
  label: Counterparty Check Account API
  slug: counterpartycheck-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/counterpartycheck-com/openapi/counterpartycheck-com-account-api-openapi.yml
- filename: counterpartycheck-com-check-api-openapi.yml
  format: yaml
  label: Counterparty Check Check API
  slug: counterpartycheck-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/counterpartycheck-com/openapi/counterpartycheck-com-check-api-openapi.yml
- filename: counterpartycheck-com-mcp-api-openapi.yml
  format: yaml
  label: Counterparty Check MCP API
  slug: counterpartycheck-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/counterpartycheck-com/openapi/counterpartycheck-com-mcp-api-openapi.yml
- filename: counterpartycheck-com-pricing-api-openapi.yml
  format: yaml
  label: Counterparty Check Pricing API
  slug: counterpartycheck-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/counterpartycheck-com/openapi/counterpartycheck-com-pricing-api-openapi.yml
- filename: counterpartycheck-com-receipts-api-openapi.yml
  format: yaml
  label: Counterparty Check Receipts API
  slug: counterpartycheck-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/counterpartycheck-com/openapi/counterpartycheck-com-receipts-api-openapi.yml
- filename: counterpartycheck-com-screen-api-openapi.yml
  format: yaml
  label: Counterparty Check Screen API
  slug: counterpartycheck-com-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/counterpartycheck-com/openapi/counterpartycheck-com-screen-api-openapi.yml
claim_count: 9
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
    text: We may change or discontinue the Service or these terms. Continued use after a change takes effect means you accept it.
  effective_date: October 15, 2026
  governing_law:
    jurisdiction: State in which CHT Web, LLC is organized
    text: These terms are governed by the laws of the state in which CHT Web, LLC is organized, without regard to conflict-of-law rules, and disputes will be resolved in the state or federal courts located there.
  liability_cap:
    text: OUR TOTAL LIABILITY FOR ALL CLAIMS RELATING TO THE SERVICE IS LIMITED TO THE AMOUNTS YOU PAID US FOR THE SERVICE IN THE THREE MONTHS BEFORE THE CLAIM AROSE.
  permitted_use:
  - summary: Automated payee screening use
    text: The Service performs automated checks on a proposed payee and payment using public data sources, including U.S. Treasury OFAC sanctions lists, domain registration records and DNS, and returns a verdict, a risk score and findings.
  prohibited_use:
  - summary: Resale or redistribution of output
    text: resell or redistribute the Service's output as a standalone data product; or use the Service to build a competing dataset.
  - summary: Circumventing limits or overloading
    text: probe, disrupt or overload the Service; get around payment or rate limits
  - summary: Consumer report eligibility use
    text: You may not use the Service to determine any individual's eligibility for credit, insurance, employment, housing, or any other purpose covered by that Act or similar laws.
  rate_or_usage_limits_referenced:
    text: get around payment or rate limits
  redistribution:
    stance: prohibited
    text: resell or redistribute the Service's output as a standalone data product
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Counterparty Check
provenance_date: '2026-11-09'
provider_name: Counterparty Check
provider_slug: counterpartycheck-com
slug: counterpartycheck-com-terms-of-service
source_date: '2026-11-09'
source_filename: counterpartycheck-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://counterpartycheck.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Counterparty Check\naid: counterpartycheck-com\nurl: https://counterpartycheck.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: October 15, 2026\npermitted_use:\n- summary: Automated payee screening use\n  text: The Service performs automated checks on a proposed payee and payment using public data sources, including\n    U.S. Treasury OFAC sanctions lists, domain registration records and DNS, and returns a verdict, a risk score\n    and findings.\nprohibited_use:\n- summary: Resale or redistribution of output\n  text: resell or redistribute the Service's output as a standalone data product; or use\
  \ the Service to build a\n    competing dataset.\n- summary: Circumventing limits or overloading\n  text: probe, disrupt or overload the Service; get around payment or rate limits\n- summary: Consumer report eligibility use\n  text: You may not use the Service to determine any individual's eligibility for credit, insurance, employment,\n    housing, or any other purpose covered by that Act or similar laws.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: resell or redistribute the Service's output as a standalone data product\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: State in which CHT Web, LLC is organized\n  text: These terms are governed by the laws of the state in which CHT Web, LLC is organized, without regard to\n    conflict-of-law rules, and disputes will be resolved in the state or federal courts located there.\nliability_cap:\n  text: OUR TOTAL LIABILITY FOR ALL CLAIMS RELATING\
  \ TO THE SERVICE IS LIMITED TO THE AMOUNTS YOU PAID US FOR THE\n    SERVICE IN THE THREE MONTHS BEFORE THE CLAIM AROSE.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: We may change or discontinue the Service or these terms. Continued use after a change takes effect means\n    you accept it.\nrate_or_usage_limits_referenced:\n  text: get around payment or rate limits\n"
source_yaml_url: https://artifacts.apis.io/counterpartycheck-com/terms/counterpartycheck-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from Counterparty Check's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Payments
- Fraud Prevention
- Sanctions Screening
- Compliance
- AI Agents
- MCP
- x402
- Know Your Counterparty
---
