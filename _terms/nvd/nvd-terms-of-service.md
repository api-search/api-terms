---
api_specs:
- filename: nvd-cpe-api-openapi.yml
  format: yaml
  label: NVD CPE API
  slug: nvd-cpe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvd/openapi/nvd-cpe-api-openapi.yml
- filename: nvd-cpe-match-api-openapi.yml
  format: yaml
  label: NVD CPE Match API
  slug: nvd-cpe-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvd/openapi/nvd-cpe-match-api-openapi.yml
- filename: nvd-cve-api-openapi.yml
  format: yaml
  label: NVD CVE API
  slug: nvd-cve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvd/openapi/nvd-cve-api-openapi.yml
- filename: nvd-cve-change-history-api-openapi.yml
  format: yaml
  label: NVD CVE Change History API
  slug: nvd-cve-change-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvd/openapi/nvd-cve-change-history-api-openapi.yml
- filename: nvd-sources-api-openapi.yml
  format: yaml
  label: NVD Sources API
  slug: nvd-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvd/openapi/nvd-sources-api-openapi.yml
claim_count: 7
description: ''
doc:
  attribution:
    required: true
    text: 'Services which utilize or access the NVD API are asked to display the following notice prominently within the application: "This product uses the NVD API but is not endorsed or certified by the NVD."'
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
  - summary: Develop services to search and retrieve NVD data
    text: The NVD API is intended to be used to develop a service or services to search, display, analyze, retrieve, view and otherwise "get" information from NVD data.
  - summary: Use NVD name to identify source
    text: You may use the NVD name in order to identify the source of API content subject to these rules.
  prohibited_use:
  - summary: No implied endorsement using NVD name
    text: You may not use the NVD name, to imply endorsement of any product, service, or entity, not-for-profit, commercial or otherwise.
  - summary: No attributing modified content to NVD
    text: If you modify the content accessed through the API, you may not attribute the source as the NVD.
  - summary: No sharing API keys
    text: Keys should not be used by, or shared with, individuals or organizations other than the original requestor.
  rate_or_usage_limits_referenced:
    text: Without an API key, you may make a number of queries equal to the public rate limits posted at nvd.nist.gov/developers. More than the public rate limit requires that you register for an API key.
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
name: NVD
provenance_date: '2026-11-10'
provider_name: NVD
provider_slug: nvd
slug: nvd-terms-of-service
source_date: '2026-11-10'
source_filename: nvd-terms-of-service.yml
source_heading: Terms of Service
source_page: https://nvd.nist.gov/developers/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: NVD\naid: nvd\nurl: https://nvd.nist.gov/developers/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Develop services to search and retrieve NVD data\n  text: The NVD API is intended to be used to develop a service or services to search, display, analyze, retrieve,\n    view and otherwise \"get\" information from NVD data.\n- summary: Use NVD name to identify source\n  text: You may use the NVD name in order to identify the source of API content subject to these rules.\nprohibited_use:\n- summary: No implied endorsement using NVD name\n  text: You may not use the\
  \ NVD name, to imply endorsement of any product, service, or entity, not-for-profit, commercial\n    or otherwise.\n- summary: No attributing modified content to NVD\n  text: If you modify the content accessed through the API, you may not attribute the source as the NVD.\n- summary: No sharing API keys\n  text: Keys should not be used by, or shared with, individuals or organizations other than the original requestor.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: true\n  text: 'Services which utilize or access the NVD API are asked to display the following notice prominently within\n    the application: \"This product uses the NVD API but is not endorsed or certified by the NVD.\"'\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n\
  \  text: Without an API key, you may make a number of queries equal to the public rate limits posted at nvd.nist.gov/developers.\n    More than the public rate limit requires that you register for an API key.\n"
source_yaml_url: https://artifacts.apis.io/nvd/terms/nvd-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- attribution
- rate_or_usage_limits_referenced
summary_line: 7 quoted statements, read from NVD's own page on 2026-11-10.
synthetic: false
tags:
- Security
- CVE
- CPE
- Vulnerabilities
- CVSS
- Vulnerability Management
---
