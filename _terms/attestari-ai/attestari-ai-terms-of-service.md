---
api_specs:
- filename: attestari-ai-health-api-openapi.yml
  format: yaml
  label: Attestari Health API
  slug: attestari-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestari-ai/openapi/attestari-ai-health-api-openapi.yml
- filename: attestari-ai-manifest-api-openapi.yml
  format: yaml
  label: Attestari Manifest API
  slug: attestari-ai-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestari-ai/openapi/attestari-ai-manifest-api-openapi.yml
- filename: attestari-ai-remote-api-openapi.yml
  format: yaml
  label: Attestari Remote API
  slug: attestari-ai-remote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestari-ai/openapi/attestari-ai-remote-api-openapi.yml
- filename: attestari-ai-verdict-api-openapi.yml
  format: yaml
  label: Attestari Verdict API
  slug: attestari-ai-verdict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestari-ai/openapi/attestari-ai-verdict-api-openapi.yml
claim_count: 11
description: ''
doc:
  attribution:
    required: true
    text: You may display a grade in your own product with the words "Rated by Attestari" and a link to attestari.ai.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: 30 days
    text: we tell account holders by email at least 30 days before it takes effect
  effective_date: Effective 2026-10-04
  governing_law:
    jurisdiction: Idaho, United States
    text: 'Governing law: the laws of the State of Idaho, without regard to its conflict-of-laws rules.'
  liability_cap:
    text: each party's total liability arising out of or relating to Attestari or these terms is limited to the fees you paid us in the twelve months before the event giving rise to the claim.
  permitted_use:
  - summary: Use verdicts in own products
    text: You may use verdicts inside your own products and workflows.
  - summary: Display grade with attribution
    text: You may display a grade in your own product with the words "Rated by Attestari" and a link to attestari.ai.
  prohibited_use:
  - summary: No redistribution or competing datasets
    text: You may not redistribute, resell, bulk-export or republish verdicts or reports to third parties, or use them to build a competing rating or dataset, unless a written agreement with us allows it.
  - summary: No volume scraping
    text: Scraping the public site at volume is not permitted; use the API.
  rate_or_usage_limits_referenced:
    text: Rate limits and fair-use limits apply as documented.
  redistribution:
    stance: prohibited
    text: You may not redistribute, resell, bulk-export or republish verdicts or reports to third parties, or use them to build a competing rating or dataset, unless a written agreement with us allows it.
  termination_notice:
    period: null
    text: You can stop using Attestari and cancel at any time.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Attestari
provenance_date: '2026-11-09'
provider_name: Attestari
provider_slug: attestari-ai
slug: attestari-ai-terms-of-service
source_date: '2026-11-09'
source_filename: attestari-ai-terms-of-service.yml
source_heading: Terms of Service
source_page: https://attestari.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Attestari\naid: attestari-ai\nurl: https://attestari.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Effective 2026-10-04\npermitted_use:\n- summary: Use verdicts in own products\n  text: You may use verdicts inside your own products and workflows.\n- summary: Display grade with attribution\n  text: You may display a grade in your own product with the words \"Rated by Attestari\" and a link to attestari.ai.\nprohibited_use:\n- summary: No redistribution or competing datasets\n  text: You may not redistribute, resell, bulk-export or republish verdicts or reports to third parties, or use\n    them to\
  \ build a competing rating or dataset, unless a written agreement with us allows it.\n- summary: No volume scraping\n  text: Scraping the public site at volume is not permitted; use the API.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: You may not redistribute, resell, bulk-export or republish verdicts or reports to third parties, or use\n    them to build a competing rating or dataset, unless a written agreement with us allows it.\nattribution:\n  required: true\n  text: You may display a grade in your own product with the words \"Rated by Attestari\" and a link to attestari.ai.\ngoverning_law:\n  jurisdiction: Idaho, United States\n  text: 'Governing law: the laws of the State of Idaho, without regard to its conflict-of-laws rules.'\nliability_cap:\n  text: each party's total liability arising out of or relating to Attestari or these terms is limited to the fees\n    you paid us in the twelve months before the event\
  \ giving rise to the claim.\ntermination_notice:\n  period: null\n  text: You can stop using Attestari and cancel at any time.\nchange_notice:\n  period: 30 days\n  text: we tell account holders by email at least 30 days before it takes effect\nrate_or_usage_limits_referenced:\n  text: Rate limits and fair-use limits apply as documented.\n"
source_yaml_url: https://artifacts.apis.io/attestari-ai/terms/attestari-ai-terms-of-service.yml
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
summary_line: 11 quoted statements, read from Attestari's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- MCP
- Security
- Compliance
- Open Source
---
