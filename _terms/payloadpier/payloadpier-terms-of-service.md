---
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
    period: null
    text: We will state changes to pricing and service terms before new purchases or renewals where required.
  effective_date: 2026-10-15-v4
  governing_law:
    jurisdiction: Ontario, Canada
    text: The operator is based in Ontario, Canada; mandatory laws applicable to you continue to apply.
  liability_cap:
    text: null
  permitted_use:
  - summary: Comparing supplied snapshots by exact SKU
    text: Compare supplied CSV, XLSX or JSON snapshots by exact SKU.
  - summary: Use of returned results in workflows
    text: You may use returned comparison results in your workflows.
  prohibited_use:
  - summary: Account misuse and service compromise
    text: Do not access someone else's account, submit unlawful data, compromise the service, or bypass authorization or request limits.
  rate_or_usage_limits_referenced:
    text: Each snapshot supports up to 5,000 rows. Uploaded files are limited to 2 MiB each and total request bodies to 5 MiB. Authenticated API attempts are limited to 60 per account per fixed UTC minute across all keys.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: Subscriptions renew monthly until cancelled. Cancellation through the billing portal stops future renewal at the paid period's end
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: PayloadPier
provenance_date: '2026-11-10'
provider_name: PayloadPier
provider_slug: payloadpier
slug: payloadpier-terms-of-service
source_date: '2026-11-10'
source_filename: payloadpier-terms-of-service.yml
source_heading: Terms of Service
source_page: https://payloadpier.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: PayloadPier\naid: payloadpier\nurl: https://payloadpier.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 2026-10-15-v4\npermitted_use:\n- summary: Comparing supplied snapshots by exact SKU\n  text: Compare supplied CSV, XLSX or JSON snapshots by exact SKU.\n- summary: Use of returned results in workflows\n  text: You may use returned comparison results in your workflows.\nprohibited_use:\n- summary: Account misuse and service compromise\n  text: Do not access someone else's account, submit unlawful data, compromise the service, or bypass authorization\n    or request limits.\ncaching:\n  stance: unstated\n\
  \  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Ontario, Canada\n  text: The operator is based in Ontario, Canada; mandatory laws applicable to you continue to apply.\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: Subscriptions renew monthly until cancelled. Cancellation through the billing portal stops future renewal\n    at the paid period's end\nchange_notice:\n  period: null\n  text: We will state changes to pricing and service terms before new purchases or renewals where required.\nrate_or_usage_limits_referenced:\n  text: Each snapshot supports up to 5,000 rows. Uploaded files are limited to 2 MiB each and total request bodies\n    to 5 MiB. Authenticated API attempts are limited to 60 per account per fixed UTC minute across all keys.\n"
source_yaml_url: https://artifacts.apis.io/payloadpier/terms/payloadpier-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 7 quoted statements, read from PayloadPier's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Pricing
- Supplier Comparison
- Data Processing
---
