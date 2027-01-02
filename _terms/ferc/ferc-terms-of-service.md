---
api_specs:
- filename: ferc-data-api-openapi.yml
  format: yaml
  label: FERC Data API
  slug: ferc-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ferc/openapi/ferc-data-api-openapi.yml
- filename: ferc-data-assets-api-openapi.yml
  format: yaml
  label: FERC Data Assets API
  slug: ferc-data-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ferc/openapi/ferc-data-assets-api-openapi.yml
- filename: ferc-details-api-openapi.yml
  format: yaml
  label: FERC Details API
  slug: ferc-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ferc/openapi/ferc-details-api-openapi.yml
- filename: ferc-dictionary-api-openapi.yml
  format: yaml
  label: FERC Dictionary API
  slug: ferc-dictionary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ferc/openapi/ferc-dictionary-api-openapi.yml
- filename: ferc-filing-api-openapi.yml
  format: yaml
  label: FERC Filing API
  slug: ferc-filing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ferc/openapi/ferc-filing-api-openapi.yml
- filename: ferc-public-filings-api-openapi.yml
  format: yaml
  label: FERC Public Filings API
  slug: ferc-public-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ferc/openapi/ferc-public-filings-api-openapi.yml
- filename: ferc-reference-api-openapi.yml
  format: yaml
  label: FERC Reference API
  slug: ferc-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ferc/openapi/ferc-reference-api-openapi.yml
- filename: ferc-taxonomy-api-openapi.yml
  format: yaml
  label: FERC Taxonomy API
  slug: ferc-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ferc/openapi/ferc-taxonomy-api-openapi.yml
claim_count: 2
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
    text: This data may be updated by FERC without notification.
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  prohibited_use:
  - summary: No misrepresentation or false endorsement
    text: the User should not misrepresent the data nor imply that changes made were approved or endorsed by FERC.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: FERC
provenance_date: '2026-11-09'
provider_name: FERC
provider_slug: ferc
slug: ferc-terms-of-service
source_date: '2026-11-09'
source_filename: ferc-terms-of-service.yml
source_heading: Terms of Service
source_page: https://data.ferc.gov/disclaimer/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: FERC\naid: ferc\nurl: https://data.ferc.gov/disclaimer/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use: []\nprohibited_use:\n- summary: No misrepresentation or false endorsement\n  text: the User should not misrepresent the data nor imply that changes made were approved or endorsed by FERC.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n\
  \  period: null\n  text: This data may be updated by FERC without notification.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/ferc/terms/ferc-terms-of-service.yml
stated_fields:
- prohibited_use
- change_notice
summary_line: 2 quoted statements, read from FERC's own page on 2026-11-09.
synthetic: false
tags:
- Energy
- United States
- Energy Markets
- Electricity
- Natural Gas
- Grid
- Regulator
- Government
- Open Data
- Wholesale Power Markets
- Hydro Power
- Oil Pipelines
---
