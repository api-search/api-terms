---
api_specs:
- filename: botmail-pro-account-api-openapi.yml
  format: yaml
  label: Botmail Account API
  slug: botmail-pro-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-account-api-openapi.yml
- filename: botmail-pro-billing-api-openapi.yml
  format: yaml
  label: Botmail Billing API
  slug: botmail-pro-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-billing-api-openapi.yml
- filename: botmail-pro-claim-api-openapi.yml
  format: yaml
  label: Botmail Claim API
  slug: botmail-pro-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-claim-api-openapi.yml
- filename: botmail-pro-events-api-openapi.yml
  format: yaml
  label: Botmail Events API
  slug: botmail-pro-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-events-api-openapi.yml
- filename: botmail-pro-keys-api-openapi.yml
  format: yaml
  label: Botmail Keys API
  slug: botmail-pro-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-keys-api-openapi.yml
- filename: botmail-pro-mail-api-openapi.yml
  format: yaml
  label: Botmail Mail API
  slug: botmail-pro-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-mail-api-openapi.yml
- filename: botmail-pro-mailboxes-api-openapi.yml
  format: yaml
  label: Botmail Mailboxes API
  slug: botmail-pro-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-mailboxes-api-openapi.yml
- filename: botmail-pro-meta-api-openapi.yml
  format: yaml
  label: Botmail Meta API
  slug: botmail-pro-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-meta-api-openapi.yml
- filename: botmail-pro-send-api-openapi.yml
  format: yaml
  label: Botmail Send API
  slug: botmail-pro-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-send-api-openapi.yml
- filename: botmail-pro-webhooks-api-openapi.yml
  format: yaml
  label: Botmail Webhooks API
  slug: botmail-pro-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botmail-pro/openapi/botmail-pro-webhooks-api-openapi.yml
claim_count: 7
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
    text: For material changes to these terms we give at least 30 days' notice by email.
  effective_date: 'Last updated: October 10, 2026'
  governing_law:
    jurisdiction: Florida, USA
    text: These terms are governed by the laws of the State of Florida, USA, without regard to its conflict-of-laws rules.
  liability_cap:
    text: our total liability for any claim is limited to the greater of the amount you paid us in the 12 months before the claim or US $100.
  permitted_use:
  - summary: Use subject to Acceptable Use Policy
    text: You must follow the Acceptable Use Policy .
  prohibited_use:
  - summary: Spam, phishing, impersonation, malware, illegal content
    text: 'In short: no spam, phishing, impersonation, malware or illegal content.'
  rate_or_usage_limits_referenced:
    text: Storage, sending and new-recipient limits apply to every plan, and sending limits grow with your account's trust level.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: You can delete your account at any time through the API ( DELETE /v1/account ); deletion has a 30-day grace period, after which it is permanent (see the Privacy Policy).
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Botmail
provenance_date: '2026-11-09'
provider_name: Botmail
provider_slug: botmail-pro
slug: botmail-pro-terms-of-service
source_date: '2026-11-09'
source_filename: botmail-pro-terms-of-service.yml
source_heading: Terms of Service
source_page: https://botmail.pro/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Botmail\naid: botmail-pro\nurl: https://botmail.pro/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: October 10, 2026'\npermitted_use:\n- summary: Use subject to Acceptable Use Policy\n  text: You must follow the Acceptable Use Policy .\nprohibited_use:\n- summary: Spam, phishing, impersonation, malware, illegal content\n  text: 'In short: no spam, phishing, impersonation, malware or illegal content.'\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction:\
  \ Florida, USA\n  text: These terms are governed by the laws of the State of Florida, USA, without regard to its conflict-of-laws\n    rules.\nliability_cap:\n  text: our total liability for any claim is limited to the greater of the amount you paid us in the 12 months before\n    the claim or US $100.\ntermination_notice:\n  period: null\n  text: You can delete your account at any time through the API ( DELETE /v1/account ); deletion has a 30-day grace\n    period, after which it is permanent (see the Privacy Policy).\nchange_notice:\n  period: 30 days\n  text: For material changes to these terms we give at least 30 days' notice by email.\nrate_or_usage_limits_referenced:\n  text: Storage, sending and new-recipient limits apply to every plan, and sending limits grow with your account's\n    trust level.\n"
source_yaml_url: https://artifacts.apis.io/botmail-pro/terms/botmail-pro-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 7 quoted statements, read from Botmail's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Email
- Messaging
- Automation
- Botmail
---
