---
api_specs:
- filename: hasmcp-providers-api-openapi.yml
  format: yaml
  label: HasMCP Providers API
  slug: hasmcp-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasmcp/openapi/hasmcp-providers-api-openapi.yml
- filename: hasmcp-servers-api-openapi.yml
  format: yaml
  label: HasMCP Servers API
  slug: hasmcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasmcp/openapi/hasmcp-servers-api-openapi.yml
- filename: hasmcp-variables-api-openapi.yml
  format: yaml
  label: HasMCP Variables API
  slug: hasmcp-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasmcp/openapi/hasmcp-variables-api-openapi.yml
claim_count: 6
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
    text: null
  effective_date: December 2025 (Version 1.0.0)
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: IN NO EVENT SHALL HASMCP BE LIABLE FOR ANY DAMAGES ARISING OUT OF THE USE OR INABILITY TO USE THE SERVICE.
  permitted_use:
  - summary: Use of services under terms
    text: By accessing our services, whether via the Self-hosted or the Cloud Edition, you agree to be bound by these terms.
  prohibited_use:
  - summary: Reverse engineering managed cloud
    text: Reverse engineer the managed Cloud infrastructure.
  - summary: Bypassing limits via multiple accounts
    text: Attempt to bypass tool call limits through automated creation of multiple accounts.
  - summary: Facilitating unlawful endpoint access
    text: Facilitate access to endpoints that violate local or international laws.
  - summary: Malicious script injection
    text: Inject malicious scripts via Goja Interceptors or JMESPath expressions.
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
name: HasMCP
provenance_date: '2026-11-09'
provider_name: HasMCP
provider_slug: hasmcp
slug: hasmcp-terms-of-service
source_date: '2026-11-09'
source_filename: hasmcp-terms-of-service.yml
source_heading: Terms of Service
source_page: https://hasmcp.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: HasMCP\naid: hasmcp\nurl: https://hasmcp.com/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: December 2025 (Version 1.0.0)\npermitted_use:\n- summary: Use of services under terms\n  text: By accessing our services, whether via the Self-hosted or the Cloud Edition, you agree to be bound by these\n    terms.\nprohibited_use:\n- summary: Reverse engineering managed cloud\n  text: Reverse engineer the managed Cloud infrastructure.\n- summary: Bypassing limits via multiple accounts\n  text: Attempt to bypass tool call limits through automated creation of multiple accounts.\n- summary: Facilitating unlawful endpoint\
  \ access\n  text: Facilitate access to endpoints that violate local or international laws.\n- summary: Malicious script injection\n  text: Inject malicious scripts via Goja Interceptors or JMESPath expressions.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: IN NO EVENT SHALL HASMCP BE LIABLE FOR ANY DAMAGES ARISING OUT OF THE USE OR INABILITY TO USE THE SERVICE.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/hasmcp/terms/hasmcp-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- liability_cap
summary_line: 6 quoted statements, read from HasMCP's own page on 2026-11-09.
synthetic: false
tags:
- Company
- No-Code
- Low-Code
- MCP
- API Gateway
---
