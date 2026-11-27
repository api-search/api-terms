---
api_specs:
- filename: toneperfect-assessment-api-openapi.yml
  format: yaml
  label: TonePerfect (Pronunciation Assessment API) Assessment API
  slug: toneperfect-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toneperfect/openapi/toneperfect-assessment-api-openapi.yml
- filename: toneperfect-capabilities-api-openapi.yml
  format: yaml
  label: TonePerfect (Pronunciation Assessment API) Capabilities API
  slug: toneperfect-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toneperfect/openapi/toneperfect-capabilities-api-openapi.yml
- filename: toneperfect-utilities-api-openapi.yml
  format: yaml
  label: TonePerfect (Pronunciation Assessment API) Utilities API
  slug: toneperfect-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toneperfect/openapi/toneperfect-utilities-api-openapi.yml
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
    text: Changes will be posted here and on the changelog.
  effective_date: version 2026-10-07
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: To the extent the law allows, our total liability for any claim is limited to what you paid us in the twelve months before it, and we are not liable for indirect or consequential loss.
  permitted_use:
  - summary: Send consented recordings for assessment
    text: Send recordings of people reading a text you supply, made with their consent (and a parent's or school's consent for children where the law requires it).
  prohibited_use:
  - summary: No identifying people, origin or surveillance
    text: Do not use the API to identify people, infer their origin or nationality, or for surveillance, and do not send recordings you are not allowed to process.
  - summary: Do not expose keys publicly
    text: Do not put a key in a public web page or a shipped mobile app; call the API from your server
  - summary: Results not for sole decisions about people
    text: you should not use them on their own for decisions about people such as admissions, hiring or exam results.
  rate_or_usage_limits_referenced:
    text: 'Limits: 2 assessments in progress and 60 requests per minute per account; 30 seconds and 10 MB per recording.'
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: You can stop at any time; cancel the plan in the dashboard.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: TonePerfect (Pronunciation Assessment API)
provenance_date: '2026-11-10'
provider_name: TonePerfect (Pronunciation Assessment API)
provider_slug: toneperfect
slug: toneperfect-terms-of-service
source_date: '2026-11-10'
source_filename: toneperfect-terms-of-service.yml
source_heading: Terms of Service
source_page: https://api.toneperfect.app/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: TonePerfect (Pronunciation Assessment API)\naid: toneperfect\nurl: https://api.toneperfect.app/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: version 2026-10-07\npermitted_use:\n- summary: Send consented recordings for assessment\n  text: Send recordings of people reading a text you supply, made with their consent (and a parent's or school's\n    consent for children where the law requires it).\nprohibited_use:\n- summary: No identifying people, origin or surveillance\n  text: Do not use the API to identify people, infer their origin or nationality, or for surveillance, and do not\n    send recordings\
  \ you are not allowed to process.\n- summary: Do not expose keys publicly\n  text: Do not put a key in a public web page or a shipped mobile app; call the API from your server\n- summary: Results not for sole decisions about people\n  text: you should not use them on their own for decisions about people such as admissions, hiring or exam results.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: To the extent the law allows, our total liability for any claim is limited to what you paid us in the twelve\n    months before it, and we are not liable for indirect or consequential loss.\ntermination_notice:\n  period: null\n  text: You can stop at any time; cancel the plan in the dashboard.\nchange_notice:\n  period: null\n  text: Changes will be posted here and on the changelog.\nrate_or_usage_limits_referenced:\n\
  \  text: 'Limits: 2 assessments in progress and 60 requests per minute per account; 30 seconds and 10 MB per recording.'\n"
source_yaml_url: https://artifacts.apis.io/toneperfect/terms/toneperfect-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 8 quoted statements, read from TonePerfect (Pronunciation Assessment API)'s own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Speech
- Language Learning
- Pronunciation
---
