---
api_specs:
- filename: placer-account-info-api-openapi.yml
  format: yaml
  label: Placer Account Info API
  slug: placer-account-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placer/openapi/placer-account-info-api-openapi.yml
- filename: placer-loyalty-reports-api-openapi.yml
  format: yaml
  label: Placer Loyalty Reports API
  slug: placer-loyalty-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placer/openapi/placer-loyalty-reports-api-openapi.yml
- filename: placer-manage-pois-api-openapi.yml
  format: yaml
  label: Placer Manage POIs API
  slug: placer-manage-pois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placer/openapi/placer-manage-pois-api-openapi.yml
- filename: placer-ranking-reports-api-openapi.yml
  format: yaml
  label: Placer Ranking Reports API
  slug: placer-ranking-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placer/openapi/placer-ranking-reports-api-openapi.yml
- filename: placer-retail-sales-reports-api-openapi.yml
  format: yaml
  label: Placer Retail Sales Reports API
  slug: placer-retail-sales-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placer/openapi/placer-retail-sales-reports-api-openapi.yml
- filename: placer-trade-area-reports-api-openapi.yml
  format: yaml
  label: Placer Trade Area Reports API
  slug: placer-trade-area-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placer/openapi/placer-trade-area-reports-api-openapi.yml
- filename: placer-visitor-journey-reports-api-openapi.yml
  format: yaml
  label: Placer Visitor Journey Reports API
  slug: placer-visitor-journey-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placer/openapi/placer-visitor-journey-reports-api-openapi.yml
- filename: placer-visits-reports-api-openapi.yml
  format: yaml
  label: Placer Visits Reports API
  slug: placer-visits-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placer/openapi/placer-visits-reports-api-openapi.yml
claim_count: 13
description: ''
doc:
  attribution:
    required: true
    text: you must include an attribution to Placer and comply with other terms and conditions, if any, that Placer may specify when providing its consent.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: all amended terms shall automatically be effective immediately when posted, and you will be deemed to have accepted such changes by continuing to use the Services.
  effective_date: Dec 27, 2022
  governing_law:
    jurisdiction: California, USA
    text: The Agreement shall be governed by the laws of the State of California without regard to conflict of laws provisions.
  liability_cap:
    text: UNDER NO CIRCUMSTANCES WILL THE PLACER PARTIES IN THE AGGREGATE BE LIABLE TO YOU FOR MORE THAN THE AMOUNT YOU HAVE PAID TO PLACER FOR THE SERVICES IN THE NINETY (90) DAYS IMMEDIATELY PRECEDING THE DATE ON WHICH YOU FIRST ASSERT ANY APPLICABLE CLAIM.
  permitted_use:
  - summary: Limited license to access and use Services
    text: Placer hereby grants to you a limited, revocable, non-exclusive, non-sublicensable, non-transferable license to access and use the Services.
  - summary: Internal business use of Placer data
    text: any data provided by Placer may be used solely for your internal business purposes.
  prohibited_use:
  - summary: Reverse engineering and re-identification
    text: reverse engineer, decompile, disassemble or otherwise attempt to discover the source code, object code or underlying structure, ideas, know-how or algorithms relevant to the Services
  - summary: Re-identifying anonymized data
    text: re-identify any anonymized or statistical data provided by Placer
  - summary: Competing products
    text: use the Services in connection with any products, services, or activities that compete with Placer.
  - summary: Building user profiles from Placer Data
    text: You shall not attempt to build a user profile for a given individual or device based on the Placer Data
  - summary: Restricted decision and surveillance uses
    text: 'you shall not use, license, sub-license or distribute the Placer Data or any data derived from Placer Data, for any of the following purposes: (a) in connection with establishing eligibility for employment, health care, credit or insurance'
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: You shall not distribute, sublicense, display, or otherwise provide to third parties any data provided by Placer
  termination_notice:
    period: null
    text: You may terminate your use of the Services at any time for any reason. Placer may terminate the Agreement and your access to the Services (or, at Placer’s discretion, applicable portions of the Services) at any time for any reason.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Placer
provenance_date: '2026-11-10'
provider_name: Placer
provider_slug: placer
slug: placer-terms-of-service
source_date: '2026-11-10'
source_filename: placer-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.placer.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Placer\naid: placer\nurl: https://www.placer.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Dec 27, 2022\npermitted_use:\n- summary: Limited license to access and use Services\n  text: Placer hereby grants to you a limited, revocable, non-exclusive, non-sublicensable, non-transferable license\n    to access and use the Services.\n- summary: Internal business use of Placer data\n  text: any data provided by Placer may be used solely for your internal business purposes.\nprohibited_use:\n- summary: Reverse engineering and re-identification\n  text: reverse engineer, decompile, disassemble\
  \ or otherwise attempt to discover the source code, object code or\n    underlying structure, ideas, know-how or algorithms relevant to the Services\n- summary: Re-identifying anonymized data\n  text: re-identify any anonymized or statistical data provided by Placer\n- summary: Competing products\n  text: use the Services in connection with any products, services, or activities that compete with Placer.\n- summary: Building user profiles from Placer Data\n  text: You shall not attempt to build a user profile for a given individual or device based on the Placer Data\n- summary: Restricted decision and surveillance uses\n  text: 'you shall not use, license, sub-license or distribute the Placer Data or any data derived from Placer Data,\n    for any of the following purposes: (a) in connection with establishing eligibility for employment, health care,\n    credit or insurance'\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text:\
  \ You shall not distribute, sublicense, display, or otherwise provide to third parties any data provided by\n    Placer\nattribution:\n  required: true\n  text: you must include an attribution to Placer and comply with other terms and conditions, if any, that Placer\n    may specify when providing its consent.\ngoverning_law:\n  jurisdiction: California, USA\n  text: The Agreement shall be governed by the laws of the State of California without regard to conflict of laws\n    provisions.\nliability_cap:\n  text: UNDER NO CIRCUMSTANCES WILL THE PLACER PARTIES IN THE AGGREGATE BE LIABLE TO YOU FOR MORE THAN THE AMOUNT\n    YOU HAVE PAID TO PLACER FOR THE SERVICES IN THE NINETY (90) DAYS IMMEDIATELY PRECEDING THE DATE ON WHICH YOU\n    FIRST ASSERT ANY APPLICABLE CLAIM.\ntermination_notice:\n  period: null\n  text: You may terminate your use of the Services at any time for any reason. Placer may terminate the Agreement\n    and your access to the Services (or, at Placer’s discretion, applicable\
  \ portions of the Services) at any time\n    for any reason.\nchange_notice:\n  period: null\n  text: all amended terms shall automatically be effective immediately when posted, and you will be deemed to have\n    accepted such changes by continuing to use the Services.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/placer/terms/placer-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
summary_line: 13 quoted statements, read from Placer's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Location Analytics
- Foot Traffic
- Geospatial
- Retail Analytics
- Real Estate
- Consumer Insights
- Data
---
