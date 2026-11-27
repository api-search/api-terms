---
api_specs:
- filename: apizone-io-status-api-openapi.yml
  format: yaml
  label: apizone-io Status API
  slug: apizone-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apizone-io/openapi/apizone-io-status-api-openapi.yml
- filename: apizone-io-uptime-api-openapi.yml
  format: yaml
  label: apizone-io Uptime API
  slug: apizone-io-uptime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apizone-io/openapi/apizone-io-uptime-api-openapi.yml
claim_count: 8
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
    text: We may change prices for future billing periods with notice by email.
  effective_date: September 18, 2026
  governing_law:
    jurisdiction: State of Michigan, USA
    text: These terms are governed by the laws of the State of Michigan, USA, without regard to conflict-of-law rules.
  liability_cap:
    text: our total liability for any claim is limited to the amount you paid us in the three months before the claim arose (or $10 if you haven’t paid anything).
  permitted_use:
  - summary: Free use of site, API, MCP, badges
    text: The status site, JSON API, MCP server, and embeddable badges are free to use.
  prohibited_use:
  - summary: Bypass limits, overload, misuse webhooks
    text: Don’t attempt to bypass rate limits, disrupt or overload the service
  - summary: Webhook traffic to uncontrolled systems
    text: or use webhook delivery to send traffic to systems you don’t control.
  rate_or_usage_limits_referenced:
    text: The free JSON API is rate-limited (currently 60 requests per minute per IP).
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: You can cancel at any time from the management link in your Stripe receipt email
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: apizone-io
provenance_date: '2026-11-09'
provider_name: apizone-io
provider_slug: apizone-io
slug: apizone-io-terms-of-service
source_date: '2026-11-09'
source_filename: apizone-io-terms-of-service.yml
source_heading: Terms of Service
source_page: https://apizone.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: apizone-io\naid: apizone-io\nurl: https://apizone.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: September 18, 2026\npermitted_use:\n- summary: Free use of site, API, MCP, badges\n  text: The status site, JSON API, MCP server, and embeddable badges are free to use.\nprohibited_use:\n- summary: Bypass limits, overload, misuse webhooks\n  text: Don’t attempt to bypass rate limits, disrupt or overload the service\n- summary: Webhook traffic to uncontrolled systems\n  text: or use webhook delivery to send traffic to systems you don’t control.\ncaching:\n  stance: unstated\n  max_duration: null\n  text:\
  \ null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: State of Michigan, USA\n  text: These terms are governed by the laws of the State of Michigan, USA, without regard to conflict-of-law rules.\nliability_cap:\n  text: our total liability for any claim is limited to the amount you paid us in the three months before the claim\n    arose (or $10 if you haven’t paid anything).\ntermination_notice:\n  period: null\n  text: You can cancel at any time from the management link in your Stripe receipt email\nchange_notice:\n  period: null\n  text: We may change prices for future billing periods with notice by email.\nrate_or_usage_limits_referenced:\n  text: The free JSON API is rate-limited (currently 60 requests per minute per IP).\n"
source_yaml_url: https://artifacts.apis.io/apizone-io/terms/apizone-io-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 8 quoted statements, read from apizone-io's own page on 2026-11-09.
synthetic: false
tags:
- API Monitoring
- Status
- Uptime
- Developer Tools
- MCP
---
