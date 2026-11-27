---
api_specs:
- filename: aclaimant-answers-api-openapi.yml
  format: yaml
  label: Aclaimant Answers API
  slug: aclaimant-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aclaimant/openapi/aclaimant-answers-api-openapi.yml
- filename: aclaimant-bulk-api-openapi.yml
  format: yaml
  label: Aclaimant Bulk API
  slug: aclaimant-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aclaimant/openapi/aclaimant-bulk-api-openapi.yml
- filename: aclaimant-companies-api-openapi.yml
  format: yaml
  label: Aclaimant Companies API
  slug: aclaimant-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aclaimant/openapi/aclaimant-companies-api-openapi.yml
- filename: aclaimant-exposures-api-openapi.yml
  format: yaml
  label: Aclaimant Exposures API
  slug: aclaimant-exposures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aclaimant/openapi/aclaimant-exposures-api-openapi.yml
- filename: aclaimant-incidents-api-openapi.yml
  format: yaml
  label: Aclaimant Incidents API
  slug: aclaimant-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aclaimant/openapi/aclaimant-incidents-api-openapi.yml
- filename: aclaimant-policies-api-openapi.yml
  format: yaml
  label: Aclaimant Policies API
  slug: aclaimant-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aclaimant/openapi/aclaimant-policies-api-openapi.yml
- filename: aclaimant-policy-programs-api-openapi.yml
  format: yaml
  label: Aclaimant Policy Programs API
  slug: aclaimant-policy-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aclaimant/openapi/aclaimant-policy-programs-api-openapi.yml
claim_count: 8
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
    text: upon thirty (30) days prior notice to Customer (which may be sent by email)
  effective_date: last updated Jan 1, 2025
  governing_law:
    jurisdiction: Michigan
    text: This Agreement shall be governed by the laws of the State of Michigan without regard to its conflict of laws provisions.
  liability_cap:
    text: (D) FOR ANY AMOUNTS THAT, TOGETHER WITH AMOUNTS ASSOCIATED WITH ALL OTHER CLAIMS, EXCEED THE FEES PAID BY CUSTOMER TO COMPANY FOR THE SERVICES UNDER THIS AGREEMENT IN THE 12 MONTHS PRIOR TO THE ACT THAT GAVE RISE TO THE LIABILITY
  permitted_use:
  - summary: Limited software license during term
    text: Company hereby grants Customer a non-exclusive, non-transferable, non-sub-licensable license to use such Software during the Term only in connection with the Services.
  prohibited_use:
  - summary: No reverse engineering or derivative works
    text: reverse engineer, decompile, disassemble or otherwise attempt to discover the source code, object code or underlying structure, ideas, know-how or algorithms relevant to the Services
  - summary: No timesharing or service bureau use
    text: use the Services or any Software for timesharing or service bureau purposes or otherwise for the benefit of a third
  rate_or_usage_limits_referenced:
    text: If Customer’s use of the Services exceeds the Service Capacity set forth on the Order Form or otherwise requires the payment of additional fees
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: thirty (30) days
    text: either party may also terminate this Agreement upon thirty (30) days’ notice (or without notice in the case of nonpayment), if the other party materially breaches
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Aclaimant
provenance_date: '2026-11-09'
provider_name: Aclaimant
provider_slug: aclaimant
slug: aclaimant-terms-of-service
source_date: '2026-11-09'
source_filename: aclaimant-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.aclaimant.com/service-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Aclaimant\naid: aclaimant\nurl: https://www.aclaimant.com/service-agreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: last updated Jan 1, 2025\npermitted_use:\n- summary: Limited software license during term\n  text: Company hereby grants Customer a non-exclusive, non-transferable, non-sub-licensable license to use such\n    Software during the Term only in connection with the Services.\nprohibited_use:\n- summary: No reverse engineering or derivative works\n  text: reverse engineer, decompile, disassemble or otherwise attempt to discover the source code, object code or\n    underlying structure, ideas,\
  \ know-how or algorithms relevant to the Services\n- summary: No timesharing or service bureau use\n  text: use the Services or any Software for timesharing or service bureau purposes or otherwise for the benefit\n    of a third\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Michigan\n  text: This Agreement shall be governed by the laws of the State of Michigan without regard to its conflict of\n    laws provisions.\nliability_cap:\n  text: (D) FOR ANY AMOUNTS THAT, TOGETHER WITH AMOUNTS ASSOCIATED WITH ALL OTHER CLAIMS, EXCEED THE FEES PAID BY\n    CUSTOMER TO COMPANY FOR THE SERVICES UNDER THIS AGREEMENT IN THE 12 MONTHS PRIOR TO THE ACT THAT GAVE RISE TO\n    THE LIABILITY\ntermination_notice:\n  period: thirty (30) days\n  text: either party may also terminate this Agreement upon thirty (30) days’ notice (or without notice in the case\n\
  \    of nonpayment), if the other party materially breaches\nchange_notice:\n  period: thirty (30) days\n  text: upon thirty (30) days prior notice to Customer (which may be sent by email)\nrate_or_usage_limits_referenced:\n  text: If Customer’s use of the Services exceeds the Service Capacity set forth on the Order Form or otherwise\n    requires the payment of additional fees\n"
source_yaml_url: https://artifacts.apis.io/aclaimant/terms/aclaimant-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 8 quoted statements, read from Aclaimant's own page on 2026-11-09.
synthetic: false
tags:
- Risk Management
- Insurance
- Claims Management
- Incident Management
- Safety
- RMIS
- Workers Compensation
- OSHA
- Enterprise Risk Management
- Insurtech
---
