---
claim_count: 5
description: ''
doc:
  attribution:
    required: true
    text: 'If you display addresses that came from here, say where they came from: a line in a footer or an about page naming G-NAF and Geoscape Australia satisfies it.'
  caching:
    max_duration: null
    stance: allowed
    text: you may use the data commercially, store it, and build on it.
  change_notice:
    period: null
    text: null
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Commercial use, storage and building on returned data
    text: The licence is attribution, so you may use the data commercially, store it, and build on it.
  rate_or_usage_limits_referenced:
    text: the limits are the ones published on the pricing page and returned in the headers of every response.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: Plans are billed monthly or yearly through Stripe and cancellable at any time.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Locio
provenance_date: '2026-11-09'
provider_name: Locio
provider_slug: locio
slug: locio-terms-of-service
source_date: '2026-11-09'
source_filename: locio-terms-of-service.yml
source_heading: Terms of Service
source_page: https://locio.com.au/legal/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Locio\naid: locio\nurl: https://locio.com.au/legal/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Commercial use, storage and building on returned data\n  text: The licence is attribution, so you may use the data commercially, store it, and build on it.\nprohibited_use: []\ncaching:\n  stance: allowed\n  max_duration: null\n  text: you may use the data commercially, store it, and build on it.\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: true\n  text: 'If you display addresses that came from here, say where they came from: a line in a footer\
  \ or an about\n    page naming G-NAF and Geoscape Australia satisfies it.'\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: Plans are billed monthly or yearly through Stripe and cancellable at any time.\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: the limits are the ones published on the pricing page and returned in the headers of every response.\n"
source_yaml_url: https://artifacts.apis.io/locio/terms/locio-terms-of-service.yml
stated_fields:
- permitted_use
- caching
- attribution
- termination_notice
- rate_or_usage_limits_referenced
summary_line: 5 quoted statements, read from Locio's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Address
- Geocoding
- MCP
---
