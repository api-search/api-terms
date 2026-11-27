---
api_specs:
- filename: icao-geo-api-openapi.yml
  format: yaml
  label: ICAO GEO API
  slug: icao-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icao/openapi/icao-geo-api-openapi.yml
- filename: icao-icao-api-openapi.yml
  format: yaml
  label: ICAO ICAO API
  slug: icao-icao-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icao/openapi/icao-icao-api-openapi.yml
- filename: icao-infomation-api-openapi.yml
  format: yaml
  label: ICAO Infomation API
  slug: icao-infomation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icao/openapi/icao-infomation-api-openapi.yml
- filename: icao-publication-api-openapi.yml
  format: yaml
  label: ICAO Publication API
  slug: icao-publication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icao/openapi/icao-publication-api-openapi.yml
- filename: icao-safety-api-openapi.yml
  format: yaml
  label: ICAO Safety API
  slug: icao-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icao/openapi/icao-safety-api-openapi.yml
- filename: icao-usoap-api-openapi.yml
  format: yaml
  label: ICAO USOAP API
  slug: icao-usoap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icao/openapi/icao-usoap-api-openapi.yml
claim_count: 12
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
    text: ICAO may in its sole discretio n modify the content of or limit, suspend or discontinue the Service and any of the APIs at any time, with or without notice.
  governing_law:
    jurisdiction: null
    text: Arbitration shall be conducted in accordance with the UNCITRAL Arbitration Rules then obtaining by a sole arbiter in Montreal and in the English language
  liability_cap:
    text: ICAO’s liability for such interruptions shall not exceed the amount paid by the Subscriber or Authorized User for access to the Service or to the APIs pro -rated in accordance with the period of non -availability.
  permitted_use:
  - summary: Non-commercial use within organization
    text: Access to and use of the Service and/or the APIs is hereby granted to the Subscriber and Authorised User solely for the purpose of non-commercial use and within their organization.
  prohibited_use:
  - summary: No rent, lease, license, sublicense or sell
    text: rent, lease, license, sublicense or sell the Service or the APIs
  - summary: No commercial derivative works
    text: create derivative works from the Service and the APIs for commercial purposes
  - summary: No copying or downloading beyond permitted use
    text: abstract, download, store, reproduce, transmit, display, copy, distribute or use the Service or the APIs other than as permitted by paragraph 1 above
  - summary: No reverse engineering
    text: decompile, disassemble or reverse engineer any of the software programmes, databases or other systems used by ICAO to provide the Service or the APIs
  - summary: No publishing without authorization
    text: publish any part of the Service or the APIs without the prior written authorization of ICAO
  - summary: No illegal or abusive use
    text: 'use the Service, or any of the APIs available on the Service: for any illegal purpose'
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: rent, lease, license, sublicense or sell the Service or the APIs, including the technical documentation for the implementation of, and the credentials for accessing, the Service and the APIs
  termination_notice:
    period: null
    text: ICAO may terminate with immediate effect access to and use of the Service and the APIs granted hereunder and take any measures deemed necessary if Subscribers or Authorized Users fail to comply with the present Terms and Conditions.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: ICAO
provenance_date: '2026-11-09'
provider_name: ICAO
provider_slug: icao
slug: icao-terms-of-service
source_date: '2026-11-09'
source_filename: icao-terms-of-service.yml
source_heading: Terms of Service
source_page: https://unitingaviation.com/wp-content/uploads/2021/09/User-Terms-and-Condtions-for-ICAO-API-Data-Service-APIs-LEB_FINAL_13.04.21.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: ICAO\naid: icao\nurl: https://unitingaviation.com/wp-content/uploads/2021/09/User-Terms-and-Condtions-for-ICAO-API-Data-Service-APIs-LEB_FINAL_13.04.21.pdf\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Non-commercial use within organization\n  text: Access to and use of the Service and/or the APIs is hereby granted to the Subscriber and Authorised User\n    solely for the purpose of non-commercial use and within their organization.\nprohibited_use:\n- summary: No rent, lease, license, sublicense or sell\n  text: rent, lease, license, sublicense or sell the Service or the APIs\n\
  - summary: No commercial derivative works\n  text: create derivative works from the Service and the APIs for commercial purposes\n- summary: No copying or downloading beyond permitted use\n  text: abstract, download, store, reproduce, transmit, display, copy, distribute or use the Service or the APIs\n    other than as permitted by paragraph 1 above\n- summary: No reverse engineering\n  text: decompile, disassemble or reverse engineer any of the software programmes, databases or other systems used\n    by ICAO to provide the Service or the APIs\n- summary: No publishing without authorization\n  text: publish any part of the Service or the APIs without the prior written authorization of ICAO\n- summary: No illegal or abusive use\n  text: 'use the Service, or any of the APIs available on the Service: for any illegal purpose'\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: rent, lease, license, sublicense or sell the Service\
  \ or the APIs, including the technical documentation\n    for the implementation of, and the credentials for accessing, the Service and the APIs\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: Arbitration shall be conducted in accordance with the UNCITRAL Arbitration Rules then obtaining by a sole\n    arbiter in Montreal and in the English language\nliability_cap:\n  text: ICAO’s liability for such interruptions shall not exceed the amount paid by the Subscriber or Authorized\n    User for access to the Service or to the APIs pro -rated in accordance with the period of non -availability.\ntermination_notice:\n  period: null\n  text: ICAO may terminate with immediate effect access to and use of the Service and the APIs granted hereunder\n    and take any measures deemed necessary if Subscribers or Authorized Users fail to comply with the present Terms\n    and Conditions.\nchange_notice:\n  period: null\n  text: ICAO may in its sole discretio\
  \ n modify the content of or limit, suspend or discontinue the Service and\n    any of the APIs at any time, with or without notice.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/icao/terms/icao-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
summary_line: 12 quoted statements, read from ICAO's own page on 2026-11-09.
synthetic: false
tags:
- Airlines
- Airports
- Airspace
- Aviation
- Reference Data
- Standards
- United Nations
---
