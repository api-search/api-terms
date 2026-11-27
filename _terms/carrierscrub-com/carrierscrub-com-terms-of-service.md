---
api_specs:
- filename: carrierscrub-com-authority-history-api-openapi.yml
  format: yaml
  label: CarrierScrub Authority History API
  slug: carrierscrub-com-authority-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carrierscrub-com/openapi/carrierscrub-com-authority-history-api-openapi.yml
- filename: carrierscrub-com-batch-api-openapi.yml
  format: yaml
  label: CarrierScrub Batch API
  slug: carrierscrub-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carrierscrub-com/openapi/carrierscrub-com-batch-api-openapi.yml
- filename: carrierscrub-com-fmcsa-activity-api-openapi.yml
  format: yaml
  label: CarrierScrub Fmcsa Activity API
  slug: carrierscrub-com-fmcsa-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carrierscrub-com/openapi/carrierscrub-com-fmcsa-activity-api-openapi.yml
- filename: carrierscrub-com-lookup-api-openapi.yml
  format: yaml
  label: CarrierScrub Lookup API
  slug: carrierscrub-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carrierscrub-com/openapi/carrierscrub-com-lookup-api-openapi.yml
claim_count: 10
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
    text: material changes are announced in the product before they apply.
  effective_date: '2026-10-16'
  governing_law:
    jurisdiction: Utah, USA
    text: These terms are governed by the laws of the State of Utah, without regard to its conflict-of-law principles.
  liability_cap:
    text: CarrierScrub's total liability for any claim arising from the service is limited to the fees you paid in the preceding twelve months.
  permitted_use:
  - summary: API access on every plan
    text: API access, including connecting an AI assistant to our MCP server, is available on every plan.
  prohibited_use:
  - summary: No resale or bulk export of results
    text: Do not resell, redistribute, or bulk-export CarrierScrub results, reason codes or Shield results as a data product.
  - summary: No automated lookups outside API and batch upload
    text: Do not use automated means to run lookups beyond the API and batch upload we provide.
  - summary: No Shield checks without freight reason
    text: Do not run Shield checks on numbers you have no freight-related reason to check.
  rate_or_usage_limits_referenced:
    text: Calls are rate-limited per brokerage per day, with the limit and its reset time stated in the error you get when you reach it;
  redistribution:
    stance: prohibited
    text: Do not resell, redistribute, or bulk-export CarrierScrub results, reason codes or Shield results as a data product.
  termination_notice:
    period: null
    text: You may stop using the service at any time; Section 11 governs what happens to billing when you do.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: CarrierScrub
provenance_date: '2026-11-09'
provider_name: CarrierScrub
provider_slug: carrierscrub-com
slug: carrierscrub-com-terms-of-service
source_date: '2026-11-09'
source_filename: carrierscrub-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://carrierscrub.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: CarrierScrub\naid: carrierscrub-com\nurl: https://carrierscrub.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: '2026-10-16'\npermitted_use:\n- summary: API access on every plan\n  text: API access, including connecting an AI assistant to our MCP server, is available on every plan.\nprohibited_use:\n- summary: No resale or bulk export of results\n  text: Do not resell, redistribute, or bulk-export CarrierScrub results, reason codes or Shield results as a data\n    product.\n- summary: No automated lookups outside API and batch upload\n  text: Do not use automated means to run lookups beyond the API\
  \ and batch upload we provide.\n- summary: No Shield checks without freight reason\n  text: Do not run Shield checks on numbers you have no freight-related reason to check.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: Do not resell, redistribute, or bulk-export CarrierScrub results, reason codes or Shield results as a data\n    product.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Utah, USA\n  text: These terms are governed by the laws of the State of Utah, without regard to its conflict-of-law principles.\nliability_cap:\n  text: CarrierScrub's total liability for any claim arising from the service is limited to the fees you paid in\n    the preceding twelve months.\ntermination_notice:\n  period: null\n  text: You may stop using the service at any time; Section 11 governs what happens to billing when you do.\nchange_notice:\n  period: null\n  text: material changes are announced in\
  \ the product before they apply.\nrate_or_usage_limits_referenced:\n  text: Calls are rate-limited per brokerage per day, with the limit and its reset time stated in the error you\n    get when you reach it;\n"
source_yaml_url: https://artifacts.apis.io/carrierscrub-com/terms/carrierscrub-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 10 quoted statements, read from CarrierScrub's own page on 2026-11-09.
synthetic: false
tags:
- carrier-vetting
- Freight Brokerage
- FMCSA Data
---
