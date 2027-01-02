---
api_specs:
- filename: worthune-book-scan-api-openapi.yml
  format: yaml
  label: Worthune Book Scan API
  slug: worthune-book-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-book-scan-api-openapi.yml
- filename: worthune-decisions-api-openapi.yml
  format: yaml
  label: Worthune Decisions API
  slug: worthune-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-decisions-api-openapi.yml
- filename: worthune-embed-tokens-api-openapi.yml
  format: yaml
  label: Worthune Embed Tokens API
  slug: worthune-embed-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-embed-tokens-api-openapi.yml
- filename: worthune-evals-api-openapi.yml
  format: yaml
  label: Worthune Evals API
  slug: worthune-evals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-evals-api-openapi.yml
- filename: worthune-grade-api-openapi.yml
  format: yaml
  label: Worthune Grade API
  slug: worthune-grade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-grade-api-openapi.yml
- filename: worthune-households-api-openapi.yml
  format: yaml
  label: Worthune Households API
  slug: worthune-households-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-households-api-openapi.yml
- filename: worthune-models-api-openapi.yml
  format: yaml
  label: Worthune Models API
  slug: worthune-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-models-api-openapi.yml
- filename: worthune-openapi-json-api-openapi.yml
  format: yaml
  label: Worthune Openapi.json API
  slug: worthune-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-openapi-json-api-openapi.yml
- filename: worthune-project-api-openapi.yml
  format: yaml
  label: Worthune Project API
  slug: worthune-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-project-api-openapi.yml
- filename: worthune-records-api-openapi.yml
  format: yaml
  label: Worthune Records API
  slug: worthune-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-records-api-openapi.yml
- filename: worthune-telemetry-api-openapi.yml
  format: yaml
  label: Worthune Telemetry API
  slug: worthune-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-telemetry-api-openapi.yml
- filename: worthune-verify-api-openapi.yml
  format: yaml
  label: Worthune Verify API
  slug: worthune-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-verify-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: true
    text: Use of the free tier requires visible attribution as described in the documentation (e.g., the “Powered by Worthune” badge on Embeds and credit on displayed API results).
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: 14 days
    text: Material changes will be announced by updating the effective date and posting notice on the website (and, for paying customers with accounts, by email or dashboard notice) at least 14 days before taking effect.
  effective_date: 'Effective date: August 28, 2026'
  governing_law:
    jurisdiction: Massachusetts
    text: These Terms are governed by the laws of the Commonwealth of Massachusetts, without regard to conflict-of-laws rules.
  liability_cap:
    text: WORTHUNE’S TOTAL AGGREGATE LIABILITY ARISING OUT OF OR RELATED TO THE SERVICES OR THESE TERMS WILL NOT EXCEED THE GREATER OF (A) THE FEES YOU PAID TO WORTHUNE IN THE TWELVE (12) MONTHS BEFORE THE EVENT GIVING RISE TO LIABILITY, OR (B) ONE HUNDRED U.S. DOLLARS (US $100).
  permitted_use:
  - summary: Licensed API, Embeds, SDK and output use during subscription
    text: 'Worthune grants you a non-exclusive, non-transferable, worldwide license during your subscription term to:'
  - summary: Use outputs commercially in your products
    text: use and display model and Household Engine outputs in your products, services, and materials, including commercially.
  prohibited_use:
  - summary: No resale or standalone replication of the API
    text: (a) resell, sublicense, or make the API available as a standalone service that substantially replicates the Services;
  - summary: No training competing model catalog by extraction
    text: (g) use the Services to build or train a competing model catalog by systematic extraction beyond the published Specs and Eval Datasets.
  - summary: No circumventing usage limits or security
    text: (f) interfere with or circumvent usage limits, metering, or security
  rate_or_usage_limits_referenced:
    text: We may impose and change rate and usage limits, and may suspend or throttle access that degrades the Services, presents security risk, exceeds fair use, or breaches these Terms
  redistribution:
    stance: prohibited
    text: You may not sell, relicense, or redistribute the datasets or the Facts Feed as a standalone product or substantially similar offering.
  termination_notice:
    period: null
    text: You may stop using the Services at any time; paid subscriptions run to the end of the billing period per Section 4.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Worthune
provenance_date: '2026-11-10'
provider_name: Worthune
provider_slug: worthune
slug: worthune-terms-of-service
source_date: '2026-11-10'
source_filename: worthune-terms-of-service.yml
source_heading: Terms of Service
source_page: https://worthune.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Worthune\naid: worthune\nurl: https://worthune.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Effective date: August 28, 2026'\npermitted_use:\n- summary: Licensed API, Embeds, SDK and output use during subscription\n  text: 'Worthune grants you a non-exclusive, non-transferable, worldwide license during your subscription term\n    to:'\n- summary: Use outputs commercially in your products\n  text: use and display model and Household Engine outputs in your products, services, and materials, including\n    commercially.\nprohibited_use:\n- summary: No resale or standalone replication of the API\n\
  \  text: (a) resell, sublicense, or make the API available as a standalone service that substantially replicates\n    the Services;\n- summary: No training competing model catalog by extraction\n  text: (g) use the Services to build or train a competing model catalog by systematic extraction beyond the published\n    Specs and Eval Datasets.\n- summary: No circumventing usage limits or security\n  text: (f) interfere with or circumvent usage limits, metering, or security\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: You may not sell, relicense, or redistribute the datasets or the Facts Feed as a standalone product or substantially\n    similar offering.\nattribution:\n  required: true\n  text: Use of the free tier requires visible attribution as described in the documentation (e.g., the “Powered\n    by Worthune” badge on Embeds and credit on displayed API results).\ngoverning_law:\n  jurisdiction: Massachusetts\n  text:\
  \ These Terms are governed by the laws of the Commonwealth of Massachusetts, without regard to conflict-of-laws\n    rules.\nliability_cap:\n  text: WORTHUNE’S TOTAL AGGREGATE LIABILITY ARISING OUT OF OR RELATED TO THE SERVICES OR THESE TERMS WILL NOT EXCEED\n    THE GREATER OF (A) THE FEES YOU PAID TO WORTHUNE IN THE TWELVE (12) MONTHS BEFORE THE EVENT GIVING RISE TO LIABILITY,\n    OR (B) ONE HUNDRED U.S. DOLLARS (US $100).\ntermination_notice:\n  period: null\n  text: You may stop using the Services at any time; paid subscriptions run to the end of the billing period per\n    Section 4.\nchange_notice:\n  period: 14 days\n  text: Material changes will be announced by updating the effective date and posting notice on the website (and,\n    for paying customers with accounts, by email or dashboard notice) at least 14 days before taking effect.\nrate_or_usage_limits_referenced:\n  text: We may impose and change rate and usage limits, and may suspend or throttle access that degrades the\
  \ Services,\n    presents security risk, exceeds fair use, or breaches these Terms\n"
source_yaml_url: https://artifacts.apis.io/worthune/terms/worthune-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from Worthune's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Finance
- WealthTech
- Platform
---
