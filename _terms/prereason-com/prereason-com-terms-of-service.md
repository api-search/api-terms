---
api_specs:
- filename: prereason-com-agent-access-api-openapi.yml
  format: yaml
  label: prereason-com Agent access API
  slug: prereason-com-agent-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prereason-com/openapi/prereason-com-agent-access-api-openapi.yml
- filename: prereason-com-company-briefings-api-openapi.yml
  format: yaml
  label: prereason-com Company Briefings API
  slug: prereason-com-company-briefings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prereason-com/openapi/prereason-com-company-briefings-api-openapi.yml
- filename: prereason-com-context-api-openapi.yml
  format: yaml
  label: prereason-com Context API
  slug: prereason-com-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prereason-com/openapi/prereason-com-context-api-openapi.yml
- filename: prereason-com-metrics-api-openapi.yml
  format: yaml
  label: prereason-com Metrics API
  slug: prereason-com-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prereason-com/openapi/prereason-com-metrics-api-openapi.yml
- filename: prereason-com-short-urls-api-openapi.yml
  format: yaml
  label: prereason-com Short URLs API
  slug: prereason-com-short-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prereason-com/openapi/prereason-com-short-urls-api-openapi.yml
- filename: prereason-com-system-api-openapi.yml
  format: yaml
  label: prereason-com System API
  slug: prereason-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prereason-com/openapi/prereason-com-system-api-openapi.yml
- filename: prereason-com-treasury-holdings-api-openapi.yml
  format: yaml
  label: prereason-com Treasury Holdings API
  slug: prereason-com-treasury-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prereason-com/openapi/prereason-com-treasury-holdings-api-openapi.yml
- filename: prereason-com-webhooks-api-openapi.yml
  format: yaml
  label: prereason-com Webhooks API
  slug: prereason-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prereason-com/openapi/prereason-com-webhooks-api-openapi.yml
claim_count: 16
description: ''
doc:
  attribution:
    required: true
    text: When displaying data obtained through the Service in public-facing applications, you must provide reasonable attribution to PreReason.
  caching:
    max_duration: null
    stance: conditional
    text: Cache responses according to our caching guidelines
  change_notice:
    period: null
    text: Material changes will be communicated via email or prominent notice.
  effective_date: '2025-01-01'
  governing_law:
    jurisdiction: United States
    text: These Terms are governed by and construed in accordance with the laws of the United States.
  liability_cap:
    text: Our total liability is limited to the fees you paid in the preceding 12 months
  permitted_use:
  - summary: API use for personal or commercial projects
    text: Use the API for personal or commercial projects
  - summary: Build tools for own use
    text: Build applications and tools for your own use with our data
  - summary: Share derived insights with attribution
    text: Share derived insights with attribution to PreReason
  - summary: 'Business plan: show output in own product'
    text: A Business subscription includes a licence, while it is active, to show PreReason's output (briefings, metrics or parts of them) to the users of a product you own and operate.
  prohibited_use:
  - summary: No resale or redistribution of output
    text: Resell, sublicense or redistribute the Service's output (briefings, metrics or any part of them)
  - summary: No rate-limit circumvention
    text: Circumvent or attempt to bypass rate limits
  - summary: No scraping or bulk download beyond normal use
    text: Scrape or bulk download data beyond normal API usage
  - summary: No reverse engineering
    text: Reverse engineer or decompile the Service
  rate_or_usage_limits_referenced:
    text: Rate limits vary by subscription tier (Free, Basic, Pro, Enterprise)
  redistribution:
    stance: prohibited
    text: Resell, sublicense or redistribute the Service's output (briefings, metrics or any part of them), whether you get it by subscription or pay for it per call through x402 or MPP, or store it to offer it to others, unless a written licence with PreReason allows it.
  termination_notice:
    period: null
    text: You may terminate your account at any time by canceling your subscription through the dashboard or contacting support.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: prereason-com
provenance_date: '2026-11-10'
provider_name: prereason-com
provider_slug: prereason-com
slug: prereason-com-terms-of-service
source_date: '2026-11-10'
source_filename: prereason-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.prereason.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: prereason-com\naid: prereason-com\nurl: https://www.prereason.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: '2025-01-01'\npermitted_use:\n- summary: API use for personal or commercial projects\n  text: Use the API for personal or commercial projects\n- summary: Build tools for own use\n  text: Build applications and tools for your own use with our data\n- summary: Share derived insights with attribution\n  text: Share derived insights with attribution to PreReason\n- summary: 'Business plan: show output in own product'\n  text: A Business subscription includes a licence, while it is active, to show\
  \ PreReason's output (briefings, metrics\n    or parts of them) to the users of a product you own and operate.\nprohibited_use:\n- summary: No resale or redistribution of output\n  text: Resell, sublicense or redistribute the Service's output (briefings, metrics or any part of them)\n- summary: No rate-limit circumvention\n  text: Circumvent or attempt to bypass rate limits\n- summary: No scraping or bulk download beyond normal use\n  text: Scrape or bulk download data beyond normal API usage\n- summary: No reverse engineering\n  text: Reverse engineer or decompile the Service\ncaching:\n  stance: conditional\n  max_duration: null\n  text: Cache responses according to our caching guidelines\nredistribution:\n  stance: prohibited\n  text: Resell, sublicense or redistribute the Service's output (briefings, metrics or any part of them), whether\n    you get it by subscription or pay for it per call through x402 or MPP, or store it to offer it to others, unless\n    a written licence with\
  \ PreReason allows it.\nattribution:\n  required: true\n  text: When displaying data obtained through the Service in public-facing applications, you must provide reasonable\n    attribution to PreReason.\ngoverning_law:\n  jurisdiction: United States\n  text: These Terms are governed by and construed in accordance with the laws of the United States.\nliability_cap:\n  text: Our total liability is limited to the fees you paid in the preceding 12 months\ntermination_notice:\n  period: null\n  text: You may terminate your account at any time by canceling your subscription through the dashboard or contacting\n    support.\nchange_notice:\n  period: null\n  text: Material changes will be communicated via email or prominent notice.\nrate_or_usage_limits_referenced:\n  text: Rate limits vary by subscription tier (Free, Basic, Pro, Enterprise)\n"
source_yaml_url: https://artifacts.apis.io/prereason-com/terms/prereason-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 16 quoted statements, read from prereason-com's own page on 2026-11-10.
synthetic: false
tags:
- Finance
- Markets
- Artificial Intelligence
- Data
- MCP
---
