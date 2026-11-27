---
api_specs:
- filename: uchecker-default-api-openapi.yml
  format: yaml
  label: uChecker Аутентификация API
  slug: uchecker-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uchecker/openapi/uchecker-default-api-openapi.yml
- filename: uchecker-email-api-openapi.yml
  format: yaml
  label: uChecker Валидация Email API
  slug: uchecker-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uchecker/openapi/uchecker-email-api-openapi.yml
- filename: uchecker-esp-api-openapi.yml
  format: yaml
  label: uChecker ESP Провайдеры API
  slug: uchecker-esp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uchecker/openapi/uchecker-esp-api-openapi.yml
claim_count: 4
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
    text: The Service reserves the right to amend this offer with prior notice to the user.
  effective_date: January 1, 2026
  governing_law:
    jurisdiction: Russian Federation
    text: in accordance with the legislation of the Russian Federation.
  liability_cap:
    text: null
  permitted_use:
  - summary: Use of email validation service under offer
    text: Use of the Service constitutes unconditional acceptance of the terms set forth in this offer.
  prohibited_use:
  - summary: No spam or unlawful mailings
    text: The user agrees not to use the Service for sending spam, unlawful mailings, or any other actions contrary to applicable law.
  rate_or_usage_limits_referenced:
    text: null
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
name: uChecker
provenance_date: '2026-11-10'
provider_name: uChecker
provider_slug: uchecker
slug: uchecker-terms-of-service
source_date: '2026-11-10'
source_filename: uchecker-terms-of-service.yml
source_heading: Terms of Service
source_page: https://uchecker.net/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: uChecker\naid: uchecker\nurl: https://uchecker.net/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: January 1, 2026\npermitted_use:\n- summary: Use of email validation service under offer\n  text: Use of the Service constitutes unconditional acceptance of the terms set forth in this offer.\nprohibited_use:\n- summary: No spam or unlawful mailings\n  text: The user agrees not to use the Service for sending spam, unlawful mailings, or any other actions contrary\n    to applicable law.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text:\
  \ null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Russian Federation\n  text: in accordance with the legislation of the Russian Federation.\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: The Service reserves the right to amend this offer with prior notice to the user.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/uchecker/terms/uchecker-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- change_notice
summary_line: 4 quoted statements, read from uChecker's own page on 2026-11-10.
synthetic: false
tags:
- Email Verification
- Email
- SMTP
- DNS
- Deliverability
- MX
- SPF
- DKIM
- DMARC
- MCP
- Agent-Native
- Data Quality
---
