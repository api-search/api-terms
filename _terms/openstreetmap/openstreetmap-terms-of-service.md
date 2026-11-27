---
api_specs:
- filename: openstreetmap-capabilities-api-openapi.yml
  format: yaml
  label: OpenStreetMap Capabilities API
  slug: openstreetmap-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstreetmap/openapi/openstreetmap-capabilities-api-openapi.yml
- filename: openstreetmap-changesets-api-openapi.yml
  format: yaml
  label: OpenStreetMap Changesets API
  slug: openstreetmap-changesets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstreetmap/openapi/openstreetmap-changesets-api-openapi.yml
- filename: openstreetmap-map-data-api-openapi.yml
  format: yaml
  label: OpenStreetMap Map Data API
  slug: openstreetmap-map-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstreetmap/openapi/openstreetmap-map-data-api-openapi.yml
- filename: openstreetmap-nodes-api-openapi.yml
  format: yaml
  label: OpenStreetMap Nodes API
  slug: openstreetmap-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstreetmap/openapi/openstreetmap-nodes-api-openapi.yml
- filename: openstreetmap-notes-api-openapi.yml
  format: yaml
  label: OpenStreetMap Notes API
  slug: openstreetmap-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstreetmap/openapi/openstreetmap-notes-api-openapi.yml
- filename: openstreetmap-relations-api-openapi.yml
  format: yaml
  label: OpenStreetMap Relations API
  slug: openstreetmap-relations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstreetmap/openapi/openstreetmap-relations-api-openapi.yml
- filename: openstreetmap-users-api-openapi.yml
  format: yaml
  label: OpenStreetMap Users API
  slug: openstreetmap-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstreetmap/openapi/openstreetmap-users-api-openapi.yml
- filename: openstreetmap-ways-api-openapi.yml
  format: yaml
  label: OpenStreetMap Ways API
  slug: openstreetmap-ways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstreetmap/openapi/openstreetmap-ways-api-openapi.yml
- filename: openstreetmap-geocoding-api-openapi.yml
  format: yaml
  label: OpenStreetMap Geocoding API
  slug: openstreetmap-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstreetmap/openapi/openstreetmap-geocoding-api-openapi.yml
- filename: openstreetmap-status-api-openapi.yml
  format: yaml
  label: OpenStreetMap Status API
  slug: openstreetmap-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstreetmap/openapi/openstreetmap-status-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: true
    source: https://www.openstreetmap.org/copyright
    text: Provide credit to OpenStreetMap by displaying our attribution notice.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: immediately
    text: All changes will be effective immediately upon posting to the OSMF website unless they specify a later date.
  effective_date: Adopted by the OSMF board on September the 20th 2018.
  governing_law:
    jurisdiction: English law
    text: You also agree that English law will govern these Terms, as well as any legal claim that might arise between you and us (without reference to conflict of laws principles).
  liability_cap:
    text: In no event shall our liability exceed one thousand British pounds (GBP 1000.00) in aggregate.
  permitted_use:
  - summary: Contribute map edits
    text: You may contribute edits to the map.
  - source: https://www.openstreetmap.org/copyright
    summary: copy, distribute, adapt data
    text: You are free to copy, distribute, transmit and adapt our data, as long as you credit OpenStreetMap and its contributors.
  prohibited_use:
  - summary: Damage or overburden Services
    text: You may not use the Services in any manner that could damage or overburden the Services or interfere with any other party's use of the Services.
  - summary: Impersonation or fraud
    text: Impersonate any person, create a false identity (a pseudonym does not count as a false identity) or otherwise attempt to mislead others as to the identity or origin of any communication, or engage in fraud;
  - summary: Store data to evade Terms
    text: Store data available through the Services in order to evade these Terms (including aiding anyone else in doing so);
  rate_or_usage_limits_referenced:
    text: We retain the right to create limits on use and storage at our sole discretion at any time with or without notice.
  redistribution:
    source: https://www.openstreetmap.org/copyright
    stance: conditional
    text: If you alter or build upon our data, you may distribute the result only under the same license.
  termination_notice:
    period: null
    text: we reserve the right to suspend or end the Services at any time, with or without cause, and with or without notice.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: OpenStreetMap
provenance_date: '2026-11-10'
provider_name: OpenStreetMap
provider_slug: openstreetmap
slug: openstreetmap-terms-of-service
source_date: '2026-11-10'
source_filename: openstreetmap-terms-of-service.yml
source_heading: Terms of Service
source_page: https://osmfoundation.org/wiki/Terms_of_Use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: OpenStreetMap\naid: openstreetmap\nurl: https://osmfoundation.org/wiki/Terms_of_Use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://osmfoundation.org/wiki/Terms_of_Use\n  - https://www.openstreetmap.org/copyright\neffective_date: Adopted by the OSMF board on September the 20th 2018.\npermitted_use:\n- summary: Contribute map edits\n  text: You may contribute edits to the map.\n- summary: copy, distribute, adapt data\n  text: You are free to copy, distribute, transmit and adapt our data, as long as you credit OpenStreetMap and its\n    contributors.\n  source: https://www.openstreetmap.org/copyright\n\
  prohibited_use:\n- summary: Damage or overburden Services\n  text: You may not use the Services in any manner that could damage or overburden the Services or interfere with\n    any other party's use of the Services.\n- summary: Impersonation or fraud\n  text: Impersonate any person, create a false identity (a pseudonym does not count as a false identity) or otherwise\n    attempt to mislead others as to the identity or origin of any communication, or engage in fraud;\n- summary: Store data to evade Terms\n  text: Store data available through the Services in order to evade these Terms (including aiding anyone else in\n    doing so);\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: If you alter or build upon our data, you may distribute the result only under the same license.\n  source: https://www.openstreetmap.org/copyright\nattribution:\n  required: true\n  text: Provide credit to OpenStreetMap by displaying our attribution\
  \ notice.\n  source: https://www.openstreetmap.org/copyright\ngoverning_law:\n  jurisdiction: English law\n  text: You also agree that English law will govern these Terms, as well as any legal claim that might arise between\n    you and us (without reference to conflict of laws principles).\nliability_cap:\n  text: In no event shall our liability exceed one thousand British pounds (GBP 1000.00) in aggregate.\ntermination_notice:\n  period: null\n  text: we reserve the right to suspend or end the Services at any time, with or without cause, and with or without\n    notice.\nchange_notice:\n  period: immediately\n  text: All changes will be effective immediately upon posting to the OSMF website unless they specify a later date.\nrate_or_usage_limits_referenced:\n  text: We retain the right to create limits on use and storage at our sole discretion at any time with or without\n    notice.\n"
source_yaml_url: https://artifacts.apis.io/openstreetmap/terms/openstreetmap-terms-of-service.yml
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
summary_line: 12 quoted statements, read from OpenStreetMap's own page on 2026-11-10.
synthetic: false
tags:
- Geospatial
- Mapping
- Open Data
- Geocoding
- Editing
- OpenStreetMap
---
