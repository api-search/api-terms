---
api_specs:
- filename: voltcast-com-prices-api-openapi.yml
  format: yaml
  label: voltcast-com Prices API
  slug: voltcast-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltcast-com/openapi/voltcast-com-prices-api-openapi.yml
- filename: voltcast-com-public-api-openapi.yml
  format: yaml
  label: voltcast-com Public API
  slug: voltcast-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltcast-com/openapi/voltcast-com-public-api-openapi.yml
- filename: voltcast-com-zones-api-openapi.yml
  format: yaml
  label: voltcast-com Zones API
  slug: voltcast-com-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltcast-com/openapi/voltcast-com-zones-api-openapi.yml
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
    period: 30 days
    text: We may update these terms with 30 days' notice to your account email.
  effective_date: '2026-07-10'
  governing_law:
    jurisdiction: Denmark
    text: These terms are governed by the laws of Denmark; venue is the courts of Copenhagen, without prejudice to mandatory consumer rights.
  liability_cap:
    text: To the maximum extent permitted by law, Voltcast is not liable for losses arising from reliance on data or forecasts, beyond the fees you paid us in the preceding 3 months.
  permitted_use:
  - summary: Subscription API use of market data and forecasts
    text: Voltcast provides European electricity market data, probabilistic price forecasts, optimization outputs and event webhooks via a subscription API.
  - summary: Commercial use on paid tiers
    text: paid tiers permit commercial use per your plan.
  prohibited_use:
  - summary: Circumventing limits, key sharing, raw-data redistribution product
    text: Do not circumvent rate limits, share keys across organizations, or use the Service to build a competing raw-data redistribution product
  rate_or_usage_limits_referenced:
    text: Plan entitlements (zones, history depth, forecast quantiles, webhook rules, rate limits) are described on the pricing page and enforced technically.
  redistribution:
    stance: conditional
    text: Verbatim prices for other bidding zones may require a NEMO license for redistribution
  termination_notice:
    period: null
    text: We may suspend accounts that breach these terms, with notice where practicable.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: voltcast-com
provenance_date: '2026-11-10'
provider_name: voltcast-com
provider_slug: voltcast-com
slug: voltcast-com-terms-of-service
source_date: '2026-11-10'
source_filename: voltcast-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://voltcast.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: voltcast-com\naid: voltcast-com\nurl: https://voltcast.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: '2026-07-10'\npermitted_use:\n- summary: Subscription API use of market data and forecasts\n  text: Voltcast provides European electricity market data, probabilistic price forecasts, optimization outputs\n    and event webhooks via a subscription API.\n- summary: Commercial use on paid tiers\n  text: paid tiers permit commercial use per your plan.\nprohibited_use:\n- summary: Circumventing limits, key sharing, raw-data redistribution product\n  text: Do not circumvent rate limits, share keys\
  \ across organizations, or use the Service to build a competing\n    raw-data redistribution product\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: Verbatim prices for other bidding zones may require a NEMO license for redistribution\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Denmark\n  text: These terms are governed by the laws of Denmark; venue is the courts of Copenhagen, without prejudice to\n    mandatory consumer rights.\nliability_cap:\n  text: To the maximum extent permitted by law, Voltcast is not liable for losses arising from reliance on data\n    or forecasts, beyond the fees you paid us in the preceding 3 months.\ntermination_notice:\n  period: null\n  text: We may suspend accounts that breach these terms, with notice where practicable.\nchange_notice:\n  period: 30 days\n  text: We may update these terms with 30 days' notice to your account email.\nrate_or_usage_limits_referenced:\n\
  \  text: Plan entitlements (zones, history depth, forecast quantiles, webhook rules, rate limits) are described on\n    the pricing page and enforced technically.\n"
source_yaml_url: https://artifacts.apis.io/voltcast-com/terms/voltcast-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from voltcast-com's own page on 2026-11-10.
synthetic: false
tags:
- Video
- Streaming
- Media
- Platform
---
