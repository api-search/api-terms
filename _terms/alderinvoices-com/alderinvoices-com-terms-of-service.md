---
api_specs:
- filename: alderinvoices-com-drafts-api-openapi.yml
  format: yaml
  label: Alder Drafts API
  slug: alderinvoices-com-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alderinvoices-com/openapi/alderinvoices-com-drafts-api-openapi.yml
- filename: alderinvoices-com-pdf-api-openapi.yml
  format: yaml
  label: Alder PDF API
  slug: alderinvoices-com-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alderinvoices-com/openapi/alderinvoices-com-pdf-api-openapi.yml
- filename: alderinvoices-com-template-drafts-api-openapi.yml
  format: yaml
  label: Alder Template Drafts API
  slug: alderinvoices-com-template-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alderinvoices-com/openapi/alderinvoices-com-template-drafts-api-openapi.yml
- filename: alderinvoices-com-templates-api-openapi.yml
  format: yaml
  label: Alder Templates API
  slug: alderinvoices-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alderinvoices-com/openapi/alderinvoices-com-templates-api-openapi.yml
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
    text: If we change them, we'll update the date above.
  effective_date: Last updated 2026-09-26
  governing_law:
    jurisdiction: Delaware, USA
    text: These terms are governed by the laws of the State of Delaware, USA.
  liability_cap:
    text: Alder's total liability for any claim about the Service is limited to US$100.
  permitted_use:
  - summary: Create and download invoices without an account
    text: You can build an invoice and download it as a PDF without an account.
  - summary: Optional Stripe payment pages
    text: If you connect a Stripe account, you can also publish invoices with a pay link, take full or partial payments, and track what is still owed.
  prohibited_use:
  - summary: Fraud, impersonation or unlawful use
    text: Don't use the Service for fraud, impersonation, or anything unlawful or prohibited by Stripe.
  - summary: Circumventing limits or disrupting service
    text: Don't try to get around its limits, and don't disrupt it.
  rate_or_usage_limits_referenced:
    text: The Service has usage limits, currently 500 invoices per account and 120 API requests per minute per key.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: If we do, we'll give connected users reasonable notice so they can export their invoices.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Alder
provenance_date: '2026-11-09'
provider_name: Alder
provider_slug: alderinvoices-com
slug: alderinvoices-com-terms-of-service
source_date: '2026-11-09'
source_filename: alderinvoices-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://alderinvoices.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Alder\naid: alderinvoices-com\nurl: https://alderinvoices.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Last updated 2026-09-26\npermitted_use:\n- summary: Create and download invoices without an account\n  text: You can build an invoice and download it as a PDF without an account.\n- summary: Optional Stripe payment pages\n  text: If you connect a Stripe account, you can also publish invoices with a pay link, take full or partial payments,\n    and track what is still owed.\nprohibited_use:\n- summary: Fraud, impersonation or unlawful use\n  text: Don't use the Service for fraud, impersonation,\
  \ or anything unlawful or prohibited by Stripe.\n- summary: Circumventing limits or disrupting service\n  text: Don't try to get around its limits, and don't disrupt it.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Delaware, USA\n  text: These terms are governed by the laws of the State of Delaware, USA.\nliability_cap:\n  text: Alder's total liability for any claim about the Service is limited to US$100.\ntermination_notice:\n  period: null\n  text: If we do, we'll give connected users reasonable notice so they can export their invoices.\nchange_notice:\n  period: null\n  text: If we change them, we'll update the date above.\nrate_or_usage_limits_referenced:\n  text: The Service has usage limits, currently 500 invoices per account and 120 API requests per minute per key.\n"
source_yaml_url: https://artifacts.apis.io/alderinvoices-com/terms/alderinvoices-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from Alder's own page on 2026-11-09.
synthetic: false
tags:
- Invoices
- Finance
- PDF
- Free
- MCP
---
