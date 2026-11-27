---
api_specs:
- filename: inboxpolicy-com-verification-api-openapi.yml
  format: yaml
  label: inboxpolicy-com Verification API
  slug: inboxpolicy-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxpolicy-com/openapi/inboxpolicy-com-verification-api-openapi.yml
claim_count: 5
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: 72 hours
    stance: conditional
    text: eligible cache hits for the same normalized address and strictness within 72 hours when force_refresh is false and malformed-input rejections are free.
  change_notice:
    period: null
    text: null
  effective_date: '2026-07-03'
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: our aggregate liability is limited to the amount you paid in the preceding 3 months.
  permitted_use:
  - summary: Verify addresses with a lawful basis
    text: Verify addresses you have a lawful basis to process.
  prohibited_use:
  - summary: Spam, scraped lists, infrastructure probing, resale of raw results
    text: 'Prohibited: using the service to enable unsolicited bulk email in violation of applicable law (CAN-SPAM, GDPR, PECR, etc.), verifying harvested or scraped lists for spam, probing our infrastructure, or reselling raw results.'
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: reselling raw results
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: inboxpolicy-com
provenance_date: '2026-11-09'
provider_name: inboxpolicy-com
provider_slug: inboxpolicy-com
slug: inboxpolicy-com-terms-of-service
source_date: '2026-11-09'
source_filename: inboxpolicy-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://inboxpolicy.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: inboxpolicy-com\naid: inboxpolicy-com\nurl: https://inboxpolicy.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: '2026-07-03'\npermitted_use:\n- summary: Verify addresses with a lawful basis\n  text: Verify addresses you have a lawful basis to process.\nprohibited_use:\n- summary: Spam, scraped lists, infrastructure probing, resale of raw results\n  text: 'Prohibited: using the service to enable unsolicited bulk email in violation of applicable law (CAN-SPAM,\n    GDPR, PECR, etc.), verifying harvested or scraped lists for spam, probing our infrastructure, or reselling raw\n    results.'\ncaching:\n\
  \  stance: conditional\n  max_duration: 72 hours\n  text: eligible cache hits for the same normalized address and strictness within 72 hours when force_refresh is\n    false and malformed-input rejections are free.\nredistribution:\n  stance: prohibited\n  text: reselling raw results\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: our aggregate liability is limited to the amount you paid in the preceding 3 months.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/inboxpolicy-com/terms/inboxpolicy-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- liability_cap
summary_line: 5 quoted statements, read from inboxpolicy-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Email Verification
- Artificial Intelligence
- Payments
- Pricing
---
