---
api_specs:
- filename: nominatim-deletable-api-openapi.yml
  format: yaml
  label: Nominatim Deletable API
  slug: nominatim-deletable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-deletable-api-openapi.yml
- filename: nominatim-details-api-openapi.yml
  format: yaml
  label: Nominatim Details API
  slug: nominatim-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-details-api-openapi.yml
- filename: nominatim-lookup-api-openapi.yml
  format: yaml
  label: Nominatim Lookup API
  slug: nominatim-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-lookup-api-openapi.yml
- filename: nominatim-polygons-api-openapi.yml
  format: yaml
  label: Nominatim Polygons API
  slug: nominatim-polygons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-polygons-api-openapi.yml
- filename: nominatim-reverse-api-openapi.yml
  format: yaml
  label: Nominatim Reverse API
  slug: nominatim-reverse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-reverse-api-openapi.yml
- filename: nominatim-search-api-openapi.yml
  format: yaml
  label: Nominatim Search API
  slug: nominatim-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-search-api-openapi.yml
- filename: nominatim-status-api-openapi.yml
  format: yaml
  label: Nominatim Status API
  slug: nominatim-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-status-api-openapi.yml
claim_count: 11
description: ''
doc:
  attribution:
    required: true
    text: Clearly display attribution as suitable for your medium.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: without notice
    text: this usage policy may change without notice.
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: End-user triggered use
    text: Use that is directly triggered by the end-user (for example, user searches for something) is ok, provided that your number of users is moderate.
  - summary: Small one-time bulk tasks
    text: Smaller one-time bulk tasks may be permissible, if these additional rules are followed
  prohibited_use:
  - summary: Heavy use
    text: No heavy uses (an absolute maximum of 1 request per second ).
  - summary: Auto-complete search
    text: you must not implement such a service on the client side using the API.
  - summary: Systematic queries
    text: This includes reverse queries in a grid, searching for complete lists of postcodes, towns etc. and downloading all POIs in an area.
  - summary: Scraping of details pages
    text: The details page is there for debugging only and may not be downloaded automatically.
  - summary: Reselling geocoding results
    text: Applications and services whose primary function is related to geocoding must run their own service.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: Applications and services whose primary function is related to geocoding must run their own service. This includes but is not limited to package/vehicle tracking applications and API resellers like Postman or Apify.
  termination_notice:
    period: null
    text: you might have your access withdrawn
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Nominatim
provenance_date: '2026-11-10'
provider_name: Nominatim
provider_slug: nominatim
slug: nominatim-terms-of-service
source_date: '2026-11-10'
source_filename: nominatim-terms-of-service.yml
source_heading: Terms of Service
source_page: https://operations.osmfoundation.org/policies/nominatim/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Nominatim\naid: nominatim\nurl: https://operations.osmfoundation.org/policies/nominatim/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: End-user triggered use\n  text: Use that is directly triggered by the end-user (for example, user searches for something) is ok, provided\n    that your number of users is moderate.\n- summary: Small one-time bulk tasks\n  text: Smaller one-time bulk tasks may be permissible, if these additional rules are followed\nprohibited_use:\n- summary: Heavy use\n  text: No heavy uses (an absolute maximum of 1 request per second ).\n- summary: Auto-complete\
  \ search\n  text: you must not implement such a service on the client side using the API.\n- summary: Systematic queries\n  text: This includes reverse queries in a grid, searching for complete lists of postcodes, towns etc. and downloading\n    all POIs in an area.\n- summary: Scraping of details pages\n  text: The details page is there for debugging only and may not be downloaded automatically.\n- summary: Reselling geocoding results\n  text: Applications and services whose primary function is related to geocoding must run their own service.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: Applications and services whose primary function is related to geocoding must run their own service. This\n    includes but is not limited to package/vehicle tracking applications and API resellers like Postman or Apify.\nattribution:\n  required: true\n  text: Clearly display attribution as suitable for your medium.\ngoverning_law:\n\
  \  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: you might have your access withdrawn\nchange_notice:\n  period: without notice\n  text: this usage policy may change without notice.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/nominatim/terms/nominatim-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- termination_notice
- change_notice
summary_line: 11 quoted statements, read from Nominatim's own page on 2026-11-10.
synthetic: false
tags:
- Geocoding
- OpenStreetMap
- Maps
- Location Services
- Open Source
- Public APIs
---
