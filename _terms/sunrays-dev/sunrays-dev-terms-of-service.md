---
claim_count: 9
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
    text: Material changes will be reflected in the effective date above.
  effective_date: '2026-05-08'
  governing_law:
    jurisdiction: California
    text: These Terms are governed by the laws of the State of California, without regard to conflict-of-law principles.
  liability_cap:
    text: Sunrays.dev's total liability to you for any claim arising from use of the Service is limited to the amount you paid for the booking giving rise to the claim.
  permitted_use:
  - summary: Agents booking local services via API/MCP
    text: We accept booking requests from AI agents, dispatch local service providers, and process payment via Stripe Connect.
  prohibited_use:
  - summary: Booking services not intended
    text: Use the API to book services you do not intend to receive.
  - summary: Forging spending caps
    text: Tamper with or forge spending_cap_signed assertions.
  - summary: Impersonation
    text: Impersonate another person as caller_id .
  - summary: Illegal purpose
    text: Use the Service for any illegal purpose.
  - summary: Reverse-engineering
    text: Attempt to reverse-engineer pricing or dispatch logic to game the system.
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
name: sunrays-dev
provenance_date: '2026-11-10'
provider_name: sunrays-dev
provider_slug: sunrays-dev
slug: sunrays-dev-terms-of-service
source_date: '2026-11-10'
source_filename: sunrays-dev-terms-of-service.yml
source_heading: Terms of Service
source_page: https://sunrays.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: sunrays-dev\naid: sunrays-dev\nurl: https://sunrays.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: '2026-05-08'\npermitted_use:\n- summary: Agents booking local services via API/MCP\n  text: We accept booking requests from AI agents, dispatch local service providers, and process payment via Stripe\n    Connect.\nprohibited_use:\n- summary: Booking services not intended\n  text: Use the API to book services you do not intend to receive.\n- summary: Forging spending caps\n  text: Tamper with or forge spending_cap_signed assertions.\n- summary: Impersonation\n  text: Impersonate another person as caller_id\
  \ .\n- summary: Illegal purpose\n  text: Use the Service for any illegal purpose.\n- summary: Reverse-engineering\n  text: Attempt to reverse-engineer pricing or dispatch logic to game the system.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: California\n  text: These Terms are governed by the laws of the State of California, without regard to conflict-of-law principles.\nliability_cap:\n  text: Sunrays.dev's total liability to you for any claim arising from use of the Service is limited to the amount\n    you paid for the booking giving rise to the claim.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: Material changes will be reflected in the effective date above.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/sunrays-dev/terms/sunrays-dev-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- change_notice
summary_line: 9 quoted statements, read from sunrays-dev's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Booking
- Local Services
- MCP
- Agent-Callable
---
