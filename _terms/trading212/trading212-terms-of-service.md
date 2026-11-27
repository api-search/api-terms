---
api_specs:
- filename: trading212-accounts-api-openapi.yml
  format: yaml
  label: Trading 212 Accounts API
  slug: trading212-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trading212/openapi/trading212-accounts-api-openapi.yml
- filename: trading212-historical-events-api-openapi.yml
  format: yaml
  label: Trading 212 Historical events API
  slug: trading212-historical-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trading212/openapi/trading212-historical-events-api-openapi.yml
- filename: trading212-instruments-api-openapi.yml
  format: yaml
  label: Trading 212 Instruments API
  slug: trading212-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trading212/openapi/trading212-instruments-api-openapi.yml
- filename: trading212-orders-api-openapi.yml
  format: yaml
  label: Trading 212 Orders API
  slug: trading212-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trading212/openapi/trading212-orders-api-openapi.yml
- filename: trading212-pies-deprecated-api-openapi.yml
  format: yaml
  label: Trading 212 Pies (Deprecated) API
  slug: trading212-pies-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trading212/openapi/trading212-pies-deprecated-api-openapi.yml
- filename: trading212-positions-api-openapi.yml
  format: yaml
  label: Trading 212 Positions API
  slug: trading212-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trading212/openapi/trading212-positions-api-openapi.yml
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
    period: null
    text: We may update these API Terms from time to time without providing you with prior notice.
  effective_date: These API Terms were last updated and published on 17.10.2025.
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Personal testing use of API
    text: We provide you with access to our API solely for your personal use (and not for managing assets of a third party in any capacity) and only for testing purposes, subject to these API Terms.
  - summary: Read-only account information
    text: You will have access to information relating to your Investments, Pies, your Invest Account and/or your Stocks ISA Account in read-only mode through the API.
  - summary: Placing orders via API
    text: You may also place Orders and provide Instructions to Deal for you electronically through the API.
  prohibited_use:
  - summary: Algorithmic trading or commercial services
    text: You are expressly prohibited from using our API for Algorithmic Trading purposes or for providing any commercial services, such as agent, brokerage, and/or asset management services
  - summary: Repackaging or reselling
    text: You shall not, under any circumstances, repackage or resell the Services or any part of them, including the API or Service Data
  - summary: Benchmarking or monitoring
    text: You may not use or access the API or a Service to monitor the availability, performance, or functionality of any part of the API, the Service Data, a third-party service or for any similar benchmarking purposes
  - summary: Reverse engineering and circumvention
    text: reverse engineer, decompile, disassemble or derive source code, underlying ideas, algorithms, structure or organisational form from the Services or our API
  rate_or_usage_limits_referenced:
    text: The API has certain limitations, such as limits for pulling or pushing data and the currency in which an Order is executed.
  redistribution:
    stance: conditional
    text: you will not retransmit, redistribute, publish, disclose or display in whole or in part such data or information to third parties except as required by the Applicable Law or as agreed between us
  termination_notice:
    period: null
    text: We can do this at any time, without reason or notice to you.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Trading 212
provenance_date: '2026-11-10'
provider_name: Trading 212
provider_slug: trading212
slug: trading212-terms-of-service
source_date: '2026-11-10'
source_filename: trading212-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.trading212.com/legal-documentation/API-Terms_EN.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Trading 212\naid: trading212\nurl: https://www.trading212.com/legal-documentation/API-Terms_EN.pdf\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: These API Terms were last updated and published on 17.10.2025.\npermitted_use:\n- summary: Personal testing use of API\n  text: We provide you with access to our API solely for your personal use (and not for managing assets of a third\n    party in any capacity) and only for testing purposes, subject to these API Terms.\n- summary: Read-only account information\n  text: You will have access to information relating to your Investments, Pies, your Invest Account and/or\
  \ your\n    Stocks ISA Account in read-only mode through the API.\n- summary: Placing orders via API\n  text: You may also place Orders and provide Instructions to Deal for you electronically through the API.\nprohibited_use:\n- summary: Algorithmic trading or commercial services\n  text: You are expressly prohibited from using our API for Algorithmic Trading purposes or for providing any commercial\n    services, such as agent, brokerage, and/or asset management services\n- summary: Repackaging or reselling\n  text: You shall not, under any circumstances, repackage or resell the Services or any part of them, including\n    the API or Service Data\n- summary: Benchmarking or monitoring\n  text: You may not use or access the API or a Service to monitor the availability, performance, or functionality\n    of any part of the API, the Service Data, a third-party service or for any similar benchmarking purposes\n- summary: Reverse engineering and circumvention\n  text: reverse engineer, decompile,\
  \ disassemble or derive source code, underlying ideas, algorithms, structure\n    or organisational form from the Services or our API\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: you will not retransmit, redistribute, publish, disclose or display in whole or in part such data or information\n    to third parties except as required by the Applicable Law or as agreed between us\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: We can do this at any time, without reason or notice to you.\nchange_notice:\n  period: null\n  text: We may update these API Terms from time to time without providing you with prior notice.\nrate_or_usage_limits_referenced:\n  text: The API has certain limitations, such as limits for pulling or pushing data and the currency in which an\n    Order is executed.\n"
source_yaml_url: https://artifacts.apis.io/trading212/terms/trading212-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from Trading 212's own page on 2026-11-10.
synthetic: false
tags:
- Investing
- Finance
- Trading
- Stocks
- Portfolio
- Commission-Free
- ISA
---
