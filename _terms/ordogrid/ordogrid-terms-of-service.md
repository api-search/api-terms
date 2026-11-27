---
api_specs:
- filename: ordogrid-clients-api-openapi.yml
  format: yaml
  label: OrdoGrid Clients API
  slug: ordogrid-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-clients-api-openapi.yml
- filename: ordogrid-credit-notes-api-openapi.yml
  format: yaml
  label: OrdoGrid Credit Notes API
  slug: ordogrid-credit-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-credit-notes-api-openapi.yml
- filename: ordogrid-fidelity-api-openapi.yml
  format: yaml
  label: OrdoGrid Fidelity API
  slug: ordogrid-fidelity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-fidelity-api-openapi.yml
- filename: ordogrid-invoices-api-openapi.yml
  format: yaml
  label: OrdoGrid Invoices API
  slug: ordogrid-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-invoices-api-openapi.yml
- filename: ordogrid-meta-api-openapi.yml
  format: yaml
  label: OrdoGrid Meta API
  slug: ordogrid-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-meta-api-openapi.yml
- filename: ordogrid-payments-api-openapi.yml
  format: yaml
  label: OrdoGrid Payments API
  slug: ordogrid-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-payments-api-openapi.yml
- filename: ordogrid-peppol-api-openapi.yml
  format: yaml
  label: OrdoGrid Peppol API
  slug: ordogrid-peppol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-peppol-api-openapi.yml
- filename: ordogrid-quotes-api-openapi.yml
  format: yaml
  label: OrdoGrid Quotes API
  slug: ordogrid-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-quotes-api-openapi.yml
- filename: ordogrid-receipts-api-openapi.yml
  format: yaml
  label: OrdoGrid Receipts API
  slug: ordogrid-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordogrid/openapi/ordogrid-receipts-api-openapi.yml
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
    period: 30 days
    text: Changes will be communicated to Users by email or via a notification on the Platform at least 30 days before they take effect.
  effective_date: 'Last updated: 5 October 2026'
  governing_law:
    jurisdiction: Belgium
    text: These Terms are governed by Belgian law.
  liability_cap:
    text: OrdoGrid's total liability is limited to the amount paid by the User during the preceding 12 months.
  permitted_use:
  - summary: Use of Service by registered users under plan
    text: The User is granted a personal, non-exclusive and non-transferable right to use the Service, limited to the duration of their subscription.
  prohibited_use:
  - summary: Fraudulent or illegal purposes
    text: Not use the Platform for fraudulent or illegal purposes
  - summary: Unauthorised access
    text: Not attempt to gain unauthorised access to systems or other users' data
  - summary: Reproducing or exploiting the Service
    text: Not reproduce, copy, sell or exploit the Service for unauthorised purposes
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: Not reproduce, copy, sell or exploit the Service for unauthorised purposes
  termination_notice:
    period: null
    text: The User may terminate their account at any time from their account settings. Termination takes effect at the end of the current billing period.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: OrdoGrid
provenance_date: '2026-11-10'
provider_name: OrdoGrid
provider_slug: ordogrid
slug: ordogrid-terms-of-service
source_date: '2026-11-10'
source_filename: ordogrid-terms-of-service.yml
source_heading: Terms of Service
source_page: https://ordogrid.com/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: OrdoGrid\naid: ordogrid\nurl: https://ordogrid.com/en/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: 5 October 2026'\npermitted_use:\n- summary: Use of Service by registered users under plan\n  text: The User is granted a personal, non-exclusive and non-transferable right to use the Service, limited to\n    the duration of their subscription.\nprohibited_use:\n- summary: Fraudulent or illegal purposes\n  text: Not use the Platform for fraudulent or illegal purposes\n- summary: Unauthorised access\n  text: Not attempt to gain unauthorised access to systems or other users' data\n- summary:\
  \ Reproducing or exploiting the Service\n  text: Not reproduce, copy, sell or exploit the Service for unauthorised purposes\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: Not reproduce, copy, sell or exploit the Service for unauthorised purposes\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Belgium\n  text: These Terms are governed by Belgian law.\nliability_cap:\n  text: OrdoGrid's total liability is limited to the amount paid by the User during the preceding 12 months.\ntermination_notice:\n  period: null\n  text: The User may terminate their account at any time from their account settings. Termination takes effect at\n    the end of the current billing period.\nchange_notice:\n  period: 30 days\n  text: Changes will be communicated to Users by email or via a notification on the Platform at least 30 days before\n    they take effect.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/ordogrid/terms/ordogrid-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
summary_line: 9 quoted statements, read from OrdoGrid's own page on 2026-11-10.
synthetic: false
tags:
- Invoicing
- Peppol
- Belgium
- Software-as-a-Service
- business-documents
---
