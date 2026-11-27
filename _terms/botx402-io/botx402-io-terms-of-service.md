---
api_specs:
- filename: botx402-io-agent-api-openapi.yml
  format: yaml
  label: BotX402 Agent API
  slug: botx402-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botx402-io/openapi/botx402-io-agent-api-openapi.yml
- filename: botx402-io-base-address-balance-api-openapi.yml
  format: yaml
  label: BotX402 Base Address Balance API
  slug: botx402-io-base-address-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botx402-io/openapi/botx402-io-base-address-balance-api-openapi.yml
- filename: botx402-io-well-known-api-openapi.yml
  format: yaml
  label: BotX402 .well Known API
  slug: botx402-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botx402-io/openapi/botx402-io-well-known-api-openapi.yml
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
    period: 14 days
    text: Material changes (refund window, liability cap, etc.) take effect 14 days after we post.
  effective_date: October 1, 2026
  governing_law:
    jurisdiction: Queensland, Australia
    text: These terms are governed by the laws of the State of Queensland, Australia.
  liability_cap:
    text: Our total liability to you for anything connected with a bot run, the website, or these terms — added up across every claim — is capped at the amount you paid us for that run.
  permitted_use:
  - summary: One-shot paid bot runs
    text: each "bot" is a one-shot job — you give it inputs, you pay a fee, you get back a PDF.
  - summary: User owns inputs and PDFs
    text: You own the inputs you give us and the PDFs we generate for you.
  prohibited_use:
  - summary: Fraud, illegal use, infringement
    text: Don't use a bot for anything fraudulent, illegal, or that infringes someone else's rights.
  - summary: Reverse engineering, scraping, impersonation
    text: Don't try to reverse-engineer the bots, scrape our outputs at scale, or impersonate another user.
  rate_or_usage_limits_referenced:
    text: we cap a single caller (a hash of your wallet + user-agent) to $200 USDC per UTC day.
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
name: BotX402
provenance_date: '2026-11-09'
provider_name: BotX402
provider_slug: botx402-io
slug: botx402-io-terms-of-service
source_date: '2026-11-09'
source_filename: botx402-io-terms-of-service.yml
source_heading: Terms of Service
source_page: https://botx402.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: BotX402\naid: botx402-io\nurl: https://botx402.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: October 1, 2026\npermitted_use:\n- summary: One-shot paid bot runs\n  text: each \"bot\" is a one-shot job — you give it inputs, you pay a fee, you get back a PDF.\n- summary: User owns inputs and PDFs\n  text: You own the inputs you give us and the PDFs we generate for you.\nprohibited_use:\n- summary: Fraud, illegal use, infringement\n  text: Don't use a bot for anything fraudulent, illegal, or that infringes someone else's rights.\n- summary: Reverse engineering, scraping, impersonation\n  text: Don't try\
  \ to reverse-engineer the bots, scrape our outputs at scale, or impersonate another user.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Queensland, Australia\n  text: These terms are governed by the laws of the State of Queensland, Australia.\nliability_cap:\n  text: Our total liability to you for anything connected with a bot run, the website, or these terms — added up\n    across every claim — is capped at the amount you paid us for that run.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: 14 days\n  text: Material changes (refund window, liability cap, etc.) take effect 14 days after we post.\nrate_or_usage_limits_referenced:\n  text: we cap a single caller (a hash of your wallet + user-agent) to $200 USDC per UTC day.\n"
source_yaml_url: https://artifacts.apis.io/botx402-io/terms/botx402-io-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 8 quoted statements, read from BotX402's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Pay-per-use
- Bots
- Business
- Automation
- SaaS-alternative
---
