---
api_specs:
- filename: flyitalyadsb-live-api-openapi.yml
  format: yaml
  label: FlyItalyADSB Live API
  slug: flyitalyadsb-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyitalyadsb/openapi/flyitalyadsb-live-api-openapi.yml
- filename: flyitalyadsb-account-api-openapi.yml
  format: yaml
  label: FlyItalyADSB Account API
  slug: flyitalyadsb-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyitalyadsb/openapi/flyitalyadsb-account-api-openapi.yml
- filename: flyitalyadsb-events-api-openapi.yml
  format: yaml
  label: FlyItalyADSB Events API
  slug: flyitalyadsb-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyitalyadsb/openapi/flyitalyadsb-events-api-openapi.yml
- filename: flyitalyadsb-flights-api-openapi.yml
  format: yaml
  label: FlyItalyADSB Flights API
  slug: flyitalyadsb-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyitalyadsb/openapi/flyitalyadsb-flights-api-openapi.yml
- filename: flyitalyadsb-history-api-openapi.yml
  format: yaml
  label: FlyItalyADSB History API
  slug: flyitalyadsb-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyitalyadsb/openapi/flyitalyadsb-history-api-openapi.yml
- filename: flyitalyadsb-keys-api-openapi.yml
  format: yaml
  label: FlyItalyADSB Keys API
  slug: flyitalyadsb-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyitalyadsb/openapi/flyitalyadsb-keys-api-openapi.yml
- filename: flyitalyadsb-live-api-openapi.yml
  format: yaml
  label: FlyItalyADSB Live API
  slug: flyitalyadsb-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyitalyadsb/openapi/flyitalyadsb-live-api-openapi.yml
- filename: flyitalyadsb-watch-api-openapi.yml
  format: yaml
  label: FlyItalyADSB Watch API
  slug: flyitalyadsb-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyitalyadsb/openapi/flyitalyadsb-watch-api-openapi.yml
- filename: flyitalyadsb-webhooks-api-openapi.yml
  format: yaml
  label: FlyItalyADSB Webhooks API
  slug: flyitalyadsb-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyitalyadsb/openapi/flyitalyadsb-webhooks-api-openapi.yml
claim_count: 14
description: ''
doc:
  attribution:
    required: true
    text: anyone reusing it must credit "FlyItalyADSB" with a link to flyitalyadsb.com and share derivative works under the same licence.
  caching:
    max_duration: null
    stance: allowed
    text: your server can use it to serve your product's users, caching the responses too.
  change_notice:
    period: at least 30 days
    text: at least 30 days in advance for paid plans.
  effective_date: Version of 27 October 2026
  governing_law:
    jurisdiction: Italy
    text: Italian law applies.
  liability_cap:
    text: To the extent permitted by law, Nesso Labs S.r.l. is not liable for indirect damages or lost profits arising from the use of the service
  permitted_use:
  - summary: Commercial use on all plans
    text: Commercial use is allowed on every plan, Free included, within that plan's limits.
  - summary: Embed key in distributed products
    text: A key can be built into an app or device you distribute or sell, and your server can use it to serve your product's users, caching the responses too.
  prohibited_use:
  - summary: Safety-of-life, ATC or navigation use
    text: use the data for safety of life, air traffic control or navigation
  - summary: Sharing keys or evading limits
    text: give your key to others for use in their own products, or work around the limits (several keys or IP addresses for the same use)
  - summary: Real-time resale without agreement
    text: resell or redistribute the data in real time as an API or feed for other people's products without a written agreement with us
  - summary: Unlawful use or stalking
    text: use the service for unlawful activities, or to follow or harass people
  rate_or_usage_limits_referenced:
    text: The plans, with their prices and limits (requests per minute per key, requests per month, maximum radius), are described at flyitalyadsb.com/data/api.
  redistribution:
    stance: conditional
    text: resell or redistribute the data in real time as an API or feed for other people's products without a written agreement with us
  termination_notice:
    period: null
    text: a cancellation takes effect at the end of the period already paid, after which the key goes back to the Free plan.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: FlyItalyADSB
provenance_date: '2026-11-09'
provider_name: FlyItalyADSB
provider_slug: flyitalyadsb
slug: flyitalyadsb-terms-of-service
source_date: '2026-11-09'
source_filename: flyitalyadsb-terms-of-service.yml
source_heading: Terms of Service
source_page: https://flyitalyadsb.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: FlyItalyADSB\naid: flyitalyadsb\nurl: https://flyitalyadsb.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Version of 27 October 2026\npermitted_use:\n- summary: Commercial use on all plans\n  text: Commercial use is allowed on every plan, Free included, within that plan's limits.\n- summary: Embed key in distributed products\n  text: A key can be built into an app or device you distribute or sell, and your server can use it to serve your\n    product's users, caching the responses too.\nprohibited_use:\n- summary: Safety-of-life, ATC or navigation use\n  text: use the data for safety of life, air\
  \ traffic control or navigation\n- summary: Sharing keys or evading limits\n  text: give your key to others for use in their own products, or work around the limits (several keys or IP addresses\n    for the same use)\n- summary: Real-time resale without agreement\n  text: resell or redistribute the data in real time as an API or feed for other people's products without a written\n    agreement with us\n- summary: Unlawful use or stalking\n  text: use the service for unlawful activities, or to follow or harass people\ncaching:\n  stance: allowed\n  max_duration: null\n  text: your server can use it to serve your product's users, caching the responses too.\nredistribution:\n  stance: conditional\n  text: resell or redistribute the data in real time as an API or feed for other people's products without a written\n    agreement with us\nattribution:\n  required: true\n  text: anyone reusing it must credit \"FlyItalyADSB\" with a link to flyitalyadsb.com and share derivative works\n    under\
  \ the same licence.\ngoverning_law:\n  jurisdiction: Italy\n  text: Italian law applies.\nliability_cap:\n  text: To the extent permitted by law, Nesso Labs S.r.l. is not liable for indirect damages or lost profits arising\n    from the use of the service\ntermination_notice:\n  period: null\n  text: a cancellation takes effect at the end of the period already paid, after which the key goes back to the\n    Free plan.\nchange_notice:\n  period: at least 30 days\n  text: at least 30 days in advance for paid plans.\nrate_or_usage_limits_referenced:\n  text: The plans, with their prices and limits (requests per minute per key, requests per month, maximum radius),\n    are described at flyitalyadsb.com/data/api.\n"
source_yaml_url: https://artifacts.apis.io/flyitalyadsb/terms/flyitalyadsb-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 14 quoted statements, read from FlyItalyADSB's own page on 2026-11-09.
synthetic: false
tags:
- ADS-B
- MLAT
- Aviation
- Flight Tracking
- Open Data
---
