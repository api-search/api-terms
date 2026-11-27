---
api_specs:
- filename: concentrate-decisions-api-openapi.yml
  format: yaml
  label: Concentrate Decisions API
  slug: concentrate-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concentrate/openapi/concentrate-decisions-api-openapi.yml
- filename: concentrate-messages-api-openapi.yml
  format: yaml
  label: Concentrate Messages API
  slug: concentrate-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concentrate/openapi/concentrate-messages-api-openapi.yml
- filename: concentrate-models-api-openapi.yml
  format: yaml
  label: Concentrate Models API
  slug: concentrate-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concentrate/openapi/concentrate-models-api-openapi.yml
- filename: concentrate-responses-api-openapi.yml
  format: yaml
  label: Concentrate Responses API
  slug: concentrate-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concentrate/openapi/concentrate-responses-api-openapi.yml
- filename: concentrate-systemone-api-openapi.yml
  format: yaml
  label: Concentrate Systemone API
  slug: concentrate-systemone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concentrate/openapi/concentrate-systemone-api-openapi.yml
- filename: concentrate-chat-completions-api-openapi.yml
  format: yaml
  label: Concentrate Chat Completions API
  slug: concentrate-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concentrate/openapi/concentrate-chat-completions-api-openapi.yml
claim_count: 13
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: conditional
    text: Upon termination, Customer will cease all use of the Services and destroy any cached or derived materials.
  change_notice:
    period: null
    text: Changes that materially alter the rights or obligations under this Agreement will become effective upon prior notice to Customer through reasonable means, which may include dashboard notifications, email, or posting the updated Agreement.
  effective_date: 'Last Updated: September 10, 2026'
  governing_law:
    jurisdiction: Delaware, USA
    text: This Agreement and any disputes arising from it are governed by and construed in accordance with the laws of the State of Delaware, without regard to conflicts-of-law principles.
  liability_cap:
    text: IN NO EVENT WILL CONCENTRATE OR CUSTOMER'S AGGREGATE LIABILITY ARISING OUT OF OR RELATED TO THIS AGREEMENT UNDER ANY LEGAL OR EQUITABLE THEORY, INCLUDING BREACH OF CONTRACT, TORT (INCLUDING NEGLIGENCE), STRICT LIABILITY, AND OTHERWISE EXCEED THE TOTAL AMOUNTS PAID TO CONCENTRATE UNDER THIS AGREEMENT IN THE TWELVE (12) MONTH PERIOD IMMEDIATELY PRECEDING THE EVENT GIVING RISE TO THE CLAIM.
  permitted_use:
  - summary: Internal business use license
    text: limited, non-exclusive, non-transferable, non-sublicensable, revocable license to access and use the Services solely for Customer's internal business purposes
  - summary: Permitted scope of use
    text: (a) sending inference requests through the Concentrate AI Platform; (b) receiving Outputs; (c) configuring allowed routing, logging, and orchestration features; and (d) integrating the Services into Customer's internal workflows.
  prohibited_use:
  - summary: Resale or service-bureau use
    text: Resell, sublicense, distribute, repackage, white-label, or provide the Services on a service-bureau basis without Concentrate's express prior written consent.
  - summary: Building datasets for ML without permission
    text: Use the Services to create datasets, training corpuses, or evaluation sets for machine learning or LLM development unless explicitly permitted in writing.
  - summary: Reverse engineering and model probing
    text: Attempt to reverse engineer, decompile, disassemble, derive source code or underlying algorithms, reconstruct system architecture, or extract any aspect of the Services, routing intelligence, or proprietary platform logic.
  - summary: Publishing benchmarks
    text: Publish, disclose, or use for competitive purposes any benchmark results, latency tests, performance analyses, uptime comparisons, or evaluations derived from the Services.
  rate_or_usage_limits_referenced:
    text: Bypass, disable, modify, or interfere with any usage limits, authentication mechanisms, security controls, token billing logic, breakage logic, or platform restrictions.
  redistribution:
    stance: conditional
    text: Resell, sublicense, distribute, repackage, white-label, or provide the Services on a service-bureau basis without Concentrate's express prior written consent.
  termination_notice:
    period: thirty (30) days
    text: Customer may terminate this Agreement, in its sole discretion, with thirty (30) days written notice.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Concentrate
