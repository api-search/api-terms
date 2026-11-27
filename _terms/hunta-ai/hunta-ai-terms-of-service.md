---
api_specs:
- filename: hunta-ai-admin-api-openapi.yml
  format: yaml
  label: hunta-ai Admin API
  slug: hunta-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunta-ai/openapi/hunta-ai-admin-api-openapi.yml
- filename: hunta-ai-candidates-api-openapi.yml
  format: yaml
  label: hunta-ai Candidates API
  slug: hunta-ai-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunta-ai/openapi/hunta-ai-candidates-api-openapi.yml
- filename: hunta-ai-errata-api-openapi.yml
  format: yaml
  label: hunta-ai Errata API
  slug: hunta-ai-errata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunta-ai/openapi/hunta-ai-errata-api-openapi.yml
- filename: hunta-ai-export-api-openapi.yml
  format: yaml
  label: hunta-ai Export API
  slug: hunta-ai-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunta-ai/openapi/hunta-ai-export-api-openapi.yml
- filename: hunta-ai-facts-api-openapi.yml
  format: yaml
  label: hunta-ai Facts API
  slug: hunta-ai-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunta-ai/openapi/hunta-ai-facts-api-openapi.yml
- filename: hunta-ai-memories-api-openapi.yml
  format: yaml
  label: hunta-ai Memories API
  slug: hunta-ai-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunta-ai/openapi/hunta-ai-memories-api-openapi.yml
- filename: hunta-ai-metrics-api-openapi.yml
  format: yaml
  label: hunta-ai Metrics API
  slug: hunta-ai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunta-ai/openapi/hunta-ai-metrics-api-openapi.yml
- filename: hunta-ai-reckon-api-openapi.yml
  format: yaml
  label: hunta-ai Reckon API
  slug: hunta-ai-reckon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunta-ai/openapi/hunta-ai-reckon-api-openapi.yml
- filename: hunta-ai-reconcile-api-openapi.yml
  format: yaml
  label: hunta-ai Reconcile API
  slug: hunta-ai-reconcile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunta-ai/openapi/hunta-ai-reconcile-api-openapi.yml
- filename: hunta-ai-whoami-api-openapi.yml
  format: yaml
  label: hunta-ai Whoami API
  slug: hunta-ai-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunta-ai/openapi/hunta-ai-whoami-api-openapi.yml
claim_count: 9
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
    text: material changes will be notified via the console or email with reasonable notice.
  effective_date: 22 July 2026
  governing_law:
    jurisdiction: England and Wales
    text: England and Wales, and its courts have exclusive jurisdiction.
  liability_cap:
    text: our total liability under these terms is capped at the fees you paid in the 12 months before the claim.
  permitted_use:
  - summary: Use of metered APIs and web console per pricing page
    text: Hunta services are provided as metered APIs and a web console.
  - summary: Customer owns content
    text: Content you or your agents store ("memory content") is yours.
  prohibited_use:
  - summary: Unlawful content or use
    text: No unlawful content or use; no attempts to breach tenant isolation or attack the service
  - summary: Reselling raw service
    text: no reselling of the raw service without agreement.
  rate_or_usage_limits_referenced:
    text: Free-tier allowances hard-cap; paid tiers meter overage at published rates.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: You may leave at any time and export your data via the API. We may suspend accounts for abuse or non-payment (with notice where practicable).
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: hunta-ai
provenance_date: '2026-11-09'
provider_name: hunta-ai
provider_slug: hunta-ai
slug: hunta-ai-terms-of-service
source_date: '2026-11-09'
source_filename: hunta-ai-terms-of-service.yml
source_heading: Terms of Service
source_page: https://hunta.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: hunta-ai\naid: hunta-ai\nurl: https://hunta.ai/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 22 July 2026\npermitted_use:\n- summary: Use of metered APIs and web console per pricing page\n  text: Hunta services are provided as metered APIs and a web console.\n- summary: Customer owns content\n  text: Content you or your agents store (\"memory content\") is yours.\nprohibited_use:\n- summary: Unlawful content or use\n  text: No unlawful content or use; no attempts to breach tenant isolation or attack the service\n- summary: Reselling raw service\n  text: no reselling of the raw service without agreement.\n\
  caching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: England and Wales\n  text: England and Wales, and its courts have exclusive jurisdiction.\nliability_cap:\n  text: our total liability under these terms is capped at the fees you paid in the 12 months before the claim.\ntermination_notice:\n  period: null\n  text: You may leave at any time and export your data via the API. We may suspend accounts for abuse or non-payment\n    (with notice where practicable).\nchange_notice:\n  period: null\n  text: material changes will be notified via the console or email with reasonable notice.\nrate_or_usage_limits_referenced:\n  text: Free-tier allowances hard-cap; paid tiers meter overage at published rates.\n"
source_yaml_url: https://artifacts.apis.io/hunta-ai/terms/hunta-ai-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from hunta-ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Memory
- MCP
- Attestable
---
