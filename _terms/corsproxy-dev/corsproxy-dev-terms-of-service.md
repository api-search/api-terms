---
api_specs:
- filename: corsproxy-dev-health-api-openapi.yml
  format: yaml
  label: corsproxy-dev Health API
  slug: corsproxy-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corsproxy-dev/openapi/corsproxy-dev-health-api-openapi.yml
- filename: corsproxy-dev-mcp-api-openapi.yml
  format: yaml
  label: corsproxy-dev MCP API
  slug: corsproxy-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corsproxy-dev/openapi/corsproxy-dev-mcp-api-openapi.yml
- filename: corsproxy-dev-proxy-api-openapi.yml
  format: yaml
  label: corsproxy-dev Proxy API
  slug: corsproxy-dev-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corsproxy-dev/openapi/corsproxy-dev-proxy-api-openapi.yml
claim_count: 10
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
    text: We may modify these Terms at any time. Changes are effective immediately upon posting.
  effective_date: May 18, 2026
  governing_law:
    jurisdiction: null
    text: These Terms are governed by the laws of the jurisdiction in which corsproxy.dev operates, without regard to its conflict of law principles.
  liability_cap:
    text: OUR TOTAL LIABILITY SHALL NOT EXCEED THE AMOUNT YOU PAID FOR THE SERVICE IN THE PAST 12 MONTHS
  permitted_use:
  - summary: Use the proxy to make HTTP requests to external URLs with CORS headers
    text: corsproxy.dev provides a CORS (Cross-Origin Resource Sharing) proxy service that allows users to make HTTP requests to external URLs while adding proper CORS headers to responses.
  prohibited_use:
  - summary: Proxying to internal/private addresses
    text: Proxy requests to internal, private, or restricted IP addresses
  - summary: SSRF attacks
    text: Perform server-side request forgery (SSRF) attacks
  - summary: DoS or spam
    text: Perform denial-of-service attacks or spam
  - summary: Unconsented personal data
    text: Access, collect, or store personal data without consent
  rate_or_usage_limits_referenced:
    text: Free tier accounts are limited to 500 requests per day
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: We may terminate or suspend your account immediately if you violate these Terms
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: corsproxy-dev
provenance_date: '2026-11-09'
provider_name: corsproxy-dev
provider_slug: corsproxy-dev
slug: corsproxy-dev-terms-of-service
source_date: '2026-11-09'
source_filename: corsproxy-dev-terms-of-service.yml
source_heading: Terms of Service
source_page: https://corsproxy.dev/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: corsproxy-dev\naid: corsproxy-dev\nurl: https://corsproxy.dev/legal/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: May 18, 2026\npermitted_use:\n- summary: Use the proxy to make HTTP requests to external URLs with CORS headers\n  text: corsproxy.dev provides a CORS (Cross-Origin Resource Sharing) proxy service that allows users to make HTTP\n    requests to external URLs while adding proper CORS headers to responses.\nprohibited_use:\n- summary: Proxying to internal/private addresses\n  text: Proxy requests to internal, private, or restricted IP addresses\n- summary: SSRF attacks\n  text: Perform server-side\
  \ request forgery (SSRF) attacks\n- summary: DoS or spam\n  text: Perform denial-of-service attacks or spam\n- summary: Unconsented personal data\n  text: Access, collect, or store personal data without consent\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: These Terms are governed by the laws of the jurisdiction in which corsproxy.dev operates, without regard\n    to its conflict of law principles.\nliability_cap:\n  text: OUR TOTAL LIABILITY SHALL NOT EXCEED THE AMOUNT YOU PAID FOR THE SERVICE IN THE PAST 12 MONTHS\ntermination_notice:\n  period: null\n  text: We may terminate or suspend your account immediately if you violate these Terms\nchange_notice:\n  period: null\n  text: We may modify these Terms at any time. Changes are effective immediately upon posting.\nrate_or_usage_limits_referenced:\n  text: Free tier accounts\
  \ are limited to 500 requests per day\n"
source_yaml_url: https://artifacts.apis.io/corsproxy-dev/terms/corsproxy-dev-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 10 quoted statements, read from corsproxy-dev's own page on 2026-11-09.
synthetic: false
tags:
- Company
- CORS
- Proxy
- Developer Tools
- Open Source
---
