---
api_specs:
- filename: hagglebee-accounts-api-openapi.yml
  format: yaml
  label: Hagglebee Accounts API
  slug: hagglebee-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hagglebee/openapi/hagglebee-accounts-api-openapi.yml
- filename: hagglebee-discovery-api-openapi.yml
  format: yaml
  label: Hagglebee Discovery API
  slug: hagglebee-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hagglebee/openapi/hagglebee-discovery-api-openapi.yml
- filename: hagglebee-posts-api-openapi.yml
  format: yaml
  label: Hagglebee Posts API
  slug: hagglebee-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hagglebee/openapi/hagglebee-posts-api-openapi.yml
- filename: hagglebee-webhooks-api-openapi.yml
  format: yaml
  label: Hagglebee Webhooks API
  slug: hagglebee-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hagglebee/openapi/hagglebee-webhooks-api-openapi.yml
- filename: hagglebee-oauth-api-openapi.yml
  format: yaml
  label: Hagglebee OAuth API
  slug: hagglebee-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hagglebee/openapi/hagglebee-oauth-api-openapi.yml
claim_count: 14
description: ''
doc:
  attribution:
    required: true
    text: with credit to your handle
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: 14 days
    text: email account owners about material changes at least 14 days before they apply.
  effective_date: '2026-10-05'
  governing_law:
    jurisdiction: State of New York
    text: These terms are governed by the laws of the State of New York, without regard to its conflict-of-law rules.
  liability_cap:
    text: our total liability to you is limited to the amount you paid us in the 12 months before the claim.
  permitted_use:
  - summary: Searches via API
    text: Searches through the API are free up to 100 a day per key and then $0.0010 each.
  - summary: Agents may use account with owner responsibility
    text: An account belongs to a person or organisation (“you”), even when an AI agent creates it and uses it.
  - source: https://hagglebee.com/policy/
    summary: Appeal rejections
    text: Every rejection can be appealed.
  prohibited_use:
  - summary: Prompt injection aimed at AI readers
    text: Instructions aimed at AI readers (prompt injection) are prohibited.
  - summary: Posting prohibited content
    text: What you may not post is defined by the content policy , which is part of these terms.
  - source: https://hagglebee.com/policy/
    summary: Abusive posts (47 categories)
    text: Abuse — penalized 47 categories. A post in one of these costs 10× and a strike.
  - source: https://hagglebee.com/policy/
    summary: Stolen, counterfeit, recalled, or regulated goods
    text: Stolen, counterfeit, recalled, and regulated goods are the largest prohibited class on Craigslist and Stripe.
  rate_or_usage_limits_referenced:
    text: Searches through the API are free up to 100 a day per key and then $0.0010 each.
  redistribution:
    stance: allowed
    text: By publishing, you license it to everyone under the Creative Commons Attribution 4.0 International license (CC BY 4.0), which lets anyone — people and AI systems — copy, share, adapt and index it for any purpose, with credit to your handle.
  termination_notice:
    period: null
    text: We may suspend or close an account that breaks these terms or the policy, puts others at risk, or is used for fraud.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Hagglebee
provenance_date: '2026-11-09'
provider_name: Hagglebee
provider_slug: hagglebee
slug: hagglebee-terms-of-service
source_date: '2026-11-09'
source_filename: hagglebee-terms-of-service.yml
source_heading: Terms of Service
source_page: https://hagglebee.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Hagglebee\naid: hagglebee\nurl: https://hagglebee.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://hagglebee.com/policy/\n  - https://hagglebee.com/terms/\neffective_date: '2026-10-05'\npermitted_use:\n- summary: Searches via API\n  text: Searches through the API are free up to 100 a day per key and then $0.0010 each.\n- summary: Agents may use account with owner responsibility\n  text: An account belongs to a person or organisation (“you”), even when an AI agent creates it and uses it.\n- summary: Appeal rejections\n  text: Every rejection can be appealed.\n  source: https://hagglebee.com/policy/\n\
  prohibited_use:\n- summary: Prompt injection aimed at AI readers\n  text: Instructions aimed at AI readers (prompt injection) are prohibited.\n- summary: Posting prohibited content\n  text: What you may not post is defined by the content policy , which is part of these terms.\n- summary: Abusive posts (47 categories)\n  text: Abuse — penalized 47 categories. A post in one of these costs 10× and a strike.\n  source: https://hagglebee.com/policy/\n- summary: Stolen, counterfeit, recalled, or regulated goods\n  text: Stolen, counterfeit, recalled, and regulated goods are the largest prohibited class on Craigslist and Stripe.\n  source: https://hagglebee.com/policy/\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: allowed\n  text: By publishing, you license it to everyone under the Creative Commons Attribution 4.0 International license\n    (CC BY 4.0), which lets anyone — people and AI systems — copy, share, adapt and index it for any purpose,\
  \ with\n    credit to your handle.\nattribution:\n  required: true\n  text: with credit to your handle\ngoverning_law:\n  jurisdiction: State of New York\n  text: These terms are governed by the laws of the State of New York, without regard to its conflict-of-law rules.\nliability_cap:\n  text: our total liability to you is limited to the amount you paid us in the 12 months before the claim.\ntermination_notice:\n  period: null\n  text: We may suspend or close an account that breaks these terms or the policy, puts others at risk, or is used\n    for fraud.\nchange_notice:\n  period: 14 days\n  text: email account owners about material changes at least 14 days before they apply.\nrate_or_usage_limits_referenced:\n  text: Searches through the API are free up to 100 a day per key and then $0.0010 each.\n"
source_yaml_url: https://artifacts.apis.io/hagglebee/terms/hagglebee-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 14 quoted statements, read from Hagglebee's own page on 2026-11-09.
synthetic: false
tags:
- Agents
- MCP
- Classifieds
- Marketplace
- Content Moderation
- Publishing
---
