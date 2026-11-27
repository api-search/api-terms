---
api_specs:
- filename: inferindex-dev-mcp.json
  format: json
  label: InferIndex API
  slug: inferindex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferindex-dev/openapi/inferindex-dev-mcp.json
claim_count: 11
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
    text: We may update these terms; the date at the top shows the latest version. Continued use after an update means you accept the new terms.
  effective_date: '2026-10-11'
  governing_law:
    jurisdiction: Federative Republic of Brazil
    text: These terms are governed by the laws of the Federative Republic of Brazil.
  liability_cap:
    text: To the extent permitted by law, InferIndex is not liable for any indirect or consequential loss, or for any loss arising from the use of, or inability to use, the service or its data.
  permitted_use:
  - summary: Free read-only use of API and MCP
    text: The API and the MCP server are free to use and read-only; the public pages of the website need no sign-in either.
  - summary: Use responses in own tools and analyses
    text: You may use the responses in your own tools, products and analyses.
  prohibited_use:
  - summary: Circumventing rate limits
    text: Don't try to get around them (for example by rotating IP addresses or keys, or by creating several accounts or keys)
  - summary: Presenting data as official provider info
    text: Don't present InferIndex data as official information from a provider
  - summary: Reselling raw API access
    text: don't resell raw access to the API as your own service.
  - summary: Overloading or attacking the service
    text: don't overload or disrupt the service, and don't probe or attack it.
  rate_or_usage_limits_referenced:
    text: Requests are rate-limited, per IP address or per API key; over the limit, you'll get HTTP 429 . Current limits are listed in the API documentation .
  redistribution:
    stance: conditional
    text: Don't present InferIndex data as official information from a provider, and don't resell raw access to the API as your own service.
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: inferindex-dev
provenance_date: '2026-11-09'
provider_name: inferindex-dev
provider_slug: inferindex-dev
slug: inferindex-dev-terms-of-service
source_date: '2026-11-09'
source_filename: inferindex-dev-terms-of-service.yml
source_heading: Terms of Service
source_page: https://inferindex.dev/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: inferindex-dev\naid: inferindex-dev\nurl: https://inferindex.dev/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: '2026-10-11'\npermitted_use:\n- summary: Free read-only use of API and MCP\n  text: The API and the MCP server are free to use and read-only; the public pages of the website need no sign-in\n    either.\n- summary: Use responses in own tools and analyses\n  text: You may use the responses in your own tools, products and analyses.\nprohibited_use:\n- summary: Circumventing rate limits\n  text: Don't try to get around them (for example by rotating IP addresses or keys, or by creating several\
  \ accounts\n    or keys)\n- summary: Presenting data as official provider info\n  text: Don't present InferIndex data as official information from a provider\n- summary: Reselling raw API access\n  text: don't resell raw access to the API as your own service.\n- summary: Overloading or attacking the service\n  text: don't overload or disrupt the service, and don't probe or attack it.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: Don't present InferIndex data as official information from a provider, and don't resell raw access to the\n    API as your own service.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Federative Republic of Brazil\n  text: These terms are governed by the laws of the Federative Republic of Brazil.\nliability_cap:\n  text: To the extent permitted by law, InferIndex is not liable for any indirect or consequential loss, or for\n    any loss arising from the use of, or\
  \ inability to use, the service or its data.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: We may update these terms; the date at the top shows the latest version. Continued use after an update means\n    you accept the new terms.\nrate_or_usage_limits_referenced:\n  text: Requests are rate-limited, per IP address or per API key; over the limit, you'll get HTTP 429 . Current\n    limits are listed in the API documentation .\n"
source_yaml_url: https://artifacts.apis.io/inferindex-dev/terms/inferindex-dev-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from inferindex-dev's own page on 2026-11-09.
synthetic: false
tags:
- LLM
- Pricing
- Index
- Data
---
