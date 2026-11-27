---
api_specs:
- filename: mention-accounts-api-openapi.yml
  format: yaml
  label: Mention Accounts API
  slug: mention-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mention/openapi/mention-accounts-api-openapi.yml
- filename: mention-alerts-api-openapi.yml
  format: yaml
  label: Mention Alerts API
  slug: mention-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mention/openapi/mention-alerts-api-openapi.yml
- filename: mention-authors-api-openapi.yml
  format: yaml
  label: Mention Authors API
  slug: mention-authors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mention/openapi/mention-authors-api-openapi.yml
- filename: mention-mentions-api-openapi.yml
  format: yaml
  label: Mention Mentions API
  slug: mention-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mention/openapi/mention-mentions-api-openapi.yml
- filename: mention-shares-api-openapi.yml
  format: yaml
  label: Mention Shares API
  slug: mention-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mention/openapi/mention-shares-api-openapi.yml
- filename: mention-stats-api-openapi.yml
  format: yaml
  label: Mention Stats API
  slug: mention-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mention/openapi/mention-stats-api-openapi.yml
- filename: mention-tags-api-openapi.yml
  format: yaml
  label: Mention Tags API
  slug: mention-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mention/openapi/mention-tags-api-openapi.yml
- filename: mention-tasks-api-openapi.yml
  format: yaml
  label: Mention Tasks API
  slug: mention-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mention/openapi/mention-tasks-api-openapi.yml
- filename: mention-app-api-openapi.yml
  format: yaml
  label: Mention App API
  slug: mention-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mention/openapi/mention-app-api-openapi.yml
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
    period: 2 (two) weeks
    text: 'The Client will be informed of these changes by email or via information provided within the Services or on the Mention Website: 2 (two) weeks before they take effect if the subscription is monthly'
  effective_date: Oct 20, 2026
  governing_law:
    jurisdiction: France
    text: these General Terms of Sale and the relationship between the Client, you and Mention will be interpreted and applied pursuant to French law.
  liability_cap:
    text: Mention’s overall liability within one calendar year may not exceed the amount which the Client has paid Mention during the said calendar year.
  permitted_use:
  - summary: Professional business use
    text: The Services may be used by the Clients as legally constituted entities and organizations, pursuant to these General Terms of Sale
  prohibited_use:
  - summary: No resale or sublicensing; internal use only
    text: 'The Client must only use Services for internal business purposes and must not: (i) grant licenses or sublicenses, sell, resell, rent, lease, transfer, assign, distribute, time-share or otherwise exploit the Services or make them available to a third-party'
  - summary: No bots or unapproved automation
    text: or enable a “bot” or other non-approved automated process to interact with the Services
  - summary: No modification, copying or reverse engineering
    text: The Client must not (i) modify, copy or create derivative works based on the Solution and/or the Services or (ii) disassemble, reverse engineer or decompile the Solution and/or the Services.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: Any use by the Client outside the scope of the Services of Mention Content supplied as part of the Services is prohibited.
  termination_notice:
    period: 1 (one) week
    text: unless canceled by Mention or by the Client at least 1 (one) week in the case of a monthly Subscription or 60 (sixty) days in the case of an annual Subscription before the expiry of the period concerned.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Mention
provenance_date: '2026-11-10'
provider_name: Mention
provider_slug: mention
slug: mention-terms-of-service
source_date: '2026-11-10'
source_filename: mention-terms-of-service.yml
source_heading: Terms of Service
source_page: https://mention.com/en/terms-and-conditions/#general-terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Mention\naid: mention\nurl: https://mention.com/en/terms-and-conditions/#general-terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Oct 20, 2026\npermitted_use:\n- summary: Professional business use\n  text: The Services may be used by the Clients as legally constituted entities and organizations, pursuant to these\n    General Terms of Sale\nprohibited_use:\n- summary: No resale or sublicensing; internal use only\n  text: 'The Client must only use Services for internal business purposes and must not: (i) grant licenses or sublicenses,\n    sell, resell, rent, lease, transfer, assign, distribute,\
  \ time-share or otherwise exploit the Services or make\n    them available to a third-party'\n- summary: No bots or unapproved automation\n  text: or enable a “bot” or other non-approved automated process to interact with the Services\n- summary: No modification, copying or reverse engineering\n  text: The Client must not (i) modify, copy or create derivative works based on the Solution and/or the Services\n    or (ii) disassemble, reverse engineer or decompile the Solution and/or the Services.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: Any use by the Client outside the scope of the Services of Mention Content supplied as part of the Services\n    is prohibited.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: France\n  text: these General Terms of Sale and the relationship between the Client, you and Mention will be interpreted\n    and applied pursuant to French law.\nliability_cap:\n\
  \  text: Mention’s overall liability within one calendar year may not exceed the amount which the Client has paid\n    Mention during the said calendar year.\ntermination_notice:\n  period: 1 (one) week\n  text: unless canceled by Mention or by the Client at least 1 (one) week in the case of a monthly Subscription\n    or 60 (sixty) days in the case of an annual Subscription before the expiry of the period concerned.\nchange_notice:\n  period: 2 (two) weeks\n  text: 'The Client will be informed of these changes by email or via information provided within the Services or\n    on the Mention Website: 2 (two) weeks before they take effect if the subscription is monthly'\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/mention/terms/mention-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
summary_line: 9 quoted statements, read from Mention's own page on 2026-11-10.
synthetic: false
tags:
- Alerts
- Brand Monitoring
- Media Monitoring
- Social Listening
- Social Media
- Sentiment Analysis
- Reputation Management
- Influencer Marketing
- Competitive Intelligence
- Streaming
- Marketing
---
