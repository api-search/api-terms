---
api_specs:
- filename: oddsrelay-odds-api-openapi.yml
  format: yaml
  label: OddsRelay Odds API
  slug: oddsrelay-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsrelay/openapi/oddsrelay-odds-api-openapi.yml
- filename: oddsrelay-service-api-openapi.yml
  format: yaml
  label: OddsRelay Service API
  slug: oddsrelay-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsrelay/openapi/oddsrelay-service-api-openapi.yml
- filename: oddsrelay-account-api-openapi.yml
  format: yaml
  label: OddsRelay Account API
  slug: oddsrelay-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsrelay/openapi/oddsrelay-account-api-openapi.yml
- filename: oddsrelay-discovery-api-openapi.yml
  format: yaml
  label: OddsRelay Discovery API
  slug: oddsrelay-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsrelay/openapi/oddsrelay-discovery-api-openapi.yml
- filename: oddsrelay-historical-api-openapi.yml
  format: yaml
  label: OddsRelay Historical API
  slug: oddsrelay-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsrelay/openapi/oddsrelay-historical-api-openapi.yml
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
    period: 30 days
    text: We give at least 30 days' notice by email to the owner and members of each Account before a change takes effect.
  effective_date: Effective 27 October 2026
  governing_law:
    jurisdiction: England and Wales
    text: are governed by the law of England and Wales
  liability_cap:
    text: Our total aggregate liability arising out of or in connection with these Terms and the Service is limited to the total fees paid for your Account in the 12 months before the event giving rise to the claim.
  permitted_use:
  - summary: Personal use on paid Plans
    text: On a paid Plan, the licence is for personal use only
  - summary: Business use under an Order
    text: Under an Order, you may use the Data for your Business, and may also show the Data, or what you make from it, to your End Users, unless the Order says otherwise.
  prohibited_use:
  - summary: Competing supplier / resale of Feed
    text: resell, sublicense, syndicate, or mirror the Feed
  - summary: Business or serving others without an Order
    text: Any use by or for a Business, including its own in-house use (for example its trading, research, models or tools), is not personal use and needs an Order
  - summary: Excess rate or bulk extraction
    text: exceed your rate or usage limits, bulk-extract outside the documented API
  rate_or_usage_limits_referenced:
    text: Every Plan includes every feed type your Account's region serves, with the same rate limits
  redistribution:
    stance: conditional
    text: Reselling the Feed, or supplying the Data to other businesses as data, still needs the Order to allow it.
  termination_notice:
    period: 30 days
    text: not remedied within 30 days of written notice
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: OddsRelay
provenance_date: '2026-11-10'
provider_name: OddsRelay
provider_slug: oddsrelay
slug: oddsrelay-terms-of-service
source_date: '2026-11-10'
source_filename: oddsrelay-terms-of-service.yml
source_heading: Terms of Service
source_page: https://oddsrelay.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: OddsRelay\naid: oddsrelay\nurl: https://oddsrelay.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Effective 27 October 2026\npermitted_use:\n- summary: Personal use on paid Plans\n  text: On a paid Plan, the licence is for personal use only\n- summary: Business use under an Order\n  text: Under an Order, you may use the Data for your Business, and may also show the Data, or what you make from\n    it, to your End Users, unless the Order says otherwise.\nprohibited_use:\n- summary: Competing supplier / resale of Feed\n  text: resell, sublicense, syndicate, or mirror the Feed\n- summary: Business or serving\
  \ others without an Order\n  text: Any use by or for a Business, including its own in-house use (for example its trading, research, models\n    or tools), is not personal use and needs an Order\n- summary: Excess rate or bulk extraction\n  text: exceed your rate or usage limits, bulk-extract outside the documented API\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: Reselling the Feed, or supplying the Data to other businesses as data, still needs the Order to allow it.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: England and Wales\n  text: are governed by the law of England and Wales\nliability_cap:\n  text: Our total aggregate liability arising out of or in connection with these Terms and the Service is limited\n    to the total fees paid for your Account in the 12 months before the event giving rise to the claim.\ntermination_notice:\n  period: 30 days\n  text: not remedied within 30\
  \ days of written notice\nchange_notice:\n  period: 30 days\n  text: We give at least 30 days' notice by email to the owner and members of each Account before a change takes\n    effect.\nrate_or_usage_limits_referenced:\n  text: Every Plan includes every feed type your Account's region serves, with the same rate limits\n"
source_yaml_url: https://artifacts.apis.io/oddsrelay/terms/oddsrelay-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from OddsRelay's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Sports Betting
- Odds
- Sports Data
- Matched Betting
- Data Feed
---
