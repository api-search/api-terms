---
api_specs:
- filename: ritten-calendar-api-openapi.yml
  format: yaml
  label: Ritten Calendar API
  slug: ritten-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ritten/openapi/ritten-calendar-api-openapi.yml
- filename: ritten-cases-api-openapi.yml
  format: yaml
  label: Ritten Cases API
  slug: ritten-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ritten/openapi/ritten-cases-api-openapi.yml
- filename: ritten-contacts-api-openapi.yml
  format: yaml
  label: Ritten Contacts API
  slug: ritten-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ritten/openapi/ritten-contacts-api-openapi.yml
- filename: ritten-encounters-api-openapi.yml
  format: yaml
  label: Ritten Encounters API
  slug: ritten-encounters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ritten/openapi/ritten-encounters-api-openapi.yml
- filename: ritten-facilities-api-openapi.yml
  format: yaml
  label: Ritten Facilities API
  slug: ritten-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ritten/openapi/ritten-facilities-api-openapi.yml
- filename: ritten-forms-api-openapi.yml
  format: yaml
  label: Ritten Forms API
  slug: ritten-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ritten/openapi/ritten-forms-api-openapi.yml
- filename: ritten-insights-api-openapi.yml
  format: yaml
  label: Ritten Insights API
  slug: ritten-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ritten/openapi/ritten-insights-api-openapi.yml
- filename: ritten-insurance-api-openapi.yml
  format: yaml
  label: Ritten Insurance API
  slug: ritten-insurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ritten/openapi/ritten-insurance-api-openapi.yml
- filename: ritten-organizations-api-openapi.yml
  format: yaml
  label: Ritten Organizations API
  slug: ritten-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ritten/openapi/ritten-organizations-api-openapi.yml
- filename: ritten-patients-api-openapi.yml
  format: yaml
  label: Ritten Patients API
  slug: ritten-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ritten/openapi/ritten-patients-api-openapi.yml
- filename: ritten-programs-api-openapi.yml
  format: yaml
  label: Ritten Programs API
  slug: ritten-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ritten/openapi/ritten-programs-api-openapi.yml
- filename: ritten-tasks-api-openapi.yml
  format: yaml
  label: Ritten Tasks API
  slug: ritten-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ritten/openapi/ritten-tasks-api-openapi.yml
- filename: ritten-users-api-openapi.yml
  format: yaml
  label: Ritten Users API
  slug: ritten-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ritten/openapi/ritten-users-api-openapi.yml
- filename: ritten-webhooks-api-openapi.yml
  format: yaml
  label: Ritten Webhooks API
  slug: ritten-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ritten/openapi/ritten-webhooks-api-openapi.yml
- filename: ritten-oauth-api-openapi.yml
  format: yaml
  label: Ritten OAUTH API
  slug: ritten-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ritten/openapi/ritten-oauth-api-openapi.yml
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
    period: forty-five (45) days
    text: Ritten reserves the right to modify the Fees payable hereunder upon written notice to Provider at least forty-five (45) days prior to the end of the then-current term.
  governing_law:
    jurisdiction: State of Delaware
    text: This Agreement shall be governed by and interpreted in accordance with the laws of the State of Delaware exclusive of conflict or choice-of-law rules.
  liability_cap:
    text: null
  permitted_use:
  - summary: Limited SaaS access license
    text: Ritten grants to Provider during the term of this Agreement a limited non-exclusive, non-transferable, non-sub-licensable license to access the Ritten Platform on SaaS basis, solely in accordance with the Documentation
  prohibited_use:
  - summary: Modification, reverse engineering, redistribution
    text: 'Provider shall not, and shall not permit any third party to: (a) use or access the Ritten Platform or Documentation other than in accordance with the terms of this Agreement; (b) modify, adapt, alter, translate, or create derivative works from the Ritten Platform or Documentation'
  - summary: Competitors and benchmarking
    text: YOU MAY NOT ACCESS THE SERVICES IF YOU ARE A DIRECT COMPETITOR OF RITTEN, EXCEPT WITH RITTEN‘S PRIOR WRITTEN CONSENT.
  - summary: No performance monitoring or benchmarking
    text: IN ADDITION, YOU MAY NOT ACCESS THE SERVICES FOR PURPOSES OF MONITORING THEIR AVAILABILITY, PERFORMANCE OR FUNCTIONALITY, OR FOR ANY OTHER BENCHMARKING OR COMPETITIVE PURPOSES.
  rate_or_usage_limits_referenced:
    text: In the event Provider exceeds the limitations relating to Patients and/or Authorized Users (as set forth on the Order Form or SOW), including with respect to Active Charts, Provider agrees to pay any additional per-patient amounts and/or per-user amounts
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Ritten
provenance_date: '2026-11-10'
provider_name: Ritten
provider_slug: ritten
slug: ritten-terms-of-service
source_date: '2026-11-10'
source_filename: ritten-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.ritten.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Ritten\naid: ritten\nurl: https://www.ritten.io/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Limited SaaS access license\n  text: Ritten grants to Provider during the term of this Agreement a limited non-exclusive, non-transferable, non-sub-licensable\n    license to access the Ritten Platform on SaaS basis, solely in accordance with the Documentation\nprohibited_use:\n- summary: Modification, reverse engineering, redistribution\n  text: 'Provider shall not, and shall not permit any third party to: (a) use or access the Ritten Platform or Documentation\n \
  \   other than in accordance with the terms of this Agreement; (b) modify, adapt, alter, translate, or create derivative\n    works from the Ritten Platform or Documentation'\n- summary: Competitors and benchmarking\n  text: YOU MAY NOT ACCESS THE SERVICES IF YOU ARE A DIRECT COMPETITOR OF RITTEN, EXCEPT WITH RITTEN‘S PRIOR WRITTEN\n    CONSENT.\n- summary: No performance monitoring or benchmarking\n  text: IN ADDITION, YOU MAY NOT ACCESS THE SERVICES FOR PURPOSES OF MONITORING THEIR AVAILABILITY, PERFORMANCE\n    OR FUNCTIONALITY, OR FOR ANY OTHER BENCHMARKING OR COMPETITIVE PURPOSES.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: State of Delaware\n  text: This Agreement shall be governed by and interpreted in accordance with the laws of the State of Delaware\n    exclusive of conflict or choice-of-law rules.\nliability_cap:\n  text: null\n\
  termination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: forty-five (45) days\n  text: Ritten reserves the right to modify the Fees payable hereunder upon written notice to Provider at least\n    forty-five (45) days prior to the end of the then-current term.\nrate_or_usage_limits_referenced:\n  text: In the event Provider exceeds the limitations relating to Patients and/or Authorized Users (as set forth\n    on the Order Form or SOW), including with respect to Active Charts, Provider agrees to pay any additional per-patient\n    amounts and/or per-user amounts\n"
source_yaml_url: https://artifacts.apis.io/ritten/terms/ritten-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- change_notice
- rate_or_usage_limits_referenced
summary_line: 7 quoted statements, read from Ritten's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Behavioral Health
- Electronic Health Records
- Healthcare
- Practice Management
- HIPAA
- Revenue Cycle Management
- Clinical Documentation
- Telehealth
- OpenAPI
- Webhook
- Behavioral Health API
- Substance Use Treatment
- 42 CFR Part 2
- Mental Health
---
