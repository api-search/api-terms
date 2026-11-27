---
api_specs:
- filename: hotel-engine-catalogservice-api-openapi.yml
  format: yaml
  label: Engine Catalog Service API
  slug: hotel-engine-catalogservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotel-engine/openapi/hotel-engine-catalogservice-api-openapi.yml
- filename: hotel-engine-lodgingbookingservice-api-openapi.yml
  format: yaml
  label: Engine Lodging Booking Service API
  slug: hotel-engine-lodgingbookingservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotel-engine/openapi/hotel-engine-lodgingbookingservice-api-openapi.yml
- filename: hotel-engine-lodgingshoppingservice-api-openapi.yml
  format: yaml
  label: Engine Lodging Shopping Service API
  slug: hotel-engine-lodgingshoppingservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotel-engine/openapi/hotel-engine-lodgingshoppingservice-api-openapi.yml
- filename: hotel-engine-content-service-api-openapi.yml
  format: yaml
  label: Engine Content Service API
  slug: hotel-engine-content-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotel-engine/openapi/hotel-engine-content-service-api-openapi.yml
claim_count: 8
description: ''
doc:
  attribution:
    required: true
    source: https://github.com/engine-public/engine-partner-api/blob/main/LICENSE
    text: You must retain, in the Source form of any Derivative Works that You distribute, all copyright, patent, trademark, and attribution notices from the Source form of the Work
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: Engine reserves the right to make any changes, at any time, to this Agreement and all policies and program specific terms referenced herein
  effective_date: October 26, 2026
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Personal or authorized corporate hotel/flight/car bookings
    text: I will only use the Site to make legitimate reservations for myself or for another person for whom I am legally authorized to act
  - source: https://github.com/engine-public/engine-partner-api/blob/main/LICENSE
    summary: Reproduce and distribute
    text: You may reproduce and distribute copies of the Work or Derivative Works thereof in any medium, with or without modifications
  prohibited_use:
  - summary: Sharing login or transferring account
    text: You may not transfer or sell your Member Account to another party without Engine’s prior written consent.
  - summary: Hidden-city / point-beyond ticketing
    text: You agree not to purchase a ticket or tickets containing flight segments that you will not be using, such as a “point-beyond”, “hidden-city”, or “back-to-back tickets” if those practices are prohibited by the airline(s).
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    source: https://github.com/engine-public/engine-partner-api/blob/main/LICENSE
    stance: allowed
    text: You may reproduce and distribute copies of the Work or Derivative Works thereof in any medium, with or without modifications, and in Source or Object form
  termination_notice:
    period: null
    text: Engine reserves the right to refuse or cancel service to anyone, cancel Member, Administrator and/or User Accounts, terminate any Member from further participation in Engine.com for any reason and without notice, at any time
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Engine
provenance_date: '2026-11-09'
provider_name: Engine
provider_slug: hotel-engine
slug: hotel-engine-terms-of-service
source_date: '2026-11-09'
source_filename: hotel-engine-terms-of-service.yml
source_heading: Terms of Service
source_page: https://engine.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Engine\naid: hotel-engine\nurl: https://engine.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\n  sources:\n  - https://engine.com/terms-of-service\n  - https://github.com/engine-public/engine-partner-api/blob/main/LICENSE\neffective_date: October 26, 2026\npermitted_use:\n- summary: Personal or authorized corporate hotel/flight/car bookings\n  text: I will only use the Site to make legitimate reservations for myself or for another person for whom I am\n    legally authorized to act\n- summary: Reproduce and distribute\n  text: You may reproduce and distribute copies of the Work or Derivative\
  \ Works thereof in any medium, with or without\n    modifications\n  source: https://github.com/engine-public/engine-partner-api/blob/main/LICENSE\nprohibited_use:\n- summary: Sharing login or transferring account\n  text: You may not transfer or sell your Member Account to another party without Engine’s prior written consent.\n- summary: Hidden-city / point-beyond ticketing\n  text: You agree not to purchase a ticket or tickets containing flight segments that you will not be using, such\n    as a “point-beyond”, “hidden-city”, or “back-to-back tickets” if those practices are prohibited by the airline(s).\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: allowed\n  text: You may reproduce and distribute copies of the Work or Derivative Works thereof in any medium, with or without\n    modifications, and in Source or Object form\n  source: https://github.com/engine-public/engine-partner-api/blob/main/LICENSE\nattribution:\n  required: true\n \
  \ text: You must retain, in the Source form of any Derivative Works that You distribute, all copyright, patent,\n    trademark, and attribution notices from the Source form of the Work\n  source: https://github.com/engine-public/engine-partner-api/blob/main/LICENSE\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: Engine reserves the right to refuse or cancel service to anyone, cancel Member, Administrator and/or User\n    Accounts, terminate any Member from further participation in Engine.com for any reason and without notice, at\n    any time\nchange_notice:\n  period: null\n  text: Engine reserves the right to make any changes, at any time, to this Agreement and all policies and program\n    specific terms referenced herein\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/hotel-engine/terms/hotel-engine-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- termination_notice
- change_notice
summary_line: 8 quoted statements, read from Engine's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Travel
- Business Travel
- Lodging
- Hotels
- Booking
- Travel Management
- Expense Management
- Payments
- gRPC
- Protobuf
- Partner API
---
