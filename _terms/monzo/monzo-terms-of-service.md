---
claim_count: 6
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
    period: 2 months
    text: If we make a change to any existing regulated product or payment service, we’ll give you 2 months’ notice.
  effective_date: 18 August 2026
  governing_law:
    jurisdiction: England and Wales
    text: English law applies to this agreement and English courts will settle disputes.
  liability_cap:
    text: null
  permitted_use:
  - summary: Personal use of current account
    text: Your Monzo Current Account and linked Pots are for personal use only and mustn't be used for business purposes.
  prohibited_use:
  - summary: No business use
    text: Your Monzo Current Account and linked Pots are for personal use only and mustn't be used for business purposes.
  rate_or_usage_limits_referenced:
    text: You can create up to 9 virtual cards in any 30-day period, subject to a maximum of 100 virtual cards in a 12-month period.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: 90 days
    text: We can close your account by giving you at least 90 days' notice.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Monzo
provenance_date: '2026-11-10'
provider_name: Monzo
provider_slug: monzo
slug: monzo-terms-of-service
source_date: '2026-11-10'
source_filename: monzo-terms-of-service.yml
source_heading: Terms of Service
source_page: https://monzo.com/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Monzo\naid: monzo\nurl: https://monzo.com/legal/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 18 August 2026\npermitted_use:\n- summary: Personal use of current account\n  text: Your Monzo Current Account and linked Pots are for personal use only and mustn't be used for business purposes.\nprohibited_use:\n- summary: No business use\n  text: Your Monzo Current Account and linked Pots are for personal use only and mustn't be used for business purposes.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required:\
  \ null\n  text: null\ngoverning_law:\n  jurisdiction: England and Wales\n  text: English law applies to this agreement and English courts will settle disputes.\nliability_cap:\n  text: null\ntermination_notice:\n  period: 90 days\n  text: We can close your account by giving you at least 90 days' notice.\nchange_notice:\n  period: 2 months\n  text: If we make a change to any existing regulated product or payment service, we’ll give you 2 months’ notice.\nrate_or_usage_limits_referenced:\n  text: You can create up to 9 virtual cards in any 30-day period, subject to a maximum of 100 virtual cards in\n    a 12-month period.\n"
source_yaml_url: https://artifacts.apis.io/monzo/terms/monzo-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 6 quoted statements, read from Monzo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Banking
- Fintech
- Financial Services
- Payments
- Open Banking
- Account
- Transaction
- OAuth
- Consumer Banking
- Authentication
---
