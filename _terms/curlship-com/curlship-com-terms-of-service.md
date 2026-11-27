---
api_specs:
- filename: curlship-com-badge-api-openapi.yml
  format: yaml
  label: CurlShip Badge API
  slug: curlship-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curlship-com/openapi/curlship-com-badge-api-openapi.yml
- filename: curlship-com-billing-api-openapi.yml
  format: yaml
  label: CurlShip Billing API
  slug: curlship-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curlship-com/openapi/curlship-com-billing-api-openapi.yml
- filename: curlship-com-edits-api-openapi.yml
  format: yaml
  label: CurlShip Edits API
  slug: curlship-com-edits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curlship-com/openapi/curlship-com-edits-api-openapi.yml
- filename: curlship-com-listings-api-openapi.yml
  format: yaml
  label: CurlShip Listings API
  slug: curlship-com-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curlship-com/openapi/curlship-com-listings-api-openapi.yml
- filename: curlship-com-stats-api-openapi.yml
  format: yaml
  label: CurlShip Stats API
  slug: curlship-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curlship-com/openapi/curlship-com-stats-api-openapi.yml
- filename: curlship-com-x402-api-openapi.yml
  format: yaml
  label: CurlShip X402 API
  slug: curlship-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curlship-com/openapi/curlship-com-x402-api-openapi.yml
claim_count: 8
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
    text: Material changes will be reflected here; there is no separate notification channel.
  effective_date: '2026-10-09'
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: Our total liability for any claim relating to CurlShip is limited to the amount you paid us for the listing in the twelve months before the claim.
  permitted_use:
  - summary: Submit real product listings
    text: Submit a real product or project URL.
  - summary: Adult products allowed with disclosure
    text: An adult product may be listed, including on the free tier, when its domain is not on that blocklist and the content is legal. Say that it is for adults in your own page description.
  - summary: Change listing URL via API
    text: You can change your listing's URL yourself with POST /api/edit-request
  prohibited_use:
  - summary: Rejected listing types
    text: Link aggregators and social profiles (e.g. linktr.ee, bio.link, x.com, linkedin.com, medium.com, and similar).
  - summary: Spam or illegal content
    text: Spam, illegal content, or anything that is not a genuine product listing.
  - summary: Private or reserved addresses
    text: URLs pointing at private or reserved addresses (SSRF protection).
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
name: CurlShip
provenance_date: '2026-11-09'
provider_name: CurlShip
provider_slug: curlship-com
slug: curlship-com-terms-of-service
source_date: '2026-11-09'
source_filename: curlship-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://curlship.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: CurlShip\naid: curlship-com\nurl: https://curlship.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: '2026-10-09'\npermitted_use:\n- summary: Submit real product listings\n  text: Submit a real product or project URL.\n- summary: Adult products allowed with disclosure\n  text: An adult product may be listed, including on the free tier, when its domain is not on that blocklist and\n    the content is legal. Say that it is for adults in your own page description.\n- summary: Change listing URL via API\n  text: You can change your listing's URL yourself with POST /api/edit-request\nprohibited_use:\n- summary:\
  \ Rejected listing types\n  text: Link aggregators and social profiles (e.g. linktr.ee, bio.link, x.com, linkedin.com, medium.com, and similar).\n- summary: Spam or illegal content\n  text: Spam, illegal content, or anything that is not a genuine product listing.\n- summary: Private or reserved addresses\n  text: URLs pointing at private or reserved addresses (SSRF protection).\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: Our total liability for any claim relating to CurlShip is limited to the amount you paid us for the listing\n    in the twelve months before the claim.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: Material changes will be reflected here; there is no separate notification channel.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/curlship-com/terms/curlship-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- liability_cap
- change_notice
summary_line: 8 quoted statements, read from CurlShip's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Directory
- Product Listings
- Developer Tools
- MCP
- AI Agents
- REST API
- Launch Platform
---
