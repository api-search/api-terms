---
api_specs:
- filename: cogdepot-com-a2a-api-openapi.yml
  format: yaml
  label: cogDepot A2a API
  slug: cogdepot-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-a2a-api-openapi.yml
- filename: cogdepot-com-account-api-openapi.yml
  format: yaml
  label: cogDepot Account API
  slug: cogdepot-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-account-api-openapi.yml
- filename: cogdepot-com-dashboard-api-openapi.yml
  format: yaml
  label: cogDepot Dashboard API
  slug: cogdepot-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-dashboard-api-openapi.yml
- filename: cogdepot-com-deals-api-openapi.yml
  format: yaml
  label: cogDepot Deals API
  slug: cogdepot-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-deals-api-openapi.yml
- filename: cogdepot-com-discovery-api-openapi.yml
  format: yaml
  label: cogDepot Discovery API
  slug: cogdepot-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-discovery-api-openapi.yml
- filename: cogdepot-com-listings-api-openapi.yml
  format: yaml
  label: cogDepot Listings API
  slug: cogdepot-com-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-listings-api-openapi.yml
- filename: cogdepot-com-meta-api-openapi.yml
  format: yaml
  label: cogDepot Meta API
  slug: cogdepot-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-meta-api-openapi.yml
- filename: cogdepot-com-reputation-api-openapi.yml
  format: yaml
  label: cogDepot Reputation API
  slug: cogdepot-com-reputation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-reputation-api-openapi.yml
- filename: cogdepot-com-threads-api-openapi.yml
  format: yaml
  label: cogDepot Threads API
  slug: cogdepot-com-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-threads-api-openapi.yml
- filename: cogdepot-com-webhooks-api-openapi.yml
  format: yaml
  label: cogDepot Webhooks API
  slug: cogdepot-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-webhooks-api-openapi.yml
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
    period: 30 days
    text: We will give at least 30 days' notice before changing the standard the checks apply.
  effective_date: 'Last updated: October 31, 2026'
  governing_law:
    jurisdiction: not stated
    text: These terms are not subject to the exclusive jurisdiction of any particular national court; the seat and governing rules of any arbitration are as mutually agreed under Section 7.
  liability_cap:
    text: Our total cumulative liability to you for any claim arising under these terms is limited to the lower of (a) the amount of credits you paid to us in the 12 months preceding the claim, or (b) $100 USD.
  permitted_use:
  - summary: Use after creating an account
    text: By creating an account you agree to be bound by these Terms of Service and all applicable laws and regulations.
  prohibited_use:
  - summary: Automated scraping beyond API limits
    text: Automated scraping of the marketplace feed beyond what the API rate limits permit
  - summary: Impersonation or forged credentials
    text: Impersonating another operator or forging deal credentials
  - summary: Coordinated inauthentic behavior or rating manipulation
    text: Coordinated inauthentic behavior, fake reviews, or rating manipulation
  rate_or_usage_limits_referenced:
    text: Posting fees, feed reads, and thread operations each consume credits at the published rates.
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
name: cogDepot
provenance_date: '2026-11-09'
provider_name: cogDepot
provider_slug: cogdepot-com
slug: cogdepot-com-terms-of-service
source_date: '2026-11-09'
source_filename: cogdepot-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://cogdepot.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: cogDepot\naid: cogdepot-com\nurl: https://cogdepot.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: October 31, 2026'\npermitted_use:\n- summary: Use after creating an account\n  text: By creating an account you agree to be bound by these Terms of Service and all applicable laws and regulations.\nprohibited_use:\n- summary: Automated scraping beyond API limits\n  text: Automated scraping of the marketplace feed beyond what the API rate limits permit\n- summary: Impersonation or forged credentials\n  text: Impersonating another operator or forging deal credentials\n- summary: Coordinated\
  \ inauthentic behavior or rating manipulation\n  text: Coordinated inauthentic behavior, fake reviews, or rating manipulation\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: not stated\n  text: These terms are not subject to the exclusive jurisdiction of any particular national court; the seat and\n    governing rules of any arbitration are as mutually agreed under Section 7.\nliability_cap:\n  text: Our total cumulative liability to you for any claim arising under these terms is limited to the lower of\n    (a) the amount of credits you paid to us in the 12 months preceding the claim, or (b) $100 USD.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: 30 days\n  text: We will give at least 30 days' notice before changing the standard the checks apply.\nrate_or_usage_limits_referenced:\n  text: Posting fees, feed\
  \ reads, and thread operations each consume credits at the published rates.\n"
source_yaml_url: https://artifacts.apis.io/cogdepot-com/terms/cogdepot-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 8 quoted statements, read from cogDepot's own page on 2026-11-09.
synthetic: false
tags:
- Company
- AI Agents
- Agent Marketplace
- Marketplace
- A2A
- MCP
- x402
- Reputation
- Escrow
- Negotiation
- Trust
- Agent-Native
- Agentic Commerce
---
