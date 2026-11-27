---
api_specs:
- filename: openaire-broker-api-openapi.yml
  format: yaml
  label: OpenAIRE Broker API
  slug: openaire-broker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaire/openapi/openaire-broker-api-openapi.yml
- filename: openaire-oidc-api-openapi.yml
  format: yaml
  label: OpenAIRE Oidc API
  slug: openaire-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaire/openapi/openaire-oidc-api-openapi.yml
- filename: openaire-openaire-api-api-openapi.yml
  format: yaml
  label: OpenAIRE OpenAIRE API
  slug: openaire-openaire-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaire/openapi/openaire-openaire-api-api-openapi.yml
- filename: openaire-skg-if-api-openapi.yml
  format: yaml
  label: OpenAIRE Skg If API
  slug: openaire-skg-if-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaire/openapi/openaire-skg-if-api-openapi.yml
claim_count: 9
description: ''
doc:
  attribution:
    required: true
    text: as long as OpenAIRE is acknowledged as content provider.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: Rate limits might be changed by the OpenAIRE IPB at any time. Changes will be published in the documentation page of the relative services.
  effective_date: 'Last Update: v1.1 effective May 12, 2022'
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Reuse of content and derivatives
    text: Any authorized User can use content in any circumstance and for all usage, reproduce the data, modify the data, and make derivative data based upon the original data
  - summary: Metadata reuse under CC-BY
    text: the metadata records returned by the services can be freely re-used by commercial and non-commercial partners under CC-BY license, hence as long as OpenAIRE is acknowledged as content provider.
  prohibited_use:
  - summary: Redistribution of data
    text: Any authorized User cannot in any circumstance and for any usage redistribute the data or copies thereof, lend and rent the data or copies thereof, sub-license rights in the data or copies thereof, unless otherwise authorized by the OpenAIRE infrastructure.
  - summary: Unlawful use or circumventing controls
    text: You shall only use the Services for lawful purposes and not breach, attempt to breach, nor circumvent administrative or security controls.
  rate_or_usage_limits_referenced:
    text: no more than 15 requests/second (in total, not per IP).
  redistribution:
    stance: prohibited
    text: Any authorized User cannot in any circumstance and for any usage redistribute the data or copies thereof, lend and rent the data or copies thereof, sub-license rights in the data or copies thereof, unless otherwise authorized by the OpenAIRE infrastructure.
  termination_notice:
    period: null
    text: Your use of the Services may be restricted or suspended, for administrative, operational, or security reasons, without prior notice and without compensation.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: OpenAIRE
provenance_date: '2026-11-10'
provider_name: OpenAIRE
provider_slug: openaire
slug: openaire-terms-of-service
source_date: '2026-11-10'
source_filename: openaire-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.openaire.eu/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: OpenAIRE\naid: openaire\nurl: https://www.openaire.eu/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last Update: v1.1 effective May 12, 2022'\npermitted_use:\n- summary: Reuse of content and derivatives\n  text: Any authorized User can use content in any circumstance and for all usage, reproduce the data, modify the\n    data, and make derivative data based upon the original data\n- summary: Metadata reuse under CC-BY\n  text: the metadata records returned by the services can be freely re-used by commercial and non-commercial partners\n    under CC-BY license, hence as long as OpenAIRE is acknowledged\
  \ as content provider.\nprohibited_use:\n- summary: Redistribution of data\n  text: Any authorized User cannot in any circumstance and for any usage redistribute the data or copies thereof,\n    lend and rent the data or copies thereof, sub-license rights in the data or copies thereof, unless otherwise\n    authorized by the OpenAIRE infrastructure.\n- summary: Unlawful use or circumventing controls\n  text: You shall only use the Services for lawful purposes and not breach, attempt to breach, nor circumvent administrative\n    or security controls.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: Any authorized User cannot in any circumstance and for any usage redistribute the data or copies thereof,\n    lend and rent the data or copies thereof, sub-license rights in the data or copies thereof, unless otherwise\n    authorized by the OpenAIRE infrastructure.\nattribution:\n  required: true\n  text: as long as OpenAIRE is\
  \ acknowledged as content provider.\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: Your use of the Services may be restricted or suspended, for administrative, operational, or security reasons,\n    without prior notice and without compensation.\nchange_notice:\n  period: null\n  text: Rate limits might be changed by the OpenAIRE IPB at any time. Changes will be published in the documentation\n    page of the relative services.\nrate_or_usage_limits_referenced:\n  text: no more than 15 requests/second (in total, not per IP).\n"
source_yaml_url: https://artifacts.apis.io/openaire/terms/openaire-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from OpenAIRE's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Open Science
- Research Infrastructure
- Europe
- Services
---
