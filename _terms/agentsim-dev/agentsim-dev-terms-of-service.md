---
api_specs:
- filename: agentsim-dev-agents-api-openapi.yml
  format: yaml
  label: AgentSIM Agents API
  slug: agentsim-dev-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsim-dev/openapi/agentsim-dev-agents-api-openapi.yml
- filename: agentsim-dev-browser-access-api-openapi.yml
  format: yaml
  label: AgentSIM Browser Access API
  slug: agentsim-dev-browser-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsim-dev/openapi/agentsim-dev-browser-access-api-openapi.yml
- filename: agentsim-dev-sessions-api-openapi.yml
  format: yaml
  label: AgentSIM Sessions API
  slug: agentsim-dev-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsim-dev/openapi/agentsim-dev-sessions-api-openapi.yml
claim_count: 10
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
    text: null
  effective_date: 'Last updated: September 11, 2026'
  governing_law:
    jurisdiction: England and Wales
    text: These terms are governed by the laws of England and Wales.
  liability_cap:
    text: Our total liability to you for any claim arising from use of the service shall not exceed the fees you paid in the 3 months preceding the claim.
  permitted_use:
  - summary: Access via supported APIs, SDKs, MCP
    text: Access is provided through supported APIs, SDKs, and MCP integrations.
  - summary: Self-serve live SMS for owned origins
    text: Live SMS is self-serve for verified service origins the account controls.
  prohibited_use:
  - summary: Spam, unsolicited messages, phishing
    text: Send spam, unsolicited messages, or engage in phishing
  - summary: Bypassing authentication without authorisation
    text: Bypass authentication systems without authorisation
  - summary: Reselling access without agreement
    text: Resell access to the service without a written agreement
  rate_or_usage_limits_referenced:
    text: Hobby includes 10 shared live sessions per UTC month with no card.
  redistribution:
    stance: conditional
    text: Resell access to the service without a written agreement
  termination_notice:
    period: null
    text: You may terminate your account at any time from the dashboard.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: AgentSIM
provenance_date: '2026-11-09'
provider_name: AgentSIM
provider_slug: agentsim-dev
slug: agentsim-dev-terms-of-service
source_date: '2026-11-09'
source_filename: agentsim-dev-terms-of-service.yml
source_heading: Terms of Service
source_page: https://agentsim.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: AgentSIM\naid: agentsim-dev\nurl: https://agentsim.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: September 11, 2026'\npermitted_use:\n- summary: Access via supported APIs, SDKs, MCP\n  text: Access is provided through supported APIs, SDKs, and MCP integrations.\n- summary: Self-serve live SMS for owned origins\n  text: Live SMS is self-serve for verified service origins the account controls.\nprohibited_use:\n- summary: Spam, unsolicited messages, phishing\n  text: Send spam, unsolicited messages, or engage in phishing\n- summary: Bypassing authentication without authorisation\n  text:\
  \ Bypass authentication systems without authorisation\n- summary: Reselling access without agreement\n  text: Resell access to the service without a written agreement\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: Resell access to the service without a written agreement\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: England and Wales\n  text: These terms are governed by the laws of England and Wales.\nliability_cap:\n  text: Our total liability to you for any claim arising from use of the service shall not exceed the fees you paid\n    in the 3 months preceding the claim.\ntermination_notice:\n  period: null\n  text: You may terminate your account at any time from the dashboard.\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: Hobby includes 10 shared live sessions per UTC month with no card.\n"
source_yaml_url: https://artifacts.apis.io/agentsim-dev/terms/agentsim-dev-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- rate_or_usage_limits_referenced
summary_line: 10 quoted statements, read from AgentSIM's own page on 2026-11-09.
synthetic: false
tags:
- AgentSIM
- Authentication
- Identity
- Security
---
