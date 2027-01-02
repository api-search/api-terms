---
api_specs:
- filename: insumermodel-com-agent-commerce-protocols-api-openapi.yml
  format: yaml
  label: insumermodel-com Agent Commerce Protocols API
  slug: insumermodel-com-agent-commerce-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-agent-commerce-protocols-api-openapi.yml
- filename: insumermodel-com-agent-onboarding-api-openapi.yml
  format: yaml
  label: insumermodel-com Agent Onboarding API
  slug: insumermodel-com-agent-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-agent-onboarding-api-openapi.yml
- filename: insumermodel-com-discounts-codes-api-openapi.yml
  format: yaml
  label: insumermodel-com Discounts & Codes API
  slug: insumermodel-com-discounts-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-discounts-codes-api-openapi.yml
- filename: insumermodel-com-discovery-api-openapi.yml
  format: yaml
  label: insumermodel-com Discovery API
  slug: insumermodel-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-discovery-api-openapi.yml
- filename: insumermodel-com-keys-billing-api-openapi.yml
  format: yaml
  label: insumermodel-com Keys & Billing API
  slug: insumermodel-com-keys-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-keys-billing-api-openapi.yml
- filename: insumermodel-com-merchant-setup-api-openapi.yml
  format: yaml
  label: insumermodel-com Merchant Setup API
  slug: insumermodel-com-merchant-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-merchant-setup-api-openapi.yml
- filename: insumermodel-com-platform-api-openapi.yml
  format: yaml
  label: insumermodel-com Platform API
  slug: insumermodel-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-platform-api-openapi.yml
- filename: insumermodel-com-point-of-sale-api-openapi.yml
  format: yaml
  label: insumermodel-com Point of Sale API
  slug: insumermodel-com-point-of-sale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-point-of-sale-api-openapi.yml
- filename: insumermodel-com-trust-fact-profiles-api-openapi.yml
  format: yaml
  label: insumermodel-com Trust Fact Profiles API
  slug: insumermodel-com-trust-fact-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-trust-fact-profiles-api-openapi.yml
- filename: insumermodel-com-wallet-auth-api-openapi.yml
  format: yaml
  label: insumermodel-com Wallet Auth API
  slug: insumermodel-com-wallet-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insumermodel-com/openapi/insumermodel-com-wallet-auth-api-openapi.yml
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
    period: 30 days
    text: We may adjust subscription pricing with at least 30 days' written notice
  effective_date: 'Last Updated: October 21, 2026'
  governing_law:
    jurisdiction: Delaware, USA
    text: Governed by the laws of the State of Delaware, USA
  liability_cap:
    text: Any amount exceeding $100 USD
  permitted_use:
  - summary: API keys, subscriptions and credits
    text: Developers can create a free API key with an email address, subscribe to a paid tier, or buy credits on-chain.
  - summary: AI agent access
    text: AI agents may access the InsumerAPI either with a valid API key or, on selected endpoints, by per-call payment with no key and no account
  prohibited_use:
  - summary: Unlawful purpose
    text: Use the Platform for any unlawful purpose or in violation of any laws
  - summary: Reselling API access
    text: Not resell API access to third parties
  - summary: Unpermitted automated access
    text: Use automated systems to access the Platform without permission, except through the InsumerAPI with a valid API key or by per-call payment on endpoints that accept it
  - summary: Money laundering
    text: Use the Platform to launder money or finance illegal activities
  rate_or_usage_limits_referenced:
    text: Each tier has daily request limits. When you exceed your limit, the API returns a 429 response.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: We may suspend or terminate your access to the Platform at any time, with or without cause, and with or without notice.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: insumermodel-com
provenance_date: '2026-11-09'
provider_name: InsumerAPI
provider_slug: insumermodel-com
slug: insumermodel-com-terms-of-service
source_date: '2026-11-09'
source_filename: insumermodel-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://insumermodel.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: insumermodel-com\naid: insumermodel-com\nurl: https://insumermodel.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last Updated: October 21, 2026'\npermitted_use:\n- summary: API keys, subscriptions and credits\n  text: Developers can create a free API key with an email address, subscribe to a paid tier, or buy credits on-chain.\n- summary: AI agent access\n  text: AI agents may access the InsumerAPI either with a valid API key or, on selected endpoints, by per-call payment\n    with no key and no account\nprohibited_use:\n- summary: Unlawful purpose\n  text: Use the Platform for any unlawful\
  \ purpose or in violation of any laws\n- summary: Reselling API access\n  text: Not resell API access to third parties\n- summary: Unpermitted automated access\n  text: Use automated systems to access the Platform without permission, except through the InsumerAPI with a valid\n    API key or by per-call payment on endpoints that accept it\n- summary: Money laundering\n  text: Use the Platform to launder money or finance illegal activities\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Delaware, USA\n  text: Governed by the laws of the State of Delaware, USA\nliability_cap:\n  text: Any amount exceeding $100 USD\ntermination_notice:\n  period: null\n  text: We may suspend or terminate your access to the Platform at any time, with or without cause, and with or\n    without notice.\nchange_notice:\n  period: 30 days\n  text: We may adjust subscription\
  \ pricing with at least 30 days' written notice\nrate_or_usage_limits_referenced:\n  text: Each tier has daily request limits. When you exceed your limit, the API returns a 429 response.\n"
source_yaml_url: https://artifacts.apis.io/insumermodel-com/terms/insumermodel-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from insumermodel-com's own page on 2026-11-09.
synthetic: false
tags:
- Wallet Auth
- Blockchain
- AI Agents
- Condition-Based Access
- Cryptocurrency
- Developer Tools
- x402
---