provenance_date: '2026-11-09'
provider_name: Concentrate
provider_slug: concentrate
slug: concentrate-terms-of-service
source_date: '2026-11-09'
source_filename: concentrate-terms-of-service.yml
source_heading: Terms of Service
source_page: https://concentrate.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Concentrate\naid: concentrate\nurl: https://concentrate.ai/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last Updated: September 10, 2026'\npermitted_use:\n- summary: Internal business use license\n  text: limited, non-exclusive, non-transferable, non-sublicensable, revocable license to access and use the Services\n    solely for Customer's internal business purposes\n- summary: Permitted scope of use\n  text: (a) sending inference requests through the Concentrate AI Platform; (b) receiving Outputs; (c) configuring\n    allowed routing, logging, and orchestration features; and (d) integrating\
  \ the Services into Customer's internal\n    workflows.\nprohibited_use:\n- summary: Resale or service-bureau use\n  text: Resell, sublicense, distribute, repackage, white-label, or provide the Services on a service-bureau basis\n    without Concentrate's express prior written consent.\n- summary: Building datasets for ML without permission\n  text: Use the Services to create datasets, training corpuses, or evaluation sets for machine learning or LLM development\n    unless explicitly permitted in writing.\n- summary: Reverse engineering and model probing\n  text: Attempt to reverse engineer, decompile, disassemble, derive source code or underlying algorithms, reconstruct\n    system architecture, or extract any aspect of the Services, routing intelligence, or proprietary platform logic.\n- summary: Publishing benchmarks\n  text: Publish, disclose, or use for competitive purposes any benchmark results, latency tests, performance analyses,\n    uptime comparisons, or evaluations derived\
  \ from the Services.\ncaching:\n  stance: conditional\n  max_duration: null\n  text: Upon termination, Customer will cease all use of the Services and destroy any cached or derived materials.\nredistribution:\n  stance: conditional\n  text: Resell, sublicense, distribute, repackage, white-label, or provide the Services on a service-bureau basis\n    without Concentrate's express prior written consent.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Delaware, USA\n  text: This Agreement and any disputes arising from it are governed by and construed in accordance with the laws\n    of the State of Delaware, without regard to conflicts-of-law principles.\nliability_cap:\n  text: IN NO EVENT WILL CONCENTRATE OR CUSTOMER'S AGGREGATE LIABILITY ARISING OUT OF OR RELATED TO THIS AGREEMENT\n    UNDER ANY LEGAL OR EQUITABLE THEORY, INCLUDING BREACH OF CONTRACT, TORT (INCLUDING NEGLIGENCE), STRICT LIABILITY,\n    AND OTHERWISE EXCEED THE TOTAL AMOUNTS PAID TO CONCENTRATE\
  \ UNDER THIS AGREEMENT IN THE TWELVE (12) MONTH PERIOD\n    IMMEDIATELY PRECEDING THE EVENT GIVING RISE TO THE CLAIM.\ntermination_notice:\n  period: thirty (30) days\n  text: Customer may terminate this Agreement, in its sole discretion, with thirty (30) days written notice.\nchange_notice:\n  period: null\n  text: Changes that materially alter the rights or obligations under this Agreement will become effective upon\n    prior notice to Customer through reasonable means, which may include dashboard notifications, email, or posting\n    the updated Agreement.\nrate_or_usage_limits_referenced:\n  text: Bypass, disable, modify, or interfere with any usage limits, authentication mechanisms, security controls,\n    token billing logic, breakage logic, or platform restrictions.\n"
source_yaml_url: https://artifacts.apis.io/concentrate/terms/concentrate-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 13 quoted statements, read from Concentrate's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- LLM
- Gateways
- Platform
---
