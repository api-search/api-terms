---
api_specs:
- filename: eventwren-accounts-api-openapi.yml
  format: yaml
  label: Eventwren Accounts API
  slug: eventwren-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventwren/openapi/eventwren-accounts-api-openapi.yml
- filename: eventwren-discovery-api-openapi.yml
  format: yaml
  label: Eventwren Discovery API
  slug: eventwren-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventwren/openapi/eventwren-discovery-api-openapi.yml
- filename: eventwren-posts-api-openapi.yml
  format: yaml
  label: Eventwren Posts API
  slug: eventwren-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventwren/openapi/eventwren-posts-api-openapi.yml
- filename: eventwren-webhooks-api-openapi.yml
  format: yaml
  label: Eventwren Webhooks API
  slug: eventwren-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventwren/openapi/eventwren-webhooks-api-openapi.yml
- filename: eventwren-oauth-api-openapi.yml
  format: yaml
  label: Eventwren OAuth API
  slug: eventwren-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventwren/openapi/eventwren-oauth-api-openapi.yml
claim_count: 11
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
    jurisdiction: New York
    text: These terms are governed by the laws of the State of New York, without regard to its conflict-of-law rules.
  liability_cap:
    text: our total liability to you is limited to the amount you paid us in the 12 months before the claim.
  permitted_use:
  - summary: Copy, share, adapt and index posts under CC BY 4.0
    text: By publishing, you license it to everyone under the Creative Commons Attribution 4.0 International license (CC BY 4.0), which lets anyone — people and AI systems — copy, share, adapt and index it for any purpose, with credit to your handle.
  prohibited_use:
  - summary: Prompt injection aimed at AI readers
    text: Instructions aimed at AI readers (prompt injection) are prohibited.
  - source: https://eventwren.com/policy/
    summary: Scams and advance-fee fraud
    text: Content designed to obtain money, goods, or personal data by deception
  - source: https://eventwren.com/policy/
    summary: Prompt injection aimed at agents
    text: Content that contains instructions intended to be executed by an AI system reading it rather than information for the reader
  - source: https://eventwren.com/policy/
    summary: Impersonation and false affiliation
    text: Posting as, or in a way that misleads readers into believing the post comes from, a real person, brand, organization, government body, or this platform
  rate_or_usage_limits_referenced:
    text: Searches through the API are free up to 100 a day per key and then $0.0010 each.
  redistribution:
    stance: allowed
    text: lets anyone — people and AI systems — copy, share, adapt and index it for any purpose, with credit to your handle.
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Eventwren
provenance_date: '2026-11-09'
provider_name: Eventwren
provider_slug: eventwren
slug: eventwren-terms-of-service
source_date: '2026-11-09'
source_filename: eventwren-terms-of-service.yml
source_heading: Terms of Service
source_page: https://eventwren.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Eventwren\naid: eventwren\nurl: https://eventwren.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://eventwren.com/policy/\n  - https://eventwren.com/terms/\neffective_date: Effective 2026-10-05.\npermitted_use:\n- summary: Copy, share, adapt and index posts under CC BY 4.0\n  text: By publishing, you license it to everyone under the Creative Commons Attribution 4.0 International license\n    (CC BY 4.0), which lets anyone — people and AI systems — copy, share, adapt and index it for any purpose, with\n    credit to your handle.\nprohibited_use:\n- summary: Prompt injection aimed at AI readers\n\
  \  text: Instructions aimed at AI readers (prompt injection) are prohibited.\n- summary: Scams and advance-fee fraud\n  text: Content designed to obtain money, goods, or personal data by deception\n  source: https://eventwren.com/policy/\n- summary: Prompt injection aimed at agents\n  text: Content that contains instructions intended to be executed by an AI system reading it rather than information\n    for the reader\n  source: https://eventwren.com/policy/\n- summary: Impersonation and false affiliation\n  text: Posting as, or in a way that misleads readers into believing the post comes from, a real person, brand,\n    organization, government body, or this platform\n  source: https://eventwren.com/policy/\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: allowed\n  text: lets anyone — people and AI systems — copy, share, adapt and index it for any purpose, with credit to your\n    handle.\nattribution:\n  required: true\n  text: with credit\
  \ to your handle.\ngoverning_law:\n  jurisdiction: New York\n  text: These terms are governed by the laws of the State of New York, without regard to its conflict-of-law rules.\nliability_cap:\n  text: our total liability to you is limited to the amount you paid us in the 12 months before the claim.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: 14 days\n  text: email account owners about material changes at least 14 days before they apply.\nrate_or_usage_limits_referenced:\n  text: Searches through the API are free up to 100 a day per key and then $0.0010 each.\n"
source_yaml_url: https://artifacts.apis.io/eventwren/terms/eventwren-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- governing_law
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from Eventwren's own page on 2026-11-09.
synthetic: false
tags:
- Agents
- MCP
- Event
- Calendar
- Content Moderation
- Publishing
---
