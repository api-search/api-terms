---
api_specs:
- filename: journalize-dev-accounts-api-openapi.yml
  format: yaml
  label: journalize-dev Accounts API
  slug: journalize-dev-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journalize-dev/openapi/journalize-dev-accounts-api-openapi.yml
- filename: journalize-dev-export-api-openapi.yml
  format: yaml
  label: journalize-dev Export API
  slug: journalize-dev-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journalize-dev/openapi/journalize-dev-export-api-openapi.yml
- filename: journalize-dev-health-api-openapi.yml
  format: yaml
  label: journalize-dev Health API
  slug: journalize-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journalize-dev/openapi/journalize-dev-health-api-openapi.yml
- filename: journalize-dev-journal-api-openapi.yml
  format: yaml
  label: journalize-dev Journal API
  slug: journalize-dev-journal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journalize-dev/openapi/journalize-dev-journal-api-openapi.yml
- filename: journalize-dev-journalize-api-openapi.yml
  format: yaml
  label: journalize-dev Journalize API
  slug: journalize-dev-journalize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journalize-dev/openapi/journalize-dev-journalize-api-openapi.yml
- filename: journalize-dev-llms-txt-api-openapi.yml
  format: yaml
  label: journalize-dev Llms.txt API
  slug: journalize-dev-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journalize-dev/openapi/journalize-dev-llms-txt-api-openapi.yml
- filename: journalize-dev-privacy-api-openapi.yml
  format: yaml
  label: journalize-dev Privacy API
  slug: journalize-dev-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journalize-dev/openapi/journalize-dev-privacy-api-openapi.yml
- filename: journalize-dev-register-api-openapi.yml
  format: yaml
  label: journalize-dev Register API
  slug: journalize-dev-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journalize-dev/openapi/journalize-dev-register-api-openapi.yml
- filename: journalize-dev-reports-api-openapi.yml
  format: yaml
  label: journalize-dev Reports API
  slug: journalize-dev-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journalize-dev/openapi/journalize-dev-reports-api-openapi.yml
- filename: journalize-dev-robots-txt-api-openapi.yml
  format: yaml
  label: journalize-dev Robots.txt API
  slug: journalize-dev-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journalize-dev/openapi/journalize-dev-robots-txt-api-openapi.yml
- filename: journalize-dev-security-txt-api-openapi.yml
  format: yaml
  label: journalize-dev Security.txt API
  slug: journalize-dev-security-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journalize-dev/openapi/journalize-dev-security-txt-api-openapi.yml
- filename: journalize-dev-skill-md-api-openapi.yml
  format: yaml
  label: journalize-dev SKILL.md API
  slug: journalize-dev-skill-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journalize-dev/openapi/journalize-dev-skill-md-api-openapi.yml
- filename: journalize-dev-terms-api-openapi.yml
  format: yaml
  label: journalize-dev Terms API
  slug: journalize-dev-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journalize-dev/openapi/journalize-dev-terms-api-openapi.yml
- filename: journalize-dev-well-known-api-openapi.yml
  format: yaml
  label: journalize-dev .well Known API
  slug: journalize-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journalize-dev/openapi/journalize-dev-well-known-api-openapi.yml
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
    text: We may update these Terms from time to time; the "Last updated" date above reflects the current version.
  effective_date: '2026-07-03'
  governing_law:
    jurisdiction: Hong Kong
    text: These Terms are governed by the laws of Hong Kong.
  liability_cap:
    text: our total liability arising from your use of the Service is limited to the amount you paid us in the 30 days preceding the claim.
  permitted_use:
  - summary: Store, validate and report on ledger records
    text: The Service stores and validates double-entry accounting records — literal Beancount directives — that you create, and computes reports (balances, income statements, trial balances) from them.
  prohibited_use:
  - summary: Bypassing per-call payment
    text: Attempt to bypass per-call payment, including replaying, forging, or tampering with signed requests or payment proofs.
  - summary: Disproportionate load
    text: Place load on the Service disproportionate to payment made, including automated retries at high frequency without corresponding payment.
  - summary: Deceptive records
    text: Use the Service to create or maintain records intended to deceive a third party (e.g. fraudulent bookkeeping for regulatory or tax evasion purposes).
  rate_or_usage_limits_referenced:
    text: We may rate-limit, block, or refuse service to any caller at our discretion.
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
name: journalize-dev
provenance_date: '2026-11-09'
provider_name: journalize-dev
provider_slug: journalize-dev
slug: journalize-dev-terms-of-service
source_date: '2026-11-09'
source_filename: journalize-dev-terms-of-service.yml
source_heading: Terms of Service
source_page: https://journalize.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: journalize-dev\naid: journalize-dev\nurl: https://journalize.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: '2026-07-03'\npermitted_use:\n- summary: Store, validate and report on ledger records\n  text: The Service stores and validates double-entry accounting records — literal Beancount directives — that you\n    create, and computes reports (balances, income statements, trial balances) from them.\nprohibited_use:\n- summary: Bypassing per-call payment\n  text: Attempt to bypass per-call payment, including replaying, forging, or tampering with signed requests or payment\n    proofs.\n- summary: Disproportionate\
  \ load\n  text: Place load on the Service disproportionate to payment made, including automated retries at high frequency\n    without corresponding payment.\n- summary: Deceptive records\n  text: Use the Service to create or maintain records intended to deceive a third party (e.g. fraudulent bookkeeping\n    for regulatory or tax evasion purposes).\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Hong Kong\n  text: These Terms are governed by the laws of Hong Kong.\nliability_cap:\n  text: our total liability arising from your use of the Service is limited to the amount you paid us in the 30\n    days preceding the claim.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: We may update these Terms from time to time; the \"Last updated\" date above reflects the current version.\nrate_or_usage_limits_referenced:\n\
  \  text: We may rate-limit, block, or refuse service to any caller at our discretion.\n"
source_yaml_url: https://artifacts.apis.io/journalize-dev/terms/journalize-dev-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 8 quoted statements, read from journalize-dev's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Accounting
- Artificial Intelligence
- Fintech
- Ledger
---
