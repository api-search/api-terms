---
api_specs:
- filename: citedtravel-com-billing-api-openapi.yml
  format: yaml
  label: CitedTravel Billing API
  slug: citedtravel-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citedtravel-com/openapi/citedtravel-com-billing-api-openapi.yml
- filename: citedtravel-com-entry-api-openapi.yml
  format: yaml
  label: CitedTravel Entry API
  slug: citedtravel-com-entry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citedtravel-com/openapi/citedtravel-com-entry-api-openapi.yml
- filename: citedtravel-com-facts-api-openapi.yml
  format: yaml
  label: CitedTravel Facts API
  slug: citedtravel-com-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citedtravel-com/openapi/citedtravel-com-facts-api-openapi.yml
- filename: citedtravel-com-meta-api-openapi.yml
  format: yaml
  label: CitedTravel Meta API
  slug: citedtravel-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citedtravel-com/openapi/citedtravel-com-meta-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: true
    text: When you display facts, you must show the attribution strings returned with each response.
  caching:
    max_duration: 30 days
    stance: conditional
    text: You may keep an API output in your cache and serve it from there for up to 24 hours on the free plan, without a key and with pay-per-call, and for up to 30 days on Builder and Pro.
  change_notice:
    period: 30 days
    text: For material changes we will give at least 30 days' notice on the website
  effective_date: 'In force from 2026-10-18 for new users (existing users: see the version history)'
  governing_law:
    jurisdiction: Wyoming, United States
    text: These Terms are governed by the laws of the State of Wyoming, United States, without regard to its conflict-of-laws rules.
  liability_cap:
    text: Our total liability for all claims relating to the Service or these Terms is limited to the greater of (a) the amounts you paid for the Service in the 12 months before the event giving rise to the claim
  permitted_use:
  - summary: Calling the Service from AI agents
    text: You may call the Service from AI agents and other automated systems.
  - summary: Using outputs in own products and agents
    text: we grant you a non-exclusive, worldwide, non-transferable licence, while you use the Service, to use, cache and display API outputs in your own products and agents.
  prohibited_use:
  - summary: Scraping or rebuilding dataset
    text: scrape or bulk-download the website or API beyond your plan's limits, or use the Service to rebuild, republish or sell the dataset as a competing product
  - summary: Presenting outputs as official decisions
    text: present outputs as an official government decision, a guarantee of entry or boarding, or legal or immigration advice
  rate_or_usage_limits_referenced:
    text: Today the free plan includes 1,000 calls per month per key, of which up to 50 may be entry lookups, and 60 requests per minute
  redistribution:
    stance: conditional
    text: do not sell, resell, rent or sublicense access to the Service beyond what your plan allows
  termination_notice:
    period: null
    text: Where reasonable we will tell you first.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: CitedTravel
provenance_date: '2026-11-09'
provider_name: CitedTravel
provider_slug: citedtravel-com
slug: citedtravel-com-terms-of-service
source_date: '2026-11-09'
source_filename: citedtravel-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://citedtravel.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: CitedTravel\naid: citedtravel-com\nurl: https://citedtravel.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'In force from 2026-10-18 for new users (existing users: see the version history)'\npermitted_use:\n- summary: Calling the Service from AI agents\n  text: You may call the Service from AI agents and other automated systems.\n- summary: Using outputs in own products and agents\n  text: we grant you a non-exclusive, worldwide, non-transferable licence, while you use the Service, to use, cache\n    and display API outputs in your own products and agents.\nprohibited_use:\n- summary: Scraping or\
  \ rebuilding dataset\n  text: scrape or bulk-download the website or API beyond your plan's limits, or use the Service to rebuild, republish\n    or sell the dataset as a competing product\n- summary: Presenting outputs as official decisions\n  text: present outputs as an official government decision, a guarantee of entry or boarding, or legal or immigration\n    advice\ncaching:\n  stance: conditional\n  max_duration: 30 days\n  text: You may keep an API output in your cache and serve it from there for up to 24 hours on the free plan, without\n    a key and with pay-per-call, and for up to 30 days on Builder and Pro.\nredistribution:\n  stance: conditional\n  text: do not sell, resell, rent or sublicense access to the Service beyond what your plan allows\nattribution:\n  required: true\n  text: When you display facts, you must show the attribution strings returned with each response.\ngoverning_law:\n  jurisdiction: Wyoming, United States\n  text: These Terms are governed by the laws\
  \ of the State of Wyoming, United States, without regard to its conflict-of-laws\n    rules.\nliability_cap:\n  text: Our total liability for all claims relating to the Service or these Terms is limited to the greater of (a)\n    the amounts you paid for the Service in the 12 months before the event giving rise to the claim\ntermination_notice:\n  period: null\n  text: Where reasonable we will tell you first.\nchange_notice:\n  period: 30 days\n  text: For material changes we will give at least 30 days' notice on the website\nrate_or_usage_limits_referenced:\n  text: Today the free plan includes 1,000 calls per month per key, of which up to 50 may be entry lookups, and\n    60 requests per minute\n"
source_yaml_url: https://artifacts.apis.io/citedtravel-com/terms/citedtravel-com-terms-of-service.yml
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
summary_line: 12 quoted statements, read from CitedTravel's own page on 2026-11-09.
synthetic: false
tags:
- Travel
- Data
- Travel Facts
- Open Data
---
