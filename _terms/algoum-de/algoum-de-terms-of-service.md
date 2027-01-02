---
api_specs:
- filename: algoum-de-common-api-openapi.yml
  format: yaml
  label: Algoum Common API
  slug: algoum-de-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algoum-de/openapi/algoum-de-common-api-openapi.yml
- filename: algoum-de-events-api-openapi.yml
  format: yaml
  label: Algoum Events API
  slug: algoum-de-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algoum-de/openapi/algoum-de-events-api-openapi.yml
- filename: algoum-de-insider-api-openapi.yml
  format: yaml
  label: Algoum Insider API
  slug: algoum-de-insider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algoum-de/openapi/algoum-de-insider-api-openapi.yml
- filename: algoum-de-institutional-api-openapi.yml
  format: yaml
  label: Algoum Institutional API
  slug: algoum-de-institutional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algoum-de/openapi/algoum-de-institutional-api-openapi.yml
- filename: algoum-de-ownership-api-openapi.yml
  format: yaml
  label: Algoum Ownership API
  slug: algoum-de-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algoum-de/openapi/algoum-de-ownership-api-openapi.yml
claim_count: 13
description: ''
doc:
  attribution:
    required: true
    text: Upon publication, redistribution, or public display of evaluations, analyses, or applications based on data provided via the service, stating the source is mandatory.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: The service may be suspended, modified, or restricted, in whole or in part, at any time and without prior notice.
  governing_law:
    jurisdiction: Germany
    text: The laws of the Federal Republic of Germany shall apply.
  liability_cap:
    text: As long as the service is provided free of charge, the Provider shall be liable for damages resulting from the use of the service exclusively in cases of intentional or grossly negligent breach of duty.
  permitted_use:
  - summary: Use content for own purposes
    text: to use the content provided within the scope of the service for their own purposes, including storage, evaluation, further processing, and display within their own applications.
  - summary: Commercial use in own products
    text: Commercial use of the content provided via the interface and web portal within the user's own products and services is permitted.
  prohibited_use:
  - summary: Standalone data service or feed
    text: The redistribution or sale of the content as a separate data service or data feed
  - summary: Systematic retrieval to replicate dataset
    text: Systematic or extensive retrieval aimed at replicating the dataset in whole or in substantial part
  - summary: API key transfer
    text: The transfer of the API key or its use by third parties
  - summary: Circumventing usage limits
    text: The circumvention of technical usage limits.
  rate_or_usage_limits_referenced:
    text: The circumvention of technical usage limits.
  redistribution:
    stance: prohibited
    text: Redistribution, dissemination, publication, or provision of the content as an independent data service, data feed, API, download portal, or in any other format aimed at granting third parties direct access to the data as a standalone service
  termination_notice:
    period: null
    text: The use of the service may be terminated by either party at any time.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: algoum-de
provenance_date: '2026-11-09'
provider_name: Algoum
provider_slug: algoum-de
slug: algoum-de-terms-of-service
source_date: '2026-11-09'
source_filename: algoum-de-terms-of-service.yml
source_heading: Terms of Service
source_page: https://algoum.de/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: algoum-de\naid: algoum-de\nurl: https://algoum.de/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Use content for own purposes\n  text: to use the content provided within the scope of the service for their own purposes, including storage, evaluation,\n    further processing, and display within their own applications.\n- summary: Commercial use in own products\n  text: Commercial use of the content provided via the interface and web portal within the user's own products and\n    services is permitted.\nprohibited_use:\n- summary: Standalone data service or feed\n \
  \ text: The redistribution or sale of the content as a separate data service or data feed\n- summary: Systematic retrieval to replicate dataset\n  text: Systematic or extensive retrieval aimed at replicating the dataset in whole or in substantial part\n- summary: API key transfer\n  text: The transfer of the API key or its use by third parties\n- summary: Circumventing usage limits\n  text: The circumvention of technical usage limits.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: Redistribution, dissemination, publication, or provision of the content as an independent data service,\n    data feed, API, download portal, or in any other format aimed at granting third parties direct access to the\n    data as a standalone service\nattribution:\n  required: true\n  text: Upon publication, redistribution, or public display of evaluations, analyses, or applications based on data\n    provided via the service, stating the source\
  \ is mandatory.\ngoverning_law:\n  jurisdiction: Germany\n  text: The laws of the Federal Republic of Germany shall apply.\nliability_cap:\n  text: As long as the service is provided free of charge, the Provider shall be liable for damages resulting from\n    the use of the service exclusively in cases of intentional or grossly negligent breach of duty.\ntermination_notice:\n  period: null\n  text: The use of the service may be terminated by either party at any time.\nchange_notice:\n  period: null\n  text: The service may be suspended, modified, or restricted, in whole or in part, at any time and without prior\n    notice.\nrate_or_usage_limits_referenced:\n  text: The circumvention of technical usage limits.\n"
source_yaml_url: https://artifacts.apis.io/algoum-de/terms/algoum-de-terms-of-service.yml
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
summary_line: 13 quoted statements, read from algoum-de's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- SEC
- Insider Trading
- Institutional Holdings
- Material Events
- Beneficial Ownership
---
