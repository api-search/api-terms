---
api_specs:
- filename: parseforme-webhooks-api-openapi.yml
  format: yaml
  label: ParseForMe Webhooks API
  slug: parseforme-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseforme/openapi/parseforme-webhooks-api-openapi.yml
- filename: parseforme-document-types-api-openapi.yml
  format: yaml
  label: ParseForMe Document Types API
  slug: parseforme-document-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseforme/openapi/parseforme-document-types-api-openapi.yml
- filename: parseforme-documents-api-openapi.yml
  format: yaml
  label: ParseForMe Documents API
  slug: parseforme-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseforme/openapi/parseforme-documents-api-openapi.yml
- filename: parseforme-me-api-openapi.yml
  format: yaml
  label: ParseForMe Me API
  slug: parseforme-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseforme/openapi/parseforme-me-api-openapi.yml
- filename: parseforme-meta-api-openapi.yml
  format: yaml
  label: ParseForMe Meta API
  slug: parseforme-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseforme/openapi/parseforme-meta-api-openapi.yml
claim_count: 6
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
  effective_date: Last updated 21 August 2026
  governing_law:
    jurisdiction: Islamic Republic of Pakistan
    text: These Terms are governed by the laws of the Islamic Republic of Pakistan, and the competent courts of Pakistan have exclusive jurisdiction over any dispute
  liability_cap:
    text: Our total liability for any claim relating to the Service is limited to the amount you paid us for the Service in the three months before the claim arose.
  permitted_use:
  - summary: Use the Service to process documents you have rights to
    text: You may only upload documents you have the right to process.
  prohibited_use:
  - summary: Building a competing dataset by scraping
    text: You must not upload unlawful content, attempt to break tenant isolation or access other customers’ data, probe or overload the Service, or use it to build a competing dataset by scraping.
  rate_or_usage_limits_referenced:
    text: Parsing is metered by the page — broadly, one page of a document uses one page of your allowance.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: You may stop using the Service and delete your workspace at any time.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: ParseForMe
provenance_date: '2026-11-10'
provider_name: ParseForMe
provider_slug: parseforme
slug: parseforme-terms-of-service
source_date: '2026-11-10'
source_filename: parseforme-terms-of-service.yml
source_heading: Terms of Service
source_page: https://parseforme.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: ParseForMe\naid: parseforme\nurl: https://parseforme.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Last updated 21 August 2026\npermitted_use:\n- summary: Use the Service to process documents you have rights to\n  text: You may only upload documents you have the right to process.\nprohibited_use:\n- summary: Building a competing dataset by scraping\n  text: You must not upload unlawful content, attempt to break tenant isolation or access other customers’ data,\n    probe or overload the Service, or use it to build a competing dataset by scraping.\ncaching:\n  stance: unstated\n  max_duration:\
  \ null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Islamic Republic of Pakistan\n  text: These Terms are governed by the laws of the Islamic Republic of Pakistan, and the competent courts of Pakistan\n    have exclusive jurisdiction over any dispute\nliability_cap:\n  text: Our total liability for any claim relating to the Service is limited to the amount you paid us for the Service\n    in the three months before the claim arose.\ntermination_notice:\n  period: null\n  text: You may stop using the Service and delete your workspace at any time.\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: Parsing is metered by the page — broadly, one page of a document uses one page of your allowance.\n"
source_yaml_url: https://artifacts.apis.io/parseforme/terms/parseforme-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- rate_or_usage_limits_referenced
summary_line: 6 quoted statements, read from ParseForMe's own page on 2026-11-10.
synthetic: false
tags:
- Document Parsing
- OCR
- Data Extraction
- Document AI
- Intelligent Document Processing
- Invoices
- Bank Statements
- Receipts
- Resume
- PDF
- Webhook
- REST
---
