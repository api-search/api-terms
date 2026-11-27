---
api_specs:
- filename: postalcodes-info-downloads-api-openapi.yml
  format: yaml
  label: PostalCodes.info Downloads API
  slug: postalcodes-info-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalcodes-info/openapi/postalcodes-info-downloads-api-openapi.yml
- filename: postalcodes-info-lookup-pages-api-openapi.yml
  format: yaml
  label: PostalCodes.info Lookup Pages API
  slug: postalcodes-info-lookup-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalcodes-info/openapi/postalcodes-info-lookup-pages-api-openapi.yml
- filename: postalcodes-info-search-api-openapi.yml
  format: yaml
  label: PostalCodes.info Search API
  slug: postalcodes-info-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalcodes-info/openapi/postalcodes-info-search-api-openapi.yml
claim_count: 8
description: ''
doc:
  attribution:
    required: true
    text: '"Contains information from the Global Postal Code Repository (postalcodes.info), which is made available here under the Open Database License (ODbL)."'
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
  - summary: ODbL copy, distribute and adapt
    text: This allows users to freely copy, distribute, and adapt the database, provided that the source is appropriately attributed and any resulting derivatives are shared under the same license.
  - summary: Integration into systems
    text: Users are encouraged to integrate our data into logistics, research, and validation systems.
  - source: https://postalcodes.info/licensing
    summary: Commercial reuse of datasets
    text: You are explicitly permitted to use these datasets in commercial software, e-commerce platforms, and logistics routing engines.
  prohibited_use:
  - summary: No reselling raw datasets
    text: You may not sell the raw datasets as a standalone product.
  - summary: No scraper abuse
    text: Automated retrieval must respect robots.txt and institutional headers.
  - summary: No misrepresenting centroids
    text: You may not claim our geocoding centroids as official government-certified property boundaries (they are statistical centroids).
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: conditional
    text: This allows users to freely copy, distribute, and adapt the database, provided that the source is appropriately attributed and any resulting derivatives are shared under the same license.
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: PostalCodes.info
provenance_date: '2026-11-10'
provider_name: PostalCodes.info
provider_slug: postalcodes-info
slug: postalcodes-info-terms-of-service
source_date: '2026-11-10'
source_filename: postalcodes-info-terms-of-service.yml
source_heading: Terms of Service
source_page: https://postalcodes.info/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: PostalCodes.info\naid: postalcodes-info\nurl: https://postalcodes.info/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://postalcodes.info/licensing\n  - https://postalcodes.info/terms\neffective_date: null\npermitted_use:\n- summary: ODbL copy, distribute and adapt\n  text: This allows users to freely copy, distribute, and adapt the database, provided that the source is appropriately\n    attributed and any resulting derivatives are shared under the same license.\n- summary: Integration into systems\n  text: Users are encouraged to integrate our data into logistics, research, and validation systems.\n\
  - summary: Commercial reuse of datasets\n  text: You are explicitly permitted to use these datasets in commercial software, e-commerce platforms, and logistics\n    routing engines.\n  source: https://postalcodes.info/licensing\nprohibited_use:\n- summary: No reselling raw datasets\n  text: You may not sell the raw datasets as a standalone product.\n- summary: No scraper abuse\n  text: Automated retrieval must respect robots.txt and institutional headers.\n- summary: No misrepresenting centroids\n  text: You may not claim our geocoding centroids as official government-certified property boundaries (they are\n    statistical centroids).\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: This allows users to freely copy, distribute, and adapt the database, provided that the source is appropriately\n    attributed and any resulting derivatives are shared under the same license.\nattribution:\n  required: true\n  text: '\"Contains\
  \ information from the Global Postal Code Repository (postalcodes.info), which is made available\n    here under the Open Database License (ODbL).\"'\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/postalcodes-info/terms/postalcodes-info-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
summary_line: 8 quoted statements, read from PostalCodes.info's own page on 2026-11-10.
synthetic: false
tags:
- Postal Codes
- Geocoding
- Open Data
- Address Validation
- Logistics
---
