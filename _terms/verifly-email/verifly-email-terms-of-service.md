---
api_specs:
- filename: verifly-email-account-api-openapi.yml
  format: yaml
  label: verifly-email Account API
  slug: verifly-email-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-account-api-openapi.yml
- filename: verifly-email-billing-api-openapi.yml
  format: yaml
  label: verifly-email Billing API
  slug: verifly-email-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-billing-api-openapi.yml
- filename: verifly-email-clean-api-openapi.yml
  format: yaml
  label: verifly-email Clean API
  slug: verifly-email-clean-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-clean-api-openapi.yml
- filename: verifly-email-extract-api-openapi.yml
  format: yaml
  label: verifly-email Extract API
  slug: verifly-email-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-extract-api-openapi.yml
- filename: verifly-email-files-api-openapi.yml
  format: yaml
  label: verifly-email Files API
  slug: verifly-email-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-files-api-openapi.yml
- filename: verifly-email-jobs-api-openapi.yml
  format: yaml
  label: verifly-email Jobs API
  slug: verifly-email-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-jobs-api-openapi.yml
- filename: verifly-email-list-cleaning-api-openapi.yml
  format: yaml
  label: verifly-email List Cleaning API
  slug: verifly-email-list-cleaning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-list-cleaning-api-openapi.yml
- filename: verifly-email-onboarding-api-openapi.yml
  format: yaml
  label: verifly-email Onboarding API
  slug: verifly-email-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-onboarding-api-openapi.yml
- filename: verifly-email-tools-api-openapi.yml
  format: yaml
  label: verifly-email Tools API
  slug: verifly-email-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-tools-api-openapi.yml
- filename: verifly-email-verification-api-openapi.yml
  format: yaml
  label: verifly-email Verification API
  slug: verifly-email-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-verification-api-openapi.yml
- filename: verifly-email-verify-api-openapi.yml
  format: yaml
  label: verifly-email Verify API
  slug: verifly-email-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifly-email/openapi/verifly-email-verify-api-openapi.yml
claim_count: 10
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
    text: We will notify users of significant changes via email or dashboard notification.
  effective_date: 'Last updated: January 28, 2026'
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: To the maximum extent permitted by law, Verifly shall not be liable for any indirect, incidental, special, consequential, or punitive damages, including loss of profits, data, or business opportunities.
  permitted_use:
  - summary: Email verification via web interface and API
    text: Verifly provides email verification services through a web interface and API.
  prohibited_use:
  - summary: Spamming or unsolicited bulk email
    text: Verify email addresses for spamming or unsolicited bulk email
  - summary: Harvesting addresses for malicious purposes
    text: Harvest email addresses for malicious purposes
  - summary: Reverse engineering or exploiting the Service
    text: Attempt to reverse engineer or exploit the Service
  - summary: Exceeding rate limits or abusing API
    text: Exceed rate limits or abuse API access
  rate_or_usage_limits_referenced:
    text: API access is subject to rate limits based on your plan. Exceeding rate limits may result in temporary suspension.
  redistribution:
    stance: prohibited
    text: You may not copy, modify, or distribute any part of the Service without permission.
  termination_notice:
    period: null
    text: We may suspend or terminate your account at any time for violation of these terms or for any other reason at our discretion.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: verifly-email
provenance_date: '2026-11-10'
provider_name: verifly-email
provider_slug: verifly-email
slug: verifly-email-terms-of-service
source_date: '2026-11-10'
source_filename: verifly-email-terms-of-service.yml
source_heading: Terms of Service
source_page: https://verifly.email/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: verifly-email\naid: verifly-email\nurl: https://verifly.email/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: January 28, 2026'\npermitted_use:\n- summary: Email verification via web interface and API\n  text: Verifly provides email verification services through a web interface and API.\nprohibited_use:\n- summary: Spamming or unsolicited bulk email\n  text: Verify email addresses for spamming or unsolicited bulk email\n- summary: Harvesting addresses for malicious purposes\n  text: Harvest email addresses for malicious purposes\n- summary: Reverse engineering or exploiting the Service\n\
  \  text: Attempt to reverse engineer or exploit the Service\n- summary: Exceeding rate limits or abusing API\n  text: Exceed rate limits or abuse API access\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: You may not copy, modify, or distribute any part of the Service without permission.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: To the maximum extent permitted by law, Verifly shall not be liable for any indirect, incidental, special,\n    consequential, or punitive damages, including loss of profits, data, or business opportunities.\ntermination_notice:\n  period: null\n  text: We may suspend or terminate your account at any time for violation of these terms or for any other reason\n    at our discretion.\nchange_notice:\n  period: null\n  text: We will notify users of significant changes via email or dashboard notification.\nrate_or_usage_limits_referenced:\n\
  \  text: API access is subject to rate limits based on your plan. Exceeding rate limits may result in temporary suspension.\n"
source_yaml_url: https://artifacts.apis.io/verifly-email/terms/verifly-email-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 10 quoted statements, read from verifly-email's own page on 2026-11-10.
synthetic: false
tags:
- Email Verification
- MCP
- Developer Tools
- Verification
- Company
---
