---
api_specs:
- filename: pipehero-app-mcp-api-openapi.yml
  format: yaml
  label: pipehero-app MCP API
  slug: pipehero-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipehero-app/openapi/pipehero-app-mcp-api-openapi.yml
- filename: pipehero-app-slack-api-openapi.yml
  format: yaml
  label: pipehero-app Slack API
  slug: pipehero-app-slack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipehero-app/openapi/pipehero-app-slack-api-openapi.yml
- filename: pipehero-app-webhooks-api-openapi.yml
  format: yaml
  label: pipehero-app Webhooks API
  slug: pipehero-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipehero-app/openapi/pipehero-app-webhooks-api-openapi.yml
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
    period: null
    text: We may update these Terms. Continued use after changes constitutes acceptance of the updated Terms.
  effective_date: July 10, 2026
  governing_law:
    jurisdiction: null
    text: These Terms are governed by the laws applicable where the Service is operated, and any disputes will be subject to the competent courts, without regard to conflict-of-law rules.
  liability_cap:
    text: Our total liability for any claim will not exceed the amount you paid us in the 12 months before the claim.
  permitted_use:
  - summary: Use of the Service to expose local environments and capture/inspect webhooks
    text: The Service Pipehero exposes your local environment on a public URL and captures webhooks so you can inspect, replay, and debug them.
  prohibited_use:
  - summary: Unlawful use, malware, phishing, unsolicited traffic, circumventing limits, reselling
    text: 'You agree not to use the Service to: break any law or infringe others’ rights; host or distribute malware, phishing, or fraudulent content; send unsolicited traffic, attack, or overload any system; circumvent plan limits or resell the Service without permission'
  - summary: Unauthorized access
    text: attempt to gain unauthorized access to the Service or other users’ data.
  rate_or_usage_limits_referenced:
    text: circumvent plan limits
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: We may suspend or terminate your access for violation of these Terms or non-payment.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: pipehero-app
provenance_date: '2026-11-10'
provider_name: pipehero-app
provider_slug: pipehero-app
slug: pipehero-app-terms-of-service
source_date: '2026-11-10'
source_filename: pipehero-app-terms-of-service.yml
source_heading: Terms of Service
source_page: https://pipehero.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: pipehero-app\naid: pipehero-app\nurl: https://pipehero.app/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: July 10, 2026\npermitted_use:\n- summary: Use of the Service to expose local environments and capture/inspect webhooks\n  text: The Service Pipehero exposes your local environment on a public URL and captures webhooks so you can inspect,\n    replay, and debug them.\nprohibited_use:\n- summary: Unlawful use, malware, phishing, unsolicited traffic, circumventing limits, reselling\n  text: 'You agree not to use the Service to: break any law or infringe others’ rights; host or distribute malware,\n \
  \   phishing, or fraudulent content; send unsolicited traffic, attack, or overload any system; circumvent plan limits\n    or resell the Service without permission'\n- summary: Unauthorized access\n  text: attempt to gain unauthorized access to the Service or other users’ data.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: These Terms are governed by the laws applicable where the Service is operated, and any disputes will be\n    subject to the competent courts, without regard to conflict-of-law rules.\nliability_cap:\n  text: Our total liability for any claim will not exceed the amount you paid us in the 12 months before the claim.\ntermination_notice:\n  period: null\n  text: We may suspend or terminate your access for violation of these Terms or non-payment.\nchange_notice:\n  period: null\n  text: We may update these Terms.\
  \ Continued use after changes constitutes acceptance of the updated Terms.\nrate_or_usage_limits_referenced:\n  text: circumvent plan limits\n"
source_yaml_url: https://artifacts.apis.io/pipehero-app/terms/pipehero-app-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 8 quoted statements, read from pipehero-app's own page on 2026-11-10.
synthetic: false
tags:
- Webhook
- API Workspace
- Developer Tools
- MCP
- Integration
---
