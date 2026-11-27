---
api_specs:
- filename: bol-ai-billing-api-openapi.yml
  format: yaml
  label: Bol.ai Billing API
  slug: bol-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bol-ai/openapi/bol-ai-billing-api-openapi.yml
- filename: bol-ai-bol-api-openapi.yml
  format: yaml
  label: Bol.ai Bol API
  slug: bol-ai-bol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bol-ai/openapi/bol-ai-bol-api-openapi.yml
- filename: bol-ai-mcp-api-openapi.yml
  format: yaml
  label: Bol.ai MCP API
  slug: bol-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bol-ai/openapi/bol-ai-mcp-api-openapi.yml
- filename: bol-ai-me-api-openapi.yml
  format: yaml
  label: Bol.ai Me API
  slug: bol-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bol-ai/openapi/bol-ai-me-api-openapi.yml
- filename: bol-ai-usage-api-openapi.yml
  format: yaml
  label: Bol.ai Usage API
  slug: bol-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bol-ai/openapi/bol-ai-usage-api-openapi.yml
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
    period: at least 30 days
    text: material changes will be announced in the app or by email at least 30 days before taking effect.
  effective_date: 'Last updated: 14 June 2026'
  governing_law:
    jurisdiction: Netherlands
    text: These terms are governed by Dutch law
  liability_cap:
    text: our total aggregate liability arising out of or related to the Service is limited to the amounts you paid us in the 12 months preceding the event giving rise to the claim.
  permitted_use:
  - summary: Limited internal use of the Service
    text: For the duration of your account we grant you a limited, non-exclusive, non-transferable, non-sublicensable right to use the Service for your own organisation.
  - summary: Retain rights to own documents and data
    text: You retain all rights to documents you submit and to the extracted data.
  prohibited_use:
  - summary: No scraping or training competing AI models
    text: scrape, harvest, or use the Service, its outputs, or your extractions to build or train a competing data-extraction or AI model
  - summary: No reselling or sublicensing to third parties
    text: resell or otherwise make the Service available to third parties
  - summary: No circumventing billing or rate limits
    text: attempt to circumvent billing, rate limits, or security measures
  rate_or_usage_limits_referenced:
    text: attempt to circumvent billing, rate limits, or security measures
  redistribution:
    stance: prohibited
    text: resell or otherwise make the Service available to third parties
  termination_notice:
    period: null
    text: You can delete your account at any time from Account settings in the app
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Bol.ai
provenance_date: '2026-11-09'
provider_name: Bol.ai
provider_slug: bol-ai
slug: bol-ai-terms-of-service
source_date: '2026-11-09'
source_filename: bol-ai-terms-of-service.yml
source_heading: Terms of Service
source_page: https://bol.ai/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Bol.ai\naid: bol-ai\nurl: https://bol.ai/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: 14 June 2026'\npermitted_use:\n- summary: Limited internal use of the Service\n  text: For the duration of your account we grant you a limited, non-exclusive, non-transferable, non-sublicensable\n    right to use the Service for your own organisation.\n- summary: Retain rights to own documents and data\n  text: You retain all rights to documents you submit and to the extracted data.\nprohibited_use:\n- summary: No scraping or training competing AI models\n  text: scrape, harvest, or use the Service,\
  \ its outputs, or your extractions to build or train a competing data-extraction\n    or AI model\n- summary: No reselling or sublicensing to third parties\n  text: resell or otherwise make the Service available to third parties\n- summary: No circumventing billing or rate limits\n  text: attempt to circumvent billing, rate limits, or security measures\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: resell or otherwise make the Service available to third parties\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Netherlands\n  text: These terms are governed by Dutch law\nliability_cap:\n  text: our total aggregate liability arising out of or related to the Service is limited to the amounts you paid\n    us in the 12 months preceding the event giving rise to the claim.\ntermination_notice:\n  period: null\n  text: You can delete your account at any time from Account settings in the app\nchange_notice:\n\
  \  period: at least 30 days\n  text: material changes will be announced in the app or by email at least 30 days before taking effect.\nrate_or_usage_limits_referenced:\n  text: attempt to circumvent billing, rate limits, or security measures\n"
source_yaml_url: https://artifacts.apis.io/bol-ai/terms/bol-ai-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from Bol.ai's own page on 2026-11-09.
synthetic: false
tags:
- Freight Documents
- Data Extraction
- Bill of Lading
- 3PL
---
