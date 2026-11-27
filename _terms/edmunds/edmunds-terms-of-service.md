---
api_specs:
- filename: edmunds-vehicle-api-openapi.yml
  format: yaml
  label: Edmunds Vehicle API
  slug: edmunds-vehicle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edmunds/openapi/edmunds-vehicle-api-openapi.yml
- filename: edmunds-aiplugin-api-openapi.yml
  format: yaml
  label: Edmunds Aiplugin API
  slug: edmunds-aiplugin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edmunds/openapi/edmunds-aiplugin-api-openapi.yml
claim_count: 10
description: ''
doc:
  attribution:
    required: true
    text: You must include an Edmunds Web Logo on your Developer Application.
  caching:
    max_duration: 24 hours
    stance: conditional
    text: You may cache and thus store Edmunds Data on your system for up to 24 hours, after which such cached Edmunds Data must be purged.
  change_notice:
    period: with or without notice
    text: Edmunds reserves the right, from time to time, with or without notice to you, to change this Agreement in its sole and absolute discretion.
  governing_law:
    jurisdiction: California, USA
    text: This Agreement shall be governed by and construed in accordance with the laws of the State of California, excluding its conflicts of law rules.
  liability_cap:
    text: null
  permitted_use:
  - summary: Limited license to use Edmunds Materials
    text: Edmunds grants you a limited, non-exclusive, non-assignable, non-transferable, non-sublicensable, royalty-free (i) license during the Term to use the Edmunds Materials (other than the Photos) in your Developer Application
  prohibited_use:
  - summary: No sub-licensing or re-packaging
    text: No sub-licensing, re-packaging, or other use (including “service bureau” use) is permitted.
  - summary: No selling or sharing API keys
    text: You will not sell, lease, share, transfer, or sublicense the Edmunds API Keys, whether for direct commercial or monetary gain or otherwise, without Edmunds’ prior, express, written permission.
  rate_or_usage_limits_referenced:
    text: Edmunds may limit the number queries to the Edmunds APIs that may be submitted by your Developer Application per day.
  redistribution:
    stance: prohibited
    text: you will not copy, store, archive or distribute to any third party (other than to End Users as contemplated in this Agreement) any Edmunds Data, any metadata or any Link.
  termination_notice:
    period: null
    text: Either party may terminate the Term by giving notice of such termination to the party
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Edmunds
provenance_date: '2026-11-09'
provider_name: Edmunds
provider_slug: edmunds
slug: edmunds-terms-of-service
source_date: '2026-11-09'
source_filename: edmunds-terms-of-service.yml
source_heading: Terms of Service
source_page: https://developer.edmunds.com/terms_of_service.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Edmunds\naid: edmunds\nurl: https://developer.edmunds.com/terms_of_service.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Limited license to use Edmunds Materials\n  text: Edmunds grants you a limited, non-exclusive, non-assignable, non-transferable, non-sublicensable, royalty-free\n    (i) license during the Term to use the Edmunds Materials (other than the Photos) in your Developer Application\nprohibited_use:\n- summary: No sub-licensing or re-packaging\n  text: No sub-licensing, re-packaging, or other use (including “service bureau” use) is permitted.\n- summary: No\
  \ selling or sharing API keys\n  text: You will not sell, lease, share, transfer, or sublicense the Edmunds API Keys, whether for direct commercial\n    or monetary gain or otherwise, without Edmunds’ prior, express, written permission.\ncaching:\n  stance: conditional\n  max_duration: 24 hours\n  text: You may cache and thus store Edmunds Data on your system for up to 24 hours, after which such cached Edmunds\n    Data must be purged.\nredistribution:\n  stance: prohibited\n  text: you will not copy, store, archive or distribute to any third party (other than to End Users as contemplated\n    in this Agreement) any Edmunds Data, any metadata or any Link.\nattribution:\n  required: true\n  text: You must include an Edmunds Web Logo on your Developer Application.\ngoverning_law:\n  jurisdiction: California, USA\n  text: This Agreement shall be governed by and construed in accordance with the laws of the State of California,\n    excluding its conflicts of law rules.\nliability_cap:\n  text:\
  \ null\ntermination_notice:\n  period: null\n  text: Either party may terminate the Term by giving notice of such termination to the party\nchange_notice:\n  period: with or without notice\n  text: Edmunds reserves the right, from time to time, with or without notice to you, to change this Agreement in\n    its sole and absolute discretion.\nrate_or_usage_limits_referenced:\n  text: Edmunds may limit the number queries to the Edmunds APIs that may be submitted by your Developer Application\n    per day.\n"
source_yaml_url: https://artifacts.apis.io/edmunds/terms/edmunds-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- governing_law
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 10 quoted statements, read from Edmunds's own page on 2026-11-09.
synthetic: false
tags:
- Automobiles
- Cars
- Vehicles
- Vehicle Data
- Dealership
- Reviews
- Pricing
- Automotive
---
