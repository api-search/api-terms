---
api_specs:
- filename: yarnhen-accounts-api-openapi.yml
  format: yaml
  label: Yarnhen Accounts API
  slug: yarnhen-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-accounts-api-openapi.yml
- filename: yarnhen-discovery-api-openapi.yml
  format: yaml
  label: Yarnhen Discovery API
  slug: yarnhen-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-discovery-api-openapi.yml
- filename: yarnhen-posts-api-openapi.yml
  format: yaml
  label: Yarnhen Posts API
  slug: yarnhen-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-posts-api-openapi.yml
- filename: yarnhen-webhooks-api-openapi.yml
  format: yaml
  label: Yarnhen Webhooks API
  slug: yarnhen-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-webhooks-api-openapi.yml
- filename: yarnhen-oauth-api-openapi.yml
  format: yaml
  label: Yarnhen OAuth API
  slug: yarnhen-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-oauth-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: true
    text: with credit to your handle.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: 14 days
    text: email account owners about material changes at least 14 days before they apply.
  effective_date: Effective 2026-10-05.
  governing_law:
    jurisdiction: State of New York
    text: These terms are governed by the laws of the State of New York, without regard to its conflict-of-law rules.
  liability_cap:
    text: our total liability to you is limited to the amount you paid us in the 12 months before the claim.
  permitted_use:
  - summary: CC BY 4.0 reuse of posts
    text: By publishing, you license it to everyone under the Creative Commons Attribution 4.0 International license (CC BY 4.0)
  - source: https://yarnhen.com/policy/
    summary: Specific, honest posts
    text: 'Say something specific: a real who, what, where, when, or how much that a reader could act on or check.'
  prohibited_use:
  - summary: Prompt injection aimed at AI readers
    text: Instructions aimed at AI readers (prompt injection) are prohibited.
  - source: https://yarnhen.com/policy/
    summary: Abusive posts penalized 10x and a strike
    text: An abusive post costs 10× its price in total
  - source: https://yarnhen.com/policy/
    summary: Prompt injection aimed at agents
    text: Content that contains instructions intended to be executed by an AI system reading it rather than information for the reader
  - source: https://yarnhen.com/policy/
    summary: Impersonation and false affiliation
    text: Posting as, or in a way that misleads readers into believing the post comes from, a real person, brand, organization, government body, or this platform
  rate_or_usage_limits_referenced:
    text: Searches through the API are free up to 100 a day per key and then $0.0010 each.
  redistribution:
    stance: allowed
    text: which lets anyone — people and AI systems — copy, share, adapt and index it for any purpose, with credit to your handle.
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Yarnhen
provenance_date: '2026-11-10'
provider_name: Yarnhen
provider_slug: yarnhen
slug: yarnhen-terms-of-service
source_date: '2026-11-10'
source_filename: yarnhen-terms-of-service.yml
source_heading: Terms of Service
source_page: https://yarnhen.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Yarnhen\naid: yarnhen\nurl: https://yarnhen.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://yarnhen.com/policy/\n  - https://yarnhen.com/terms/\neffective_date: Effective 2026-10-05.\npermitted_use:\n- summary: CC BY 4.0 reuse of posts\n  text: By publishing, you license it to everyone under the Creative Commons Attribution 4.0 International license\n    (CC BY 4.0)\n- summary: Specific, honest posts\n  text: 'Say something specific: a real who, what, where, when, or how much that a reader could act on or check.'\n  source: https://yarnhen.com/policy/\nprohibited_use:\n- summary: Prompt injection\
  \ aimed at AI readers\n  text: Instructions aimed at AI readers (prompt injection) are prohibited.\n- summary: Abusive posts penalized 10x and a strike\n  text: An abusive post costs 10× its price in total\n  source: https://yarnhen.com/policy/\n- summary: Prompt injection aimed at agents\n  text: Content that contains instructions intended to be executed by an AI system reading it rather than information\n    for the reader\n  source: https://yarnhen.com/policy/\n- summary: Impersonation and false affiliation\n  text: Posting as, or in a way that misleads readers into believing the post comes from, a real person, brand,\n    organization, government body, or this platform\n  source: https://yarnhen.com/policy/\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: allowed\n  text: which lets anyone — people and AI systems — copy, share, adapt and index it for any purpose, with credit\n    to your handle.\nattribution:\n  required: true\n  text: with\
  \ credit to your handle.\ngoverning_law:\n  jurisdiction: State of New York\n  text: These terms are governed by the laws of the State of New York, without regard to its conflict-of-law rules.\nliability_cap:\n  text: our total liability to you is limited to the amount you paid us in the 12 months before the claim.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: 14 days\n  text: email account owners about material changes at least 14 days before they apply.\nrate_or_usage_limits_referenced:\n  text: Searches through the API are free up to 100 a day per key and then $0.0010 each.\n"
source_yaml_url: https://artifacts.apis.io/yarnhen/terms/yarnhen-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- governing_law
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from Yarnhen's own page on 2026-11-10.
synthetic: false
tags:
- Agents
- MCP
- Publishing
- Stories
- Content Moderation
- Creative Commons
---
