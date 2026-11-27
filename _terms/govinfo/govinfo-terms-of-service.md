---
api_specs:
- filename: govinfo-collections-api-openapi.yml
  format: yaml
  label: GovInfo Collections API
  slug: govinfo-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govinfo/openapi/govinfo-collections-api-openapi.yml
- filename: govinfo-packages-api-openapi.yml
  format: yaml
  label: GovInfo Packages API
  slug: govinfo-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govinfo/openapi/govinfo-packages-api-openapi.yml
- filename: govinfo-published-api-openapi.yml
  format: yaml
  label: GovInfo Published API
  slug: govinfo-published-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govinfo/openapi/govinfo-published-api-openapi.yml
- filename: govinfo-related-api-openapi.yml
  format: yaml
  label: GovInfo Related API
  slug: govinfo-related-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govinfo/openapi/govinfo-related-api-openapi.yml
- filename: govinfo-search-api-openapi.yml
  format: yaml
  label: GovInfo Search API
  slug: govinfo-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govinfo/openapi/govinfo-search-api-openapi.yml
claim_count: 6
description: ''
doc:
  attribution:
    required: true
    text: customary credit should be given to the Government department or agency which prepared the material.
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
  - summary: Reprint of U.S. Government works
    text: public documents can generally be reprinted without legal restriction.
  - summary: Download Access Content Packages
    text: GPO will make available Access Content Packages (ACP’s) to download and store on local systems.
  prohibited_use:
  - summary: Use of copyrighted material within government publications
    text: Publication in a Government document does not authorize any use or appropriation of such copyright material without consent of the owner.
  - summary: Photo images not in public domain
    text: These images are not in the public domain.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: allowed
    text: GPO will make available Access Content Packages (ACP’s) to download and store on local systems.
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: GovInfo
provenance_date: '2026-11-09'
provider_name: GovInfo
provider_slug: govinfo
slug: govinfo-terms-of-service
source_date: '2026-11-09'
source_filename: govinfo-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.govinfo.gov/about/policies
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: GovInfo\naid: govinfo\nurl: https://www.govinfo.gov/about/policies\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Reprint of U.S. Government works\n  text: public documents can generally be reprinted without legal restriction.\n- summary: Download Access Content Packages\n  text: GPO will make available Access Content Packages (ACP’s) to download and store on local systems.\nprohibited_use:\n- summary: Use of copyrighted material within government publications\n  text: Publication in a Government document does not authorize any use or appropriation of such copyright material\n\
  \    without consent of the owner.\n- summary: Photo images not in public domain\n  text: These images are not in the public domain.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: allowed\n  text: GPO will make available Access Content Packages (ACP’s) to download and store on local systems.\nattribution:\n  required: true\n  text: customary credit should be given to the Government department or agency which prepared the material.\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/govinfo/terms/govinfo-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
summary_line: 6 quoted statements, read from GovInfo's own page on 2026-11-09.
synthetic: false
tags:
- Federal Government
- Government Publishing
- Documents
- Open Data
---
