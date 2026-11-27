---
api_specs:
- filename: validic-devices-api-openapi.yml
  format: yaml
  label: Validic Devices API
  slug: validic-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validic/openapi/validic-devices-api-openapi.yml
- filename: validic-marketplace-connections-api-openapi.yml
  format: yaml
  label: Validic Marketplace & Connections API
  slug: validic-marketplace-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validic/openapi/validic-marketplace-connections-api-openapi.yml
- filename: validic-observations-data-api-openapi.yml
  format: yaml
  label: Validic Observations & Data API
  slug: validic-observations-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validic/openapi/validic-observations-data-api-openapi.yml
- filename: validic-push-service-api-openapi.yml
  format: yaml
  label: Validic Push Service API
  slug: validic-push-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validic/openapi/validic-push-service-api-openapi.yml
- filename: validic-streaming-api-openapi.yml
  format: yaml
  label: Validic Streaming API
  slug: validic-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validic/openapi/validic-streaming-api-openapi.yml
- filename: validic-users-api-openapi.yml
  format: yaml
  label: Validic Users API
  slug: validic-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validic/openapi/validic-users-api-openapi.yml
- filename: validic-measurements-api-openapi.yml
  format: yaml
  label: Validic Measurements API
  slug: validic-measurements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validic/openapi/validic-measurements-api-openapi.yml
- filename: validic-organizations-api-openapi.yml
  format: yaml
  label: Validic Organizations API
  slug: validic-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validic/openapi/validic-organizations-api-openapi.yml
- filename: validic-streams-api-openapi.yml
  format: yaml
  label: Validic Streams API
  slug: validic-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validic/openapi/validic-streams-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: true
    text: owners of Apps may require data attribution such that when data generated using their respective App is displayed to a Connected User or Client Customer, such App owner, the name of the App, and/or certain other information relating thereto be displayed.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: Validic shall provide Client with notice (via email is sufficient) as soon as is commercially practicable of any such discontinuance of support for any App
  effective_date: 'Last Updated: August 13, 2025'
  governing_law:
    jurisdiction: North Carolina, USA
    text: This Agreement shall be governed by and construed in accordance with the internal laws of the State of North Carolina, without giving effect to the principles of conflicts of law.
  liability_cap:
    text: OR (B) ANY DIRECT DAMAGES OR OTHER AMOUNT IN EXCESS OF THE CUMULATIVE FEES ACTUALLY RECEIVED BY VALIDIC UNDER THIS AGREEMENT DURING THE 12 MONTH PERIOD IMMEDIATELY PRECEDING THE EVENT GIVING RISE TO SUCH LIABILITY.
  permitted_use:
  - summary: Non-exclusive API access and use
    text: Validic hereby grants to Client, and Client accepts, a non-exclusive
  - summary: Use of Authorized Data for Permitted Uses
    text: Client shall (and ensure that its Customers shall) not use or disclose any Connected User's Authorized Data for any purpose other than the Permitted Uses without the express prior written consent of the Connected User.
  prohibited_use:
  - summary: Reverse engineering, modification and derivative works
    text: (i) modify, alter, revise, decompile, disassemble, reverse engineer, create derivative works or attempt to derive the source code of the Service
  - summary: Competitive or benchmarking use
    text: (vii) access the Service in order to build a competitive product or service
  - summary: Unlawful or unintended use
    text: (iii) use the Service in a way not intended by Validic or for any unlawful purpose
  rate_or_usage_limits_referenced:
    text: fees are based on the level of Service purchased (e.g., number of permitted Connected Users and included deployments) and not actual usage
  redistribution:
    stance: conditional
    text: (ii) lease, rent, sublicense, distribute or otherwise make available the Service, in whole or in part, to any third party other than Client Customers and their Connected Users
  termination_notice:
    period: 30 days
    text: unless either party gives the other party notice of non-renewal at least 30 days before the end of the relevant license term.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Validic
provenance_date: '2026-11-10'
provider_name: Validic
provider_slug: validic
slug: validic-terms-of-service
source_date: '2026-11-10'
source_filename: validic-terms-of-service.yml
source_heading: Terms of Service
source_page: https://validic.com/online-service-agreement-inform/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Validic\naid: validic\nurl: https://validic.com/online-service-agreement-inform/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: 'Last Updated: August 13, 2025'\npermitted_use:\n- summary: Non-exclusive API access and use\n  text: Validic hereby grants to Client, and Client accepts, a non-exclusive\n- summary: Use of Authorized Data for Permitted Uses\n  text: Client shall (and ensure that its Customers shall) not use or disclose any Connected User's Authorized Data\n    for any purpose other than the Permitted Uses without the express prior written consent of the Connected User.\nprohibited_use:\n\
  - summary: Reverse engineering, modification and derivative works\n  text: (i) modify, alter, revise, decompile, disassemble, reverse engineer, create derivative works or attempt\n    to derive the source code of the Service\n- summary: Competitive or benchmarking use\n  text: (vii) access the Service in order to build a competitive product or service\n- summary: Unlawful or unintended use\n  text: (iii) use the Service in a way not intended by Validic or for any unlawful purpose\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: (ii) lease, rent, sublicense, distribute or otherwise make available the Service, in whole or in part, to\n    any third party other than Client Customers and their Connected Users\nattribution:\n  required: true\n  text: owners of Apps may require data attribution such that when data generated using their respective App is\n    displayed to a Connected User or Client Customer, such App owner, the\
  \ name of the App, and/or certain other\n    information relating thereto be displayed.\ngoverning_law:\n  jurisdiction: North Carolina, USA\n  text: This Agreement shall be governed by and construed in accordance with the internal laws of the State of North\n    Carolina, without giving effect to the principles of conflicts of law.\nliability_cap:\n  text: OR (B) ANY DIRECT DAMAGES OR OTHER AMOUNT IN EXCESS OF THE CUMULATIVE FEES ACTUALLY RECEIVED BY VALIDIC\n    UNDER THIS AGREEMENT DURING THE 12 MONTH PERIOD IMMEDIATELY PRECEDING THE EVENT GIVING RISE TO SUCH LIABILITY.\ntermination_notice:\n  period: 30 days\n  text: unless either party gives the other party notice of non-renewal at least 30 days before the end of the relevant\n    license term.\nchange_notice:\n  period: null\n  text: Validic shall provide Client with notice (via email is sufficient) as soon as is commercially practicable\n    of any such discontinuance of support for any App\nrate_or_usage_limits_referenced:\n  text:\
  \ fees are based on the level of Service purchased (e.g., number of permitted Connected Users and included\n    deployments) and not actual usage\n"
source_yaml_url: https://artifacts.apis.io/validic/terms/validic-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from Validic's own page on 2026-11-10.
synthetic: false
tags:
- Health Data
- Digital Health
- Wearables
- Remote Patient Monitoring
- Health IoT
- Interoperability
- HIPAA
---
