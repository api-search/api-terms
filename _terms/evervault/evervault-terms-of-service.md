---
api_specs:
- filename: evervault-core-api-openapi.yml
  format: yaml
  label: Evervault Core API
  slug: evervault-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evervault/openapi/evervault-core-api-openapi.yml
- filename: evervault-payments-api-openapi.yml
  format: yaml
  label: Evervault Payments API
  slug: evervault-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evervault/openapi/evervault-payments-api-openapi.yml
- filename: evervault-webhooks-api-openapi.yml
  format: yaml
  label: Evervault Webhooks API
  slug: evervault-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evervault/openapi/evervault-webhooks-api-openapi.yml
- filename: evervault-evervault-api-api-openapi.yml
  format: yaml
  label: Evervault API
  slug: evervault-evervault-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evervault/openapi/evervault-evervault-api-api-openapi.yml
claim_count: 12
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
    text: we will provide you with at least 30 days’ advance notice before revisions become applicable to you
  effective_date: November 7, 2025
  governing_law:
    jurisdiction: Ireland
    text: shall be governed by and construed in accordance with the laws of Ireland.
  liability_cap:
    text: null
  permitted_use:
  - summary: Use of Services for own commercial use under licence
    text: Evervault hereby grants you, solely during the term of this Agreement, a non-exclusive, non-transferable, non-sublicensable right to access and use the Services, the Dashboard and the Documentation for your own commercial use.
  - summary: Use Systems as described in Documentation
    text: You may use the Systems solely as described in the Documentation.
  prohibited_use:
  - summary: Reverse engineering and copying
    text: attempt to copy, modify, duplicate, create derivative works from, frame, mirror, republish, download, display, transmit, or distribute all or any portion of
  - summary: Reverse engineering
    text: attempt to de-compile, reverse compile, disassemble, reverse engineer or otherwise reduce to human-perceivable form all or any part of the Evervault software or Services
  - summary: Building competing product
    text: access all or any part of the Services and Documentation in order to build a product or service which competes with the Services and/or the Documentation
  - summary: Service bureau use
    text: use the Services and/or Documentation to provide services to third parties, e.g. on a service bureau basis
  - summary: Unlawful or fraudulent purpose
    text: for an unauthorised, fraudulent or illegal purpose
  - summary: Unsolicited advertising
    text: to send any unsolicited or unauthorized advertising, promotional materials, ‘junk mail’, ‘spam’, ‘chain letters’, ‘pyramid schemes’, or any other form of such solicitation
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: license, sell, rent, lease, transfer, assign, distribute, display, disclose, or otherwise commercially exploit, or otherwise make the Services and/or Documentation available to any third party
  termination_notice:
    period: reasonable advance notice
    text: We may terminate this Agreement or close your Evervault Account at any time for any reason by providing you with reasonable advance notice
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Evervault
provenance_date: '2026-11-09'
provider_name: Evervault
provider_slug: evervault
slug: evervault-terms-of-service
source_date: '2026-11-09'
source_filename: evervault-terms-of-service.yml
source_heading: Terms of Service
source_page: https://evervault.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Evervault\naid: evervault\nurl: https://evervault.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: November 7, 2025\npermitted_use:\n- summary: Use of Services for own commercial use under licence\n  text: Evervault hereby grants you, solely during the term of this Agreement, a non-exclusive, non-transferable,\n    non-sublicensable right to access and use the Services, the Dashboard and the Documentation for your own commercial\n    use.\n- summary: Use Systems as described in Documentation\n  text: You may use the Systems solely as described in the Documentation.\nprohibited_use:\n\
  - summary: Reverse engineering and copying\n  text: attempt to copy, modify, duplicate, create derivative works from, frame, mirror, republish, download, display,\n    transmit, or distribute all or any portion of\n- summary: Reverse engineering\n  text: attempt to de-compile, reverse compile, disassemble, reverse engineer or otherwise reduce to human-perceivable\n    form all or any part of the Evervault software or Services\n- summary: Building competing product\n  text: access all or any part of the Services and Documentation in order to build a product or service which competes\n    with the Services and/or the Documentation\n- summary: Service bureau use\n  text: use the Services and/or Documentation to provide services to third parties, e.g. on a service bureau basis\n- summary: Unlawful or fraudulent purpose\n  text: for an unauthorised, fraudulent or illegal purpose\n- summary: Unsolicited advertising\n  text: to send any unsolicited or unauthorized advertising, promotional materials,\
  \ ‘junk mail’, ‘spam’, ‘chain\n    letters’, ‘pyramid schemes’, or any other form of such solicitation\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: license, sell, rent, lease, transfer, assign, distribute, display, disclose, or otherwise commercially exploit,\n    or otherwise make the Services and/or Documentation available to any third party\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Ireland\n  text: shall be governed by and construed in accordance with the laws of Ireland.\nliability_cap:\n  text: null\ntermination_notice:\n  period: reasonable advance notice\n  text: We may terminate this Agreement or close your Evervault Account at any time for any reason by providing\n    you with reasonable advance notice\nchange_notice:\n  period: 30 days\n  text: we will provide you with at least 30 days’ advance notice before revisions become applicable to you\nrate_or_usage_limits_referenced:\n\
  \  text: null\n"
source_yaml_url: https://artifacts.apis.io/evervault/terms/evervault-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- termination_notice
- change_notice
summary_line: 12 quoted statements, read from Evervault's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data
- Security
- Encryption
- Payments
- PCI Compliance
- Tokenization
- Cards
- Developer Tools
---
