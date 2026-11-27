---
api_specs:
- filename: botnotice-app-consent-api-openapi.yml
  format: yaml
  label: BotNotice Consent API
  slug: botnotice-app-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botnotice-app/openapi/botnotice-app-consent-api-openapi.yml
- filename: botnotice-app-content-register-api-openapi.yml
  format: yaml
  label: BotNotice Content register API
  slug: botnotice-app-content-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botnotice-app/openapi/botnotice-app-content-register-api-openapi.yml
- filename: botnotice-app-free-tools-api-openapi.yml
  format: yaml
  label: BotNotice Free tools API
  slug: botnotice-app-free-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botnotice-app/openapi/botnotice-app-free-tools-api-openapi.yml
- filename: botnotice-app-law-dataset-api-openapi.yml
  format: yaml
  label: BotNotice Law dataset API
  slug: botnotice-app-law-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botnotice-app/openapi/botnotice-app-law-dataset-api-openapi.yml
- filename: botnotice-app-voice-api-openapi.yml
  format: yaml
  label: BotNotice Voice API
  slug: botnotice-app-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botnotice-app/openapi/botnotice-app-voice-api-openapi.yml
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
    text: We may change prices with 30 days' notice by email.
  effective_date: 'Last updated: November 2, 2026'
  governing_law:
    jurisdiction: Kansas, United States
    text: These terms are governed by the laws of the State of Kansas, United States.
  liability_cap:
    text: our total liability for any claim relating to the service is limited to the amount you paid us in the twelve months before the claim.
  permitted_use:
  - summary: Widget on owned sites only
    text: You may install the widget only on sites you control.
  prohibited_use:
  - summary: Deception, falsifying disclosures, probing systems
    text: You may not use the service to deceive consumers, to disable or falsify disclosures, or to probe or overload our systems.
  rate_or_usage_limits_referenced:
    text: each plan covers up to 25,000 AI notices a month per website (100,000 on Managed Compliance).
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: You may close your account at any time.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: BotNotice
provenance_date: '2026-11-09'
provider_name: BotNotice
provider_slug: botnotice-app
slug: botnotice-app-terms-of-service
source_date: '2026-11-09'
source_filename: botnotice-app-terms-of-service.yml
source_heading: Terms of Service
source_page: https://botnotice.app/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: BotNotice\naid: botnotice-app\nurl: https://botnotice.app/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: November 2, 2026'\npermitted_use:\n- summary: Widget on owned sites only\n  text: You may install the widget only on sites you control.\nprohibited_use:\n- summary: Deception, falsifying disclosures, probing systems\n  text: You may not use the service to deceive consumers, to disable or falsify disclosures, or to probe or overload\n    our systems.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n\
  \  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Kansas, United States\n  text: These terms are governed by the laws of the State of Kansas, United States.\nliability_cap:\n  text: our total liability for any claim relating to the service is limited to the amount you paid us in the twelve\n    months before the claim.\ntermination_notice:\n  period: null\n  text: You may close your account at any time.\nchange_notice:\n  period: 30 days\n  text: We may change prices with 30 days' notice by email.\nrate_or_usage_limits_referenced:\n  text: each plan covers up to 25,000 AI notices a month per website (100,000 on Managed Compliance).\n"
source_yaml_url: https://artifacts.apis.io/botnotice-app/terms/botnotice-app-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 7 quoted statements, read from BotNotice's own page on 2026-11-09.
synthetic: false
tags:
- AI disclosure
- chatbot compliance
- Recordkeeping
- website widget
- managed compliance
- subscription pricing
---
