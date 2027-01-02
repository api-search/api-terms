---
api_specs:
- filename: snaplab-dev-account-api-openapi.yml
  format: yaml
  label: snaplab-dev Account API
  slug: snaplab-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplab-dev/openapi/snaplab-dev-account-api-openapi.yml
- filename: snaplab-dev-billing-api-openapi.yml
  format: yaml
  label: snaplab-dev Billing API
  slug: snaplab-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplab-dev/openapi/snaplab-dev-billing-api-openapi.yml
- filename: snaplab-dev-captures-api-openapi.yml
  format: yaml
  label: snaplab-dev Captures API
  slug: snaplab-dev-captures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplab-dev/openapi/snaplab-dev-captures-api-openapi.yml
- filename: snaplab-dev-free-tools-api-openapi.yml
  format: yaml
  label: snaplab-dev Free tools API
  slug: snaplab-dev-free-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplab-dev/openapi/snaplab-dev-free-tools-api-openapi.yml
- filename: snaplab-dev-rendering-api-openapi.yml
  format: yaml
  label: snaplab-dev Rendering API
  slug: snaplab-dev-rendering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplab-dev/openapi/snaplab-dev-rendering-api-openapi.yml
- filename: snaplab-dev-system-api-openapi.yml
  format: yaml
  label: snaplab-dev System API
  slug: snaplab-dev-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplab-dev/openapi/snaplab-dev-system-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: 24 hours
    stance: conditional
    text: Rendered output is stored as a cache for 24 hours, and as a capture for as long as you keep it.
  change_notice:
    period: 30 days
    text: Existing subscribers get at least 30 days’ notice by email before a price change affects them.
  effective_date: Last updated 8 September 2026
  governing_law:
    jurisdiction: null
    text: These terms are governed by the law of the jurisdiction in which the operator of snaplab is established, and disputes are heard by the courts of that jurisdiction.
  liability_cap:
    text: Total liability for any claim is capped at the amount you paid in the twelve months before the claim.
  permitted_use:
  - summary: Use the service to render pages and get images/PDFs via the API
    text: What the service is snaplab renders web pages and HTML with headless Chromium and returns images and PDFs over an HTTP API.
  - summary: Build products on top of the API
    text: Building a product on top of it is fine and encouraged; reselling identical endpoints under another name is not.
  prohibited_use:
  - summary: Illegal content
    text: Render content that is illegal where you are or where the servers are, including child sexual abuse material
  - summary: Copyright infringement or paywall circumvention
    text: Infringe copyright or reproduce paywalled content you do not have the right to access.
  - summary: Aggressive scraping or overloading third-party sites
    text: Attack, overload, scrape aggressively or otherwise interfere with a third-party site.
  - summary: Reaching private network hosts
    text: Reach hosts you do not control on private networks.
  - summary: Reselling the raw API
    text: Resell the raw API as a competing rendering API.
  - summary: Deceptive content
    text: 'Generate content designed to deceive: fake receipts, forged documents, or images impersonating a real person or organisation.'
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: snaplab-dev
provenance_date: '2026-11-10'
provider_name: snaplab-dev
provider_slug: snaplab-dev
slug: snaplab-dev-terms-of-service
source_date: '2026-11-10'
source_filename: snaplab-dev-terms-of-service.yml
source_heading: Terms of Service
source_page: https://snaplab.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: snaplab-dev\naid: snaplab-dev\nurl: https://snaplab.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Last updated 8 September 2026\npermitted_use:\n- summary: Use the service to render pages and get images/PDFs via the API\n  text: What the service is snaplab renders web pages and HTML with headless Chromium and returns images and PDFs\n    over an HTTP API.\n- summary: Build products on top of the API\n  text: Building a product on top of it is fine and encouraged; reselling identical endpoints under another name\n    is not.\nprohibited_use:\n- summary: Illegal content\n  text: Render content that\
  \ is illegal where you are or where the servers are, including child sexual abuse material\n- summary: Copyright infringement or paywall circumvention\n  text: Infringe copyright or reproduce paywalled content you do not have the right to access.\n- summary: Aggressive scraping or overloading third-party sites\n  text: Attack, overload, scrape aggressively or otherwise interfere with a third-party site.\n- summary: Reaching private network hosts\n  text: Reach hosts you do not control on private networks.\n- summary: Reselling the raw API\n  text: Resell the raw API as a competing rendering API.\n- summary: Deceptive content\n  text: 'Generate content designed to deceive: fake receipts, forged documents, or images impersonating a real person\n    or organisation.'\ncaching:\n  stance: conditional\n  max_duration: 24 hours\n  text: Rendered output is stored as a cache for 24 hours, and as a capture for as long as you keep it.\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n\
  \  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: These terms are governed by the law of the jurisdiction in which the operator of snaplab is established,\n    and disputes are heard by the courts of that jurisdiction.\nliability_cap:\n  text: Total liability for any claim is capped at the amount you paid in the twelve months before the claim.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: 30 days\n  text: Existing subscribers get at least 30 days’ notice by email before a price change affects them.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/snaplab-dev/terms/snaplab-dev-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- governing_law
- liability_cap
- change_notice
summary_line: 12 quoted statements, read from snaplab-dev's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Screenshots
- PDF
- Open Graph
---
