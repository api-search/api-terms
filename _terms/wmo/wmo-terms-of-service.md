---
api_specs:
- filename: wmo-jobs-api-openapi.yml
  format: yaml
  label: World Meteorological Organization Jobs API
  slug: wmo-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wmo/openapi/wmo-jobs-api-openapi.yml
- filename: wmo-pywcmp-wis2-wcmp2-ets-api-openapi.yml
  format: yaml
  label: World Meteorological Organization Pywcmp Wis2 Wcmp2 Ets API
  slug: wmo-pywcmp-wis2-wcmp2-ets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wmo/openapi/wmo-pywcmp-wis2-wcmp2-ets-api-openapi.yml
- filename: wmo-pywcmp-wis2-wcmp2-kpi-api-openapi.yml
  format: yaml
  label: World Meteorological Organization Pywcmp Wis2 Wcmp2 Kpi API
  slug: wmo-pywcmp-wis2-wcmp2-kpi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wmo/openapi/wmo-pywcmp-wis2-wcmp2-kpi-api-openapi.yml
- filename: wmo-server-api-openapi.yml
  format: yaml
  label: World Meteorological Organization Server API
  slug: wmo-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wmo/openapi/wmo-server-api-openapi.yml
- filename: wmo-wis2-discovery-metadata-api-openapi.yml
  format: yaml
  label: World Meteorological Organization Wis2 Discovery Metadata API
  slug: wmo-wis2-discovery-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wmo/openapi/wmo-wis2-discovery-metadata-api-openapi.yml
claim_count: 3
description: ''
doc:
  attribution:
    required: true
    text: Acknowledgement must be given to the WMO World Weather Information Service ( https://worldweather.wmo.int ) as the source of information.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: null
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Download city forecast and climatological data
    text: 'The forecast and climatological information of each city are available for downloading at:'
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: conditional
    text: The forecast and climatological information of the WWIS website must be reproduced accurately.
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: World Meteorological Organization
provenance_date: '2026-11-10'
provider_name: World Meteorological Organization
provider_slug: wmo
slug: wmo-terms-of-service
source_date: '2026-11-10'
source_filename: wmo-terms-of-service.yml
source_heading: Terms of Service
source_page: https://worldweather.wmo.int/en/dataguide.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: World Meteorological Organization\naid: wmo\nurl: https://worldweather.wmo.int/en/dataguide.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Download city forecast and climatological data\n  text: 'The forecast and climatological information of each city are available for downloading at:'\nprohibited_use: []\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: The forecast and climatological information of the WWIS website must be reproduced accurately.\nattribution:\n  required: true\n  text: Acknowledgement must\
  \ be given to the WMO World Weather Information Service ( https://worldweather.wmo.int\n    ) as the source of information.\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/wmo/terms/wmo-terms-of-service.yml
stated_fields:
- permitted_use
- redistribution
- attribution
summary_line: 3 quoted statements, read from World Meteorological Organization's own page on 2026-11-10.
synthetic: false
tags:
- Weather
- Climate
- Hydrology
- Meteorology
- International Organization
- United Nations
- Open Data
---
