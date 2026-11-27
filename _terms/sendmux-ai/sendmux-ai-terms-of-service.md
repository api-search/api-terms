---
api_specs:
- filename: sendmux-ai-billing-api-openapi.yml
  format: yaml
  label: sendmux-ai Billing API
  slug: sendmux-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmux-ai/openapi/sendmux-ai-billing-api-openapi.yml
- filename: sendmux-ai-connection-api-openapi.yml
  format: yaml
  label: sendmux-ai Connection API
  slug: sendmux-ai-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmux-ai/openapi/sendmux-ai-connection-api-openapi.yml
- filename: sendmux-ai-domain-filters-api-openapi.yml
  format: yaml
  label: sendmux-ai Domain Filters API
  slug: sendmux-ai-domain-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmux-ai/openapi/sendmux-ai-domain-filters-api-openapi.yml
- filename: sendmux-ai-domains-api-openapi.yml
  format: yaml
  label: sendmux-ai Domains API
  slug: sendmux-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmux-ai/openapi/sendmux-ai-domains-api-openapi.yml
- filename: sendmux-ai-emails-api-openapi.yml
  format: yaml
  label: sendmux-ai Emails API
  slug: sendmux-ai-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmux-ai/openapi/sendmux-ai-emails-api-openapi.yml
- filename: sendmux-ai-inboxes-api-openapi.yml
  format: yaml
  label: sendmux-ai Inboxes API
  slug: sendmux-ai-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmux-ai/openapi/sendmux-ai-inboxes-api-openapi.yml
- filename: sendmux-ai-mailbox-api-api-openapi.yml
  format: yaml
  label: sendmux-ai Mailbox API
  slug: sendmux-ai-mailbox-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmux-ai/openapi/sendmux-ai-mailbox-api-api-openapi.yml
- filename: sendmux-ai-mailbox-filters-api-openapi.yml
  format: yaml
  label: sendmux-ai Mailbox Filters API
  slug: sendmux-ai-mailbox-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmux-ai/openapi/sendmux-ai-mailbox-filters-api-openapi.yml
- filename: sendmux-ai-mailboxes-api-openapi.yml
  format: yaml
  label: sendmux-ai Mailboxes API
  slug: sendmux-ai-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmux-ai/openapi/sendmux-ai-mailboxes-api-openapi.yml
- filename: sendmux-ai-sending-accounts-api-openapi.yml
  format: yaml
  label: sendmux-ai Sending accounts API
  slug: sendmux-ai-sending-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmux-ai/openapi/sendmux-ai-sending-accounts-api-openapi.yml
- filename: sendmux-ai-webhooks-api-openapi.yml
  format: yaml
  label: sendmux-ai Webhooks API
  slug: sendmux-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmux-ai/openapi/sendmux-ai-webhooks-api-openapi.yml
claim_count: 9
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
    text: We will notify you of material changes by email or through the Service at least 30 days before the changes take effect.
  effective_date: April 7, 2026
  governing_law:
    jurisdiction: State of Victoria, Australia
    text: These Terms are governed by the laws of the State of Victoria, Australia.
  liability_cap:
    text: Our total aggregate liability for all claims arising from or relating to these Terms or the Service is limited to the greater of (a) the fees you paid to Qubrics in the 12 months preceding the claim, or (b) AUD $100.
  permitted_use:
  - summary: Route email via own providers and default sending account
    text: You may use the Service to route email through your own provider accounts and through the default sending account we provide.
  - summary: Connect AI agents
    text: If you connect AI agents to the Service, you are responsible for all actions taken by those agents, including emails sent, data accessed, and any resulting consequences.
  prohibited_use:
  - summary: Illegal content, malware, phishing, fraud
    text: You must not route emails through the Service that contain or promote illegal content, malware, phishing, fraud, or any material prohibited under our Acceptable Use Policy.
  - summary: Marketing on default sending account discouraged
    text: marketing, newsletters, or bulk promotional campaigns are discouraged on this shared route.
  rate_or_usage_limits_referenced:
    text: API access is subject to rate limits as documented in our developer documentation.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: You may terminate your account at any time by contacting us at contact@sendmux.ai or through the dashboard.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: sendmux-ai
provenance_date: '2026-11-10'
provider_name: sendmux-ai
provider_slug: sendmux-ai
slug: sendmux-ai-terms-of-service
source_date: '2026-11-10'
source_filename: sendmux-ai-terms-of-service.yml
source_heading: Terms of Service
source_page: https://sendmux.ai/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: sendmux-ai\naid: sendmux-ai\nurl: https://sendmux.ai/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: April 7, 2026\npermitted_use:\n- summary: Route email via own providers and default sending account\n  text: You may use the Service to route email through your own provider accounts and through the default sending\n    account we provide.\n- summary: Connect AI agents\n  text: If you connect AI agents to the Service, you are responsible for all actions taken by those agents, including\n    emails sent, data accessed, and any resulting consequences.\nprohibited_use:\n- summary: Illegal content, malware,\
  \ phishing, fraud\n  text: You must not route emails through the Service that contain or promote illegal content, malware, phishing,\n    fraud, or any material prohibited under our Acceptable Use Policy.\n- summary: Marketing on default sending account discouraged\n  text: marketing, newsletters, or bulk promotional campaigns are discouraged on this shared route.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: State of Victoria, Australia\n  text: These Terms are governed by the laws of the State of Victoria, Australia.\nliability_cap:\n  text: Our total aggregate liability for all claims arising from or relating to these Terms or the Service is limited\n    to the greater of (a) the fees you paid to Qubrics in the 12 months preceding the claim, or (b) AUD $100.\ntermination_notice:\n  period: null\n  text: You may terminate your account at\
  \ any time by contacting us at contact@sendmux.ai or through the dashboard.\nchange_notice:\n  period: 30 days\n  text: We will notify you of material changes by email or through the Service at least 30 days before the changes\n    take effect.\nrate_or_usage_limits_referenced:\n  text: API access is subject to rate limits as documented in our developer documentation.\n"
source_yaml_url: https://artifacts.apis.io/sendmux-ai/terms/sendmux-ai-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from sendmux-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Email
- Artificial Intelligence
- Agents
- Integration
---
