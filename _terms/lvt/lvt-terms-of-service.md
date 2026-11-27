---
api_specs:
- filename: lvt-cameras-api-openapi.yml
  format: yaml
  label: LVT Cameras API
  slug: lvt-cameras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-cameras-api-openapi.yml
- filename: lvt-events-api-openapi.yml
  format: yaml
  label: LVT Events API
  slug: lvt-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-events-api-openapi.yml
- filename: lvt-liveunits-api-openapi.yml
  format: yaml
  label: LVT Live Units API
  slug: lvt-liveunits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-liveunits-api-openapi.yml
- filename: lvt-locations-api-openapi.yml
  format: yaml
  label: LVT Locations API
  slug: lvt-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-locations-api-openapi.yml
- filename: lvt-media-api-openapi.yml
  format: yaml
  label: LVT Media API
  slug: lvt-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-media-api-openapi.yml
- filename: lvt-streams-api-openapi.yml
  format: yaml
  label: LVT Streams API
  slug: lvt-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-streams-api-openapi.yml
- filename: lvt-talkdown-api-openapi.yml
  format: yaml
  label: LVT Talkdown API
  slug: lvt-talkdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-talkdown-api-openapi.yml
- filename: lvt-webhooks-api-openapi.yml
  format: yaml
  label: LVT Webhooks API
  slug: lvt-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-webhooks-api-openapi.yml
- filename: lvt-public-keys-api-openapi.yml
  format: yaml
  label: LVT Public Keys API
  slug: lvt-public-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-public-keys-api-openapi.yml
claim_count: 10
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
    period: one business day
    text: LVT will notify Customer of any such revisions in the Platform. The revised version will be effective one business day after it is posted.
  effective_date: 'Last Revised: August 8, 2026'
  governing_law:
    jurisdiction: Delaware
    text: This Agreement will be interpreted, construed, and enforced in all respects in accordance with the local laws of the State of Delaware
  liability_cap:
    text: the total amount paid by Customer to LVT under the Order with respect to which the liability arose during the 12 months immediately preceding the event giving rise to the claim
  permitted_use:
  - summary: Use of System with Hardware
    text: Customer and its Users may access and use the System provided or made available to Customer by LVT under this Agreement strictly in connection with the Hardware within the designated System for which it was provided by LVT to Customer under this Agreement.
  prohibited_use:
  - summary: No sharing, resale or third-party access
    text: share, rent, lease, loan, resell, transfer, license, sublicense, distribute, or otherwise permit third parties
  - summary: No service bureau use
    text: use the System to provide services to third parties (e.g., as a service bureau)
  - summary: No benchmarking or competing products
    text: use the System for any benchmarking activity or in connection with the development of a competitive product or service
  rate_or_usage_limits_referenced:
    text: Customer will comply with any volume or other usage-based restrictions described in each applicable Order, Addendum, or Documentation.
  redistribution:
    stance: prohibited
    text: share, rent, lease, loan, resell, transfer, license, sublicense, distribute, or otherwise permit third parties
  termination_notice:
    period: 30 days
    text: Either Party may terminate this Agreement for convenience upon at least 30 days’ prior written Notice to the other Party at any time that no Order is in effect.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: LVT
provenance_date: '2026-11-10'
provider_name: LVT
provider_slug: lvt
slug: lvt-terms-of-service
source_date: '2026-11-10'
source_filename: lvt-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.lvt.com/legal/msa
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: LVT\naid: lvt\nurl: https://www.lvt.com/legal/msa\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: 'Last Revised: August 8, 2026'\npermitted_use:\n- summary: Use of System with Hardware\n  text: Customer and its Users may access and use the System provided or made available to Customer by LVT under\n    this Agreement strictly in connection with the Hardware within the designated System for which it was provided\n    by LVT to Customer under this Agreement.\nprohibited_use:\n- summary: No sharing, resale or third-party access\n  text: share, rent, lease, loan, resell, transfer, license, sublicense,\
  \ distribute, or otherwise permit third parties\n- summary: No service bureau use\n  text: use the System to provide services to third parties (e.g., as a service bureau)\n- summary: No benchmarking or competing products\n  text: use the System for any benchmarking activity or in connection with the development of a competitive product\n    or service\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: share, rent, lease, loan, resell, transfer, license, sublicense, distribute, or otherwise permit third parties\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Delaware\n  text: This Agreement will be interpreted, construed, and enforced in all respects in accordance with the local\n    laws of the State of Delaware\nliability_cap:\n  text: the total amount paid by Customer to LVT under the Order with respect to which the liability arose during\n    the 12 months immediately preceding the event giving\
  \ rise to the claim\ntermination_notice:\n  period: 30 days\n  text: Either Party may terminate this Agreement for convenience upon at least 30 days’ prior written Notice to\n    the other Party at any time that no Order is in effect.\nchange_notice:\n  period: one business day\n  text: LVT will notify Customer of any such revisions in the Platform. The revised version will be effective one\n    business day after it is posted.\nrate_or_usage_limits_referenced:\n  text: Customer will comply with any volume or other usage-based restrictions described in each applicable Order,\n    Addendum, or Documentation.\n"
source_yaml_url: https://artifacts.apis.io/lvt/terms/lvt-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 10 quoted statements, read from LVT's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Physical Security
- Video Surveillance
- Camera
- Video Streaming
- WebRTC
- RTSP
- ONVIF
- IoT
- Alerts
- Webhook
- Public Safety
- Retail
- Critical Infrastructure
---
