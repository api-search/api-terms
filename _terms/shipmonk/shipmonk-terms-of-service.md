---
api_specs:
- filename: shipmonk-webhooks-asyncapi.yml
  format: yaml
  label: ShipMonk Webhooks
  slug: shipmonk-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/shipmonk/asyncapi/shipmonk-webhooks-asyncapi.yml
- filename: shipmonk-orders-api-openapi.yml
  format: yaml
  label: ShipMonk Orders API
  slug: shipmonk-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmonk/openapi/shipmonk-orders-api-openapi.yml
- filename: shipmonk-products-api-openapi.yml
  format: yaml
  label: ShipMonk Products API
  slug: shipmonk-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmonk/openapi/shipmonk-products-api-openapi.yml
- filename: shipmonk-receivings-api-openapi.yml
  format: yaml
  label: ShipMonk Receivings API
  slug: shipmonk-receivings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmonk/openapi/shipmonk-receivings-api-openapi.yml
- filename: shipmonk-returns-api-openapi.yml
  format: yaml
  label: ShipMonk Returns API
  slug: shipmonk-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmonk/openapi/shipmonk-returns-api-openapi.yml
- filename: shipmonk-warehouses-api-openapi.yml
  format: yaml
  label: ShipMonk Warehouses API
  slug: shipmonk-warehouses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmonk/openapi/shipmonk-warehouses-api-openapi.yml
- filename: shipmonk-webhooks-api-openapi.yml
  format: yaml
  label: ShipMonk Webhooks API
  slug: shipmonk-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmonk/openapi/shipmonk-webhooks-api-openapi.yml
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
    text: ShipMonk reserves the right to adjust its pricing for its Services, with 30 days’ notice via publication on the ShipMonk website and/or directly to the Company
  governing_law:
    jurisdiction: Florida, USA
    text: shall be construed in accordance with the applicable laws of the State of Florida without regard to conflicts of laws provisions thereof
  liability_cap:
    text: null
  permitted_use:
  - summary: Use of HTML logos to direct traffic
    text: Company may use HTML logos provided by ShipMonk through Services, auction tools features or affiliate programs without prior written consent solely for the purpose of directing web traffic to ShipMonk.com.
  - summary: Close account for any reason
    text: Company may close the Account for any reason, upon giving ShipMonk 30 days prior written notice.
  prohibited_use:
  - summary: Reverse engineering and modifying ShipMonk property
    text: Company shall not (and shall not permit others), directly or indirectly, to modify, to translate, to decompile, to disassemble, or to reverse engineer any part of the ShipMonk Property,
  - summary: Automated access without permission
    text: use any robot, spider, scraper or other automated means to access ShipMonk’s website or Services for any purpose without ShipMonk’s express written permission
  - summary: Imitating ShipMonk trademarks
    text: Company shall not copy, imitate, or use them without ShipMonk’s express prior written consent.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: to copy, to rent, to lease, to distribute, or to otherwise transfer any of the rights Company receives hereunder
  termination_notice:
    period: 30 days
    text: termination of an account with 30 days’ notice, or immediate termination.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: ShipMonk
provenance_date: '2026-11-10'
provider_name: ShipMonk
provider_slug: shipmonk
slug: shipmonk-terms-of-service
source_date: '2026-11-10'
source_filename: shipmonk-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.shipmonk.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: ShipMonk\naid: shipmonk\nurl: https://www.shipmonk.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Use of HTML logos to direct traffic\n  text: Company may use HTML logos provided by ShipMonk through Services, auction tools features or affiliate programs\n    without prior written consent solely for the purpose of directing web traffic to ShipMonk.com.\n- summary: Close account for any reason\n  text: Company may close the Account for any reason, upon giving ShipMonk 30 days prior written notice.\nprohibited_use:\n- summary: Reverse engineering and modifying\
  \ ShipMonk property\n  text: Company shall not (and shall not permit others), directly or indirectly, to modify, to translate, to decompile,\n    to disassemble, or to reverse engineer any part of the ShipMonk Property,\n- summary: Automated access without permission\n  text: use any robot, spider, scraper or other automated means to access ShipMonk’s website or Services for any\n    purpose without ShipMonk’s express written permission\n- summary: Imitating ShipMonk trademarks\n  text: Company shall not copy, imitate, or use them without ShipMonk’s express prior written consent.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: to copy, to rent, to lease, to distribute, or to otherwise transfer any of the rights Company receives hereunder\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Florida, USA\n  text: shall be construed in accordance with the applicable laws of the State of Florida without\
  \ regard to conflicts\n    of laws provisions thereof\nliability_cap:\n  text: null\ntermination_notice:\n  period: 30 days\n  text: termination of an account with 30 days’ notice, or immediate termination.\nchange_notice:\n  period: 30 days\n  text: ShipMonk reserves the right to adjust its pricing for its Services, with 30 days’ notice via publication\n    on the ShipMonk website and/or directly to the Company\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/shipmonk/terms/shipmonk-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- termination_notice
- change_notice
summary_line: 9 quoted statements, read from ShipMonk's own page on 2026-11-10.
synthetic: false
tags:
- Logistics
- Fulfillment
- 3PL
- E-Commerce
- Warehousing
- Inventory
- Shipping
- Returns
- Supply Chain
- Direct to Consumer
- Order Management
---
