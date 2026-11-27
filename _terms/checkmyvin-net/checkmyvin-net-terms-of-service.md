---
claim_count: 13
description: ''
doc:
  attribution:
    required: true
    text: the attribution link to https://checkmyvin.net must remain visible outside the iframe
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: 14 days
    text: we will post a notice on the home page at least 14 days before it takes effect
  effective_date: Updated 25 October 2026 · Version 2.5
  governing_law:
    jurisdiction: United States
    text: These terms are governed by the laws of the United States, without regard to conflict-of-law rules.
  liability_cap:
    text: Where liability cannot be excluded, our total liability to you for any claim is limited to the amount you paid us in the 12 months before the claim arose.
  permitted_use:
  - summary: Free individual vehicle checks
    text: CheckMyVIN is free to use without an account for individuals checking vehicles they intend to buy, own, or have an interest in.
  - summary: Free API and MCP server
    text: The API and the MCP server are free and there is no paid tier of either
  - summary: Briefing licence for own use
    text: A briefing is licensed to you for your own use in evaluating, buying, selling, owning or servicing the vehicle it describes
  prohibited_use:
  - summary: No programmatic scraping of pages
    text: Not to scrape the rendered pages programmatically — use the API or MCP server, both of which return clean JSON.
  - summary: No rate-limit circumvention
    text: Not to circumvent the rate limit by rotating IPs, proxies, or VPNs.
  - summary: No reselling briefings
    text: Resell, syndicate, or republish briefings, in whole or in substantial part.
  - summary: No presenting briefing as inspection
    text: present a briefing as a vehicle inspection, a vehicle history report, or the work of a qualified professional
  rate_or_usage_limits_referenced:
    text: The HTTP API ( /api/decode ) is rate-limited to 100 requests per IP per UTC day ; the MCP server ( /api/mcp ) has its own bucket of 500 requests per IP per UTC day .
  redistribution:
    stance: prohibited
    text: The editorial content and paid briefings (section 11) are not licensed for redistribution.
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: CheckMyVIN
provenance_date: '2026-11-09'
provider_name: CheckMyVIN
provider_slug: checkmyvin-net
slug: checkmyvin-net-terms-of-service
source_date: '2026-11-09'
source_filename: checkmyvin-net-terms-of-service.yml
source_heading: Terms of Service
source_page: https://checkmyvin.net/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: CheckMyVIN\naid: checkmyvin-net\nurl: https://checkmyvin.net/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Updated 25 October 2026 · Version 2.5\npermitted_use:\n- summary: Free individual vehicle checks\n  text: CheckMyVIN is free to use without an account for individuals checking vehicles they intend to buy, own,\n    or have an interest in.\n- summary: Free API and MCP server\n  text: The API and the MCP server are free and there is no paid tier of either\n- summary: Briefing licence for own use\n  text: A briefing is licensed to you for your own use in evaluating, buying, selling, owning or\
  \ servicing the vehicle\n    it describes\nprohibited_use:\n- summary: No programmatic scraping of pages\n  text: Not to scrape the rendered pages programmatically — use the API or MCP server, both of which return clean\n    JSON.\n- summary: No rate-limit circumvention\n  text: Not to circumvent the rate limit by rotating IPs, proxies, or VPNs.\n- summary: No reselling briefings\n  text: Resell, syndicate, or republish briefings, in whole or in substantial part.\n- summary: No presenting briefing as inspection\n  text: present a briefing as a vehicle inspection, a vehicle history report, or the work of a qualified professional\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: The editorial content and paid briefings (section 11) are not licensed for redistribution.\nattribution:\n  required: true\n  text: the attribution link to https://checkmyvin.net must remain visible outside the iframe\ngoverning_law:\n  jurisdiction:\
  \ United States\n  text: These terms are governed by the laws of the United States, without regard to conflict-of-law rules.\nliability_cap:\n  text: Where liability cannot be excluded, our total liability to you for any claim is limited to the amount you\n    paid us in the 12 months before the claim arose.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: 14 days\n  text: we will post a notice on the home page at least 14 days before it takes effect\nrate_or_usage_limits_referenced:\n  text: The HTTP API ( /api/decode ) is rate-limited to 100 requests per IP per UTC day ; the MCP server ( /api/mcp\n    ) has its own bucket of 500 requests per IP per UTC day .\n"
source_yaml_url: https://artifacts.apis.io/checkmyvin-net/terms/checkmyvin-net-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- governing_law
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 13 quoted statements, read from CheckMyVIN's own page on 2026-11-09.
synthetic: false
tags:
- Company
- VIN
- Automotive
- NHTSA
- Free
---
