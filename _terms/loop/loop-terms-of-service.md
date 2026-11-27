---
api_specs:
- filename: loop-artifacts-api-openapi.yml
  format: yaml
  label: Loop Artifacts API
  slug: loop-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-artifacts-api-openapi.yml
- filename: loop-artifacts-schema-validated-api-openapi.yml
  format: yaml
  label: Loop Artifacts Schema Validated API
  slug: loop-artifacts-schema-validated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-artifacts-schema-validated-api-openapi.yml
- filename: loop-business-exceptions-api-openapi.yml
  format: yaml
  label: Loop Business Exceptions API
  slug: loop-business-exceptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-business-exceptions-api-openapi.yml
- filename: loop-factoring-relationships-api-openapi.yml
  format: yaml
  label: Loop Factoring Relationships API
  slug: loop-factoring-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-factoring-relationships-api-openapi.yml
- filename: loop-invoicing-relationships-api-openapi.yml
  format: yaml
  label: Loop Invoicing Relationships API
  slug: loop-invoicing-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-invoicing-relationships-api-openapi.yml
- filename: loop-onboarding-api-loop-com-api-openapi.yml
  format: yaml
  label: Loop Onboarding.api.loop.com API
  slug: loop-onboarding-api-loop-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-onboarding-api-loop-com-api-openapi.yml
- filename: loop-organizations-api-openapi.yml
  format: yaml
  label: Loop Organizations API
  slug: loop-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-organizations-api-openapi.yml
- filename: loop-payable-allocations-api-openapi.yml
  format: yaml
  label: Loop Payable Allocations API
  slug: loop-payable-allocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-payable-allocations-api-openapi.yml
- filename: loop-payable-invoice-reviews-api-openapi.yml
  format: yaml
  label: Loop Payable Invoice Reviews API
  slug: loop-payable-invoice-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-payable-invoice-reviews-api-openapi.yml
- filename: loop-payable-invoices-api-openapi.yml
  format: yaml
  label: Loop Payable Invoices API
  slug: loop-payable-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-payable-invoices-api-openapi.yml
- filename: loop-payments-api-openapi.yml
  format: yaml
  label: Loop Payments API
  slug: loop-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-payments-api-openapi.yml
- filename: loop-ping-api-openapi.yml
  format: yaml
  label: Loop Ping API
  slug: loop-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-ping-api-openapi.yml
- filename: loop-receivable-invoices-api-openapi.yml
  format: yaml
  label: Loop Receivable Invoices API
  slug: loop-receivable-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-receivable-invoices-api-openapi.yml
- filename: loop-shipment-jobs-api-openapi.yml
  format: yaml
  label: Loop Shipment Jobs API
  slug: loop-shipment-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-shipment-jobs-api-openapi.yml
claim_count: 7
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
    text: Loop may update or replace these Terms, the Additional Terms, or the Payment Services Terms, or provide other agreements governing Customer’s use of the Services or Payment Services, by providing written notice to Customer.
  effective_date: 'Page last updated : September 25, 2026'
  governing_law:
    jurisdiction: State of Delaware
    text: The Agreement is governed by and construed in accordance with the internal laws of the State of Delaware
  liability_cap:
    text: IN NO EVENT WILL LOOP’S AGGREGATE LIABILITY ARISING OUT OF OR RELATED TO THE AGREEMENT, THESE TERMS, ADDITIONAL TERMS OR PAYMENT SERVICES TERMS UNDER ANY LEGAL OR EQUITABLE THEORY, INCLUDING BREACH OF CONTRACT, TORT (INCLUDING NEGLIGENCE), STRICT LIABILITY, AND OTHERWISE EXCEED THE TOTAL AMOUNTS PAID TO LOOP UNDER THE AGREEMENT IN THE TWELVE (12) MONTH PERIOD PRECEDING THE EVENT GIVING RISE TO THE CLAIM.
  permitted_use:
  - summary: Access for internal business purposes
    text: Customer may access and use the Services and the Documentation during the Term, solely for use by Authorized Users and for internal business purposes
  prohibited_use:
  - summary: No copying, modifying, or reverse engineering
    text: (i) copy, modify, or create derivative works of the Services or Documentation, in whole or in part; (ii) rent, lease, lend, sell, license, sublicense, assign, distribute, publish, transfer, or otherwise make available the Services
  - summary: Illegal or sanctioned use
    text: (ii) transactions involving any organization, country, or jurisdiction that is blocked or sanctioned by the United States
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: (ii) rent, lease, lend, sell, license, sublicense, assign, distribute, publish, transfer, or otherwise make available the Services, Documentation, or Loop IP to any third-party
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Loop
provenance_date: '2026-11-09'
provider_name: Loop
provider_slug: loop
slug: loop-terms-of-service
source_date: '2026-11-09'
source_filename: loop-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.loop.com/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Loop\naid: loop\nurl: https://www.loop.com/legal/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: 'Page last updated : September 25, 2026'\npermitted_use:\n- summary: Access for internal business purposes\n  text: Customer may access and use the Services and the Documentation during the Term, solely for use by Authorized\n    Users and for internal business purposes\nprohibited_use:\n- summary: No copying, modifying, or reverse engineering\n  text: (i) copy, modify, or create derivative works of the Services or Documentation, in whole or in part; (ii)\n    rent, lease,\
  \ lend, sell, license, sublicense, assign, distribute, publish, transfer, or otherwise make available\n    the Services\n- summary: Illegal or sanctioned use\n  text: (ii) transactions involving any organization, country, or jurisdiction that is blocked or sanctioned by\n    the United States\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: (ii) rent, lease, lend, sell, license, sublicense, assign, distribute, publish, transfer, or otherwise make\n    available the Services, Documentation, or Loop IP to any third-party\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: State of Delaware\n  text: The Agreement is governed by and construed in accordance with the internal laws of the State of Delaware\nliability_cap:\n  text: IN NO EVENT WILL LOOP’S AGGREGATE LIABILITY ARISING OUT OF OR RELATED TO THE AGREEMENT, THESE TERMS, ADDITIONAL\n    TERMS OR PAYMENT SERVICES TERMS UNDER ANY LEGAL OR EQUITABLE\
  \ THEORY, INCLUDING BREACH OF CONTRACT, TORT (INCLUDING\n    NEGLIGENCE), STRICT LIABILITY, AND OTHERWISE EXCEED THE TOTAL AMOUNTS PAID TO LOOP UNDER THE AGREEMENT IN THE\n    TWELVE (12) MONTH PERIOD PRECEDING THE EVENT GIVING RISE TO THE CLAIM.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: Loop may update or replace these Terms, the Additional Terms, or the Payment Services Terms, or provide\n    other agreements governing Customer’s use of the Services or Payment Services, by providing written notice to\n    Customer.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/loop/terms/loop-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- change_notice
summary_line: 7 quoted statements, read from Loop's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Logistics
- Supply Chain
- Freight
- Freight Audit
- Payments
- Transportation
- Artificial Intelligence
- Data Platform
---
