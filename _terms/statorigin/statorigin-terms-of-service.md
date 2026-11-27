---
api_specs:
- filename: statorigin-indicators-api-openapi.yml
  format: yaml
  label: StatOrigin Indicators API
  slug: statorigin-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorigin/openapi/statorigin-indicators-api-openapi.yml
- filename: statorigin-industries-api-openapi.yml
  format: yaml
  label: StatOrigin Industries API
  slug: statorigin-industries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorigin/openapi/statorigin-industries-api-openapi.yml
- filename: statorigin-regions-api-openapi.yml
  format: yaml
  label: StatOrigin Regions API
  slug: statorigin-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorigin/openapi/statorigin-regions-api-openapi.yml
- filename: statorigin-search-api-openapi.yml
  format: yaml
  label: StatOrigin Search API
  slug: statorigin-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorigin/openapi/statorigin-search-api-openapi.yml
- filename: statorigin-sources-api-openapi.yml
  format: yaml
  label: StatOrigin Sources API
  slug: statorigin-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorigin/openapi/statorigin-sources-api-openapi.yml
- filename: statorigin-statistics-api-openapi.yml
  format: yaml
  label: StatOrigin Statistics API
  slug: statorigin-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorigin/openapi/statorigin-statistics-api-openapi.yml
claim_count: 7
description: ''
doc:
  attribution:
    required: true
    text: Attribution is required.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: A record can be corrected or superseded. The page and the API say when a later record has replaced one.
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Free to read and cite
    text: The figures are free to read and cite.
  - summary: Commercial use
    text: Commercial use is permitted.
  prohibited_use:
  - summary: No changing, deleting or inserting records via API or MCP
    text: You may not use either one to attempt to change, delete, or insert records, or to reach an admin route.
  rate_or_usage_limits_referenced:
    text: Daily limits are described on the MCP guide and the API guide .
  redistribution:
    stance: conditional
    text: The data StatOrigin’s compilation of records is published under CC BY 4.0 .
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: StatOrigin
provenance_date: '2026-11-10'
provider_name: StatOrigin
provider_slug: statorigin
slug: statorigin-terms-of-service
source_date: '2026-11-10'
source_filename: statorigin-terms-of-service.yml
source_heading: Terms of Service
source_page: https://statorigin.org/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: StatOrigin\naid: statorigin\nurl: https://statorigin.org/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Free to read and cite\n  text: The figures are free to read and cite.\n- summary: Commercial use\n  text: Commercial use is permitted.\nprohibited_use:\n- summary: No changing, deleting or inserting records via API or MCP\n  text: You may not use either one to attempt to change, delete, or insert records, or to reach an admin route.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: The data StatOrigin’s\
  \ compilation of records is published under CC BY 4.0 .\nattribution:\n  required: true\n  text: Attribution is required.\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: A record can be corrected or superseded. The page and the API say when a later record has replaced one.\nrate_or_usage_limits_referenced:\n  text: Daily limits are described on the MCP guide and the API guide .\n"
source_yaml_url: https://artifacts.apis.io/statorigin/terms/statorigin-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- change_notice
- rate_or_usage_limits_referenced
summary_line: 7 quoted statements, read from StatOrigin's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Data
- Statistics
- OpenAPI
- Free
---
