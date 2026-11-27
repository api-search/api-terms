---
api_specs:
- filename: arvx-ai-readings-api-openapi.yml
  format: yaml
  label: ARVX Readings API
  slug: arvx-ai-readings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arvx-ai/openapi/arvx-ai-readings-api-openapi.yml
- filename: arvx-ai-records-api-openapi.yml
  format: yaml
  label: ARVX Records API
  slug: arvx-ai-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arvx-ai/openapi/arvx-ai-records-api-openapi.yml
claim_count: 11
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: 12 hours
    stance: conditional
    text: a company name and the kinds of news found for it, held in memory for up to 12 hours
  change_notice:
    period: 30 days
    text: We email notice of material changes at least 30 days before they take effect
  effective_date: Published November 9, 2026
  governing_law:
    jurisdiction: Delaware
    text: Delaware law governs, without regard to its conflict-of-law rules.
  liability_cap:
    text: Our total liability for any claim is capped at the fees you paid in the 12 months before the claim, or $100 if greater.
  permitted_use:
  - summary: Business relationship readings
    text: You may use the Service to help a Requesting User understand and work with the other Subject in an existing or prospective professional relationship
  prohibited_use:
  - summary: Covered Decisions
    text: Make, support or inform any Covered Decision, whether a person or software makes it, in any industry.
  - summary: Model training on Readings
    text: Train, fine-tune or improve any AI model with Readings or Sealed Records.
  - summary: Reselling the Service
    text: Resell the Service or Readings as a standalone offering.
  rate_or_usage_limits_referenced:
    text: We set rate limits and spending limits, and may pause any Key whose requests run away.
  redistribution:
    stance: prohibited
    text: (d) reselling, sublicensing, or redistributing Readings or outputs
  termination_notice:
    period: 30 days
    text: We may end it for breach, or on 30 days' notice for any reason.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: ARVX
provenance_date: '2026-11-09'
provider_name: ARVX
provider_slug: arvx-ai
slug: arvx-ai-terms-of-service
source_date: '2026-11-09'
source_filename: arvx-ai-terms-of-service.yml
source_heading: Terms of Service
source_page: https://developer.arvx.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: ARVX\naid: arvx-ai\nurl: https://developer.arvx.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Published November 9, 2026\npermitted_use:\n- summary: Business relationship readings\n  text: You may use the Service to help a Requesting User understand and work with the other Subject in an existing\n    or prospective professional relationship\nprohibited_use:\n- summary: Covered Decisions\n  text: Make, support or inform any Covered Decision, whether a person or software makes it, in any industry.\n- summary: Model training on Readings\n  text: Train, fine-tune or improve any AI model with Readings\
  \ or Sealed Records.\n- summary: Reselling the Service\n  text: Resell the Service or Readings as a standalone offering.\ncaching:\n  stance: conditional\n  max_duration: 12 hours\n  text: a company name and the kinds of news found for it, held in memory for up to 12 hours\nredistribution:\n  stance: prohibited\n  text: (d) reselling, sublicensing, or redistributing Readings or outputs\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Delaware\n  text: Delaware law governs, without regard to its conflict-of-law rules.\nliability_cap:\n  text: Our total liability for any claim is capped at the fees you paid in the 12 months before the claim, or $100\n    if greater.\ntermination_notice:\n  period: 30 days\n  text: We may end it for breach, or on 30 days' notice for any reason.\nchange_notice:\n  period: 30 days\n  text: We email notice of material changes at least 30 days before they take effect\nrate_or_usage_limits_referenced:\n  text: We set rate limits and\
  \ spending limits, and may pause any Key whose requests run away.\n"
source_yaml_url: https://artifacts.apis.io/arvx-ai/terms/arvx-ai-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from ARVX's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
