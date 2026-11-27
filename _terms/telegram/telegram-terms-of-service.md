---
api_specs:
- filename: telegram-bot-info-api-openapi.yml
  format: yaml
  label: Telegram Bot Info API
  slug: telegram-bot-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegram/openapi/telegram-bot-info-api-openapi.yml
- filename: telegram-chat-management-api-openapi.yml
  format: yaml
  label: Telegram Chat Management API
  slug: telegram-chat-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegram/openapi/telegram-chat-management-api-openapi.yml
- filename: telegram-getting-updates-api-openapi.yml
  format: yaml
  label: Telegram Getting Updates API
  slug: telegram-getting-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegram/openapi/telegram-getting-updates-api-openapi.yml
- filename: telegram-invites-api-openapi.yml
  format: yaml
  label: Telegram Invites API
  slug: telegram-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegram/openapi/telegram-invites-api-openapi.yml
- filename: telegram-member-management-api-openapi.yml
  format: yaml
  label: Telegram Member Management API
  slug: telegram-member-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegram/openapi/telegram-member-management-api-openapi.yml
- filename: telegram-message-editing-api-openapi.yml
  format: yaml
  label: Telegram Message Editing API
  slug: telegram-message-editing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegram/openapi/telegram-message-editing-api-openapi.yml
- filename: telegram-messaging-api-openapi.yml
  format: yaml
  label: Telegram Messaging API
  slug: telegram-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegram/openapi/telegram-messaging-api-openapi.yml
- filename: telegram-payments-api-openapi.yml
  format: yaml
  label: Telegram Payments API
  slug: telegram-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegram/openapi/telegram-payments-api-openapi.yml
- filename: telegram-stickers-api-openapi.yml
  format: yaml
  label: Telegram Stickers API
  slug: telegram-stickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telegram/openapi/telegram-stickers-api-openapi.yml
claim_count: 5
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
    text: We will give you no less than 30 days' advance notice of any material changes via a message to your Telegram account
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  prohibited_use:
  - summary: spam or scam users
    text: Use our service to send spam or scam users.
  - summary: illegal activities
    text: Engage in activities that are recognized as illegal in the majority of countries.
  rate_or_usage_limits_referenced:
    text: This increase is allowed by the removal of all relevant speed limits
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: Failure to comply with the Telegram Terms of Service may result in a temporary or a permanent ban from Telegram or some of its services.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Telegram
provenance_date: '2026-11-10'
provider_name: Telegram
provider_slug: telegram
slug: telegram-terms-of-service
source_date: '2026-11-10'
source_filename: telegram-terms-of-service.yml
source_heading: Terms of Service
source_page: https://telegram.org/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Telegram\naid: telegram\nurl: https://telegram.org/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use: []\nprohibited_use:\n- summary: spam or scam users\n  text: Use our service to send spam or scam users.\n- summary: illegal activities\n  text: Engage in activities that are recognized as illegal in the majority of countries.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n\
  \  period: null\n  text: Failure to comply with the Telegram Terms of Service may result in a temporary or a permanent ban from Telegram\n    or some of its services.\nchange_notice:\n  period: 30 days\n  text: We will give you no less than 30 days' advance notice of any material changes via a message to your Telegram\n    account\nrate_or_usage_limits_referenced:\n  text: This increase is allowed by the removal of all relevant speed limits\n"
source_yaml_url: https://artifacts.apis.io/telegram/terms/telegram-terms-of-service.yml
stated_fields:
- prohibited_use
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 5 quoted statements, read from Telegram's own page on 2026-11-10.
synthetic: false
tags:
- Bots
- Chat
- Messaging
- Notification
- Payments
- Telegram
- Social
- Public APIs
- Chatbots
- Webhook
- Mini Apps
---
