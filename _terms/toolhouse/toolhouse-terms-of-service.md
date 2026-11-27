---
api_specs:
- filename: toolhouse-agent-runs-api-openapi.yml
  format: yaml
  label: Toolhouse Agent Runs API
  slug: toolhouse-agent-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolhouse/openapi/toolhouse-agent-runs-api-openapi.yml
- filename: toolhouse-api-keys-api-openapi.yml
  format: yaml
  label: Toolhouse API Keys API
  slug: toolhouse-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolhouse/openapi/toolhouse-api-keys-api-openapi.yml
- filename: toolhouse-backoffice-api-openapi.yml
  format: yaml
  label: Toolhouse Backoffice API
  slug: toolhouse-backoffice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolhouse/openapi/toolhouse-backoffice-api-openapi.yml
- filename: toolhouse-logs-api-openapi.yml
  format: yaml
  label: Toolhouse Logs API
  slug: toolhouse-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolhouse/openapi/toolhouse-logs-api-openapi.yml
- filename: toolhouse-metrics-api-openapi.yml
  format: yaml
  label: Toolhouse Metrics API
  slug: toolhouse-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolhouse/openapi/toolhouse-metrics-api-openapi.yml
- filename: toolhouse-sdk-api-api-openapi.yml
  format: yaml
  label: Toolhouse SDK API
  slug: toolhouse-sdk-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolhouse/openapi/toolhouse-sdk-api-api-openapi.yml
- filename: toolhouse-user-api-api-openapi.yml
  format: yaml
  label: Toolhouse User API
  slug: toolhouse-user-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolhouse/openapi/toolhouse-user-api-api-openapi.yml
claim_count: 10
description: ''
doc:
  attribution:
    required: false
    text: Unless specifically required by third-party license terms, you are not required to provide attribution for Licensed Content.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: thirty (30) days
    text: Material changes will be effective thirty (30) days after posting notice on the Platform or sending notice to your registered email address
  effective_date: Last updated on May 28th, 2025
  governing_law:
    jurisdiction: Delaware, United States
    text: These Terms shall be governed by and construed in accordance with the laws of the State of Delaware, without giving effect to any principles of conflicts of law.
  liability_cap:
    text: OUR TOTAL LIABILITY TO YOU FOR ALL CLAIMS SHALL NOT EXCEED THE AMOUNT YOU PAID TO US IN THE TWELVE (12) MONTHS PRECEDING THE CLAIM, OR ONE HUNDRED DOLLARS ($100), WHICHEVER IS GREATER.
  permitted_use:
  - summary: Platform access for building agents and applications
    text: Toolhouse provides a platform for users to access various tools and services for building agents and applications.
  - summary: Licensed Content use, including commercial purposes
    text: 'to use Licensed Content obtained through the Platform''s web search, web scraping, and similar data retrieval tools for:'
  prohibited_use:
  - summary: Automated access except via APIs
    text: Use automated systems to access the Platform except through provided APIs
  - summary: AI model training with platform data or outputs
    text: Using any outputs, results, data, or information obtained from the Platform (including Licensed Content) as training data for AI Models
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: conditional
    text: Redistribute Licensed Content without express written permission from Toolhouse and/or applicable license partners
  termination_notice:
    period: null
    text: We may suspend or terminate your access to the Platform immediately, without notice and without liability, for any reason
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Toolhouse
provenance_date: '2026-11-10'
provider_name: Toolhouse
provider_slug: toolhouse
slug: toolhouse-terms-of-service
source_date: '2026-11-10'
source_filename: toolhouse-terms-of-service.yml
source_heading: Terms of Service
source_page: https://toolhouse.ai/en/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Toolhouse\naid: toolhouse\nurl: https://toolhouse.ai/en/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Last updated on May 28th, 2025\npermitted_use:\n- summary: Platform access for building agents and applications\n  text: Toolhouse provides a platform for users to access various tools and services for building agents and applications.\n- summary: Licensed Content use, including commercial purposes\n  text: 'to use Licensed Content obtained through the Platform''s web search, web scraping, and similar data retrieval\n    tools for:'\nprohibited_use:\n- summary: Automated access except via APIs\n  text:\
  \ Use automated systems to access the Platform except through provided APIs\n- summary: AI model training with platform data or outputs\n  text: Using any outputs, results, data, or information obtained from the Platform (including Licensed Content)\n    as training data for AI Models\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: Redistribute Licensed Content without express written permission from Toolhouse and/or applicable license\n    partners\nattribution:\n  required: false\n  text: Unless specifically required by third-party license terms, you are not required to provide attribution for\n    Licensed Content.\ngoverning_law:\n  jurisdiction: Delaware, United States\n  text: These Terms shall be governed by and construed in accordance with the laws of the State of Delaware, without\n    giving effect to any principles of conflicts of law.\nliability_cap:\n  text: OUR TOTAL LIABILITY TO YOU FOR ALL CLAIMS SHALL NOT\
  \ EXCEED THE AMOUNT YOU PAID TO US IN THE TWELVE (12)\n    MONTHS PRECEDING THE CLAIM, OR ONE HUNDRED DOLLARS ($100), WHICHEVER IS GREATER.\ntermination_notice:\n  period: null\n  text: We may suspend or terminate your access to the Platform immediately, without notice and without liability,\n    for any reason\nchange_notice:\n  period: thirty (30) days\n  text: Material changes will be effective thirty (30) days after posting notice on the Platform or sending notice\n    to your registered email address\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/toolhouse/terms/toolhouse-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
summary_line: 10 quoted statements, read from Toolhouse's own page on 2026-11-10.
synthetic: false
tags:
- Agent Infrastructure
- AI Agents
- AI Workers
- Backend-as-a-Service
- MCP
- MCP Discovery
- RAG
- Tools
- Workers API
---
