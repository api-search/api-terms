---
api_specs:
- filename: lyft-concierge-rides-api-openapi.yml
  format: yaml
  label: lyft Concierge Rides API
  slug: lyft-concierge-rides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lyft/openapi/lyft-concierge-rides-api-openapi.yml
- filename: lyft-cost-estimates-api-openapi.yml
  format: yaml
  label: lyft Cost Estimates API
  slug: lyft-cost-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lyft/openapi/lyft-cost-estimates-api-openapi.yml
- filename: lyft-drivers-api-openapi.yml
  format: yaml
  label: lyft Drivers API
  slug: lyft-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lyft/openapi/lyft-drivers-api-openapi.yml
- filename: lyft-eta-api-openapi.yml
  format: yaml
  label: lyft ETA API
  slug: lyft-eta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lyft/openapi/lyft-eta-api-openapi.yml
- filename: lyft-profile-api-openapi.yml
  format: yaml
  label: lyft Profile API
  slug: lyft-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lyft/openapi/lyft-profile-api-openapi.yml
- filename: lyft-ride-types-api-openapi.yml
  format: yaml
  label: lyft Ride Types API
  slug: lyft-ride-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lyft/openapi/lyft-ride-types-api-openapi.yml
- filename: lyft-rides-api-openapi.yml
  format: yaml
  label: lyft Rides API
  slug: lyft-rides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lyft/openapi/lyft-rides-api-openapi.yml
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
    text: Lyft reserves the right to modify the terms and conditions of this Agreement, including by changing or deleting existing terms or by adding new ones, and such modifications shall be binding on you upon your acceptance of the modified Agreement.
  effective_date: February 9, 2026
  governing_law:
    jurisdiction: State of Delaware (fallback for arbitration if FAA inapplicable)
    text: If the FAA is inapplicable for any reason, then this Arbitration Agreement is governed by the laws of the State of Delaware
  liability_cap:
    text: null
  permitted_use:
  - summary: Use of Lyft Platform as User
    text: The Lyft Platform may only be used by individuals who have the right and authority to enter into this Agreement and are fully able and competent to satisfy the terms, conditions, and obligations herein.
  prohibited_use:
  - summary: Scraping and automated access
    text: use any robot, spider, site search/retrieval application, or other manual or automatic device or process to retrieve, index, scrape, "data mine", copy, access, acquire information, generate impressions or clicks
  - summary: Reverse engineering
    text: modify, adapt, translate, reverse engineer, decipher, decompile or otherwise disassemble any portion of the Lyft Platform
  - summary: Redistribution of platform access
    text: rent, lease, lend, sell, redistribute, license or sublicense the Lyft Platform or access to any portion of the Lyft Platform
  rate_or_usage_limits_referenced:
    text: Lyft advises you to use the Lyft Platform with a data plan with unlimited or very high data usage limits
  redistribution:
    stance: prohibited
    text: rent, lease, lend, sell, redistribute, license or sublicense the Lyft Platform or access to any portion of the Lyft Platform
  termination_notice:
    period: seven (7) days' prior written notice
    text: by User, without cause, upon seven (7) days' prior written notice to Lyft
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Lyft
provenance_date: '2026-11-10'
provider_name: Lyft
provider_slug: lyft
slug: lyft-terms-of-service
source_date: '2026-11-10'
source_filename: lyft-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.lyft.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Lyft\naid: lyft\nurl: https://www.lyft.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: February 9, 2026\npermitted_use:\n- summary: Use of Lyft Platform as User\n  text: The Lyft Platform may only be used by individuals who have the right and authority to enter into this Agreement\n    and are fully able and competent to satisfy the terms, conditions, and obligations herein.\nprohibited_use:\n- summary: Scraping and automated access\n  text: use any robot, spider, site search/retrieval application, or other manual or automatic device or process\n    to retrieve, index, scrape, \"\
  data mine\", copy, access, acquire information, generate impressions or clicks\n- summary: Reverse engineering\n  text: modify, adapt, translate, reverse engineer, decipher, decompile or otherwise disassemble any portion of\n    the Lyft Platform\n- summary: Redistribution of platform access\n  text: rent, lease, lend, sell, redistribute, license or sublicense the Lyft Platform or access to any portion\n    of the Lyft Platform\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: rent, lease, lend, sell, redistribute, license or sublicense the Lyft Platform or access to any portion\n    of the Lyft Platform\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: State of Delaware (fallback for arbitration if FAA inapplicable)\n  text: If the FAA is inapplicable for any reason, then this Arbitration Agreement is governed by the laws of the\n    State of Delaware\nliability_cap:\n  text: null\ntermination_notice:\n\
  \  period: seven (7) days' prior written notice\n  text: by User, without cause, upon seven (7) days' prior written notice to Lyft\nchange_notice:\n  period: null\n  text: Lyft reserves the right to modify the terms and conditions of this Agreement, including by changing or deleting\n    existing terms or by adding new ones, and such modifications shall be binding on you upon your acceptance of\n    the modified Agreement.\nrate_or_usage_limits_referenced:\n  text: Lyft advises you to use the Lyft Platform with a data plan with unlimited or very high data usage limits\n"
source_yaml_url: https://artifacts.apis.io/lyft/terms/lyft-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from Lyft's own page on 2026-11-10.
synthetic: false
tags:
- Transportation
- Mobility
- Ride Hailing
- Micromobility
- Bike Share
- Scooters
- GBFS
- Logistics
- Travel
---
