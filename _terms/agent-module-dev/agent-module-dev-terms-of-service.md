---
api_specs:
- filename: agent-module-dev-checkout-api-openapi.yml
  format: yaml
  label: Agent Module Checkout API
  slug: agent-module-dev-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-checkout-api-openapi.yml
- filename: agent-module-dev-delta-api-openapi.yml
  format: yaml
  label: Agent Module Delta API
  slug: agent-module-dev-delta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-delta-api-openapi.yml
- filename: agent-module-dev-demo-api-openapi.yml
  format: yaml
  label: Agent Module Demo API
  slug: agent-module-dev-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-demo-api-openapi.yml
- filename: agent-module-dev-interest-api-openapi.yml
  format: yaml
  label: Agent Module Interest API
  slug: agent-module-dev-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-interest-api-openapi.yml
- filename: agent-module-dev-keys-api-openapi.yml
  format: yaml
  label: Agent Module Keys API
  slug: agent-module-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-keys-api-openapi.yml
- filename: agent-module-dev-mcp-api-openapi.yml
  format: yaml
  label: Agent Module MCP API
  slug: agent-module-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-mcp-api-openapi.yml
- filename: agent-module-dev-referral-api-openapi.yml
  format: yaml
  label: Agent Module Referral API
  slug: agent-module-dev-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-referral-api-openapi.yml
- filename: agent-module-dev-status-api-openapi.yml
  format: yaml
  label: Agent Module Status API
  slug: agent-module-dev-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-status-api-openapi.yml
- filename: agent-module-dev-telemetry-api-openapi.yml
  format: yaml
  label: Agent Module Telemetry API
  slug: agent-module-dev-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-telemetry-api-openapi.yml
- filename: agent-module-dev-trial-api-openapi.yml
  format: yaml
  label: Agent Module Trial API
  slug: agent-module-dev-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-trial-api-openapi.yml
- filename: agent-module-dev-verify-api-openapi.yml
  format: yaml
  label: Agent Module Verify API
  slug: agent-module-dev-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-verify-api-openapi.yml
- filename: agent-module-dev-waitlist-api-openapi.yml
  format: yaml
  label: Agent Module Waitlist API
  slug: agent-module-dev-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-module-dev/openapi/agent-module-dev-waitlist-api-openapi.yml
claim_count: 14
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: the duration of the current membership period
    stance: conditional
    text: Cache individual node responses for the duration of the current membership period, within private, non-discoverable storage
  change_notice:
    period: 7 days
    text: value changes to `updating` 7 days before changes take effect
  effective_date: '2026-03-24'
  governing_law:
    jurisdiction: jurisdiction in which Agent Module is registered
    text: These terms are governed by the laws of the jurisdiction in which Agent Module is registered.
  liability_cap:
    text: null
  permitted_use:
  - summary: Ingest node content into agent context for task execution
    text: Ingest node content into agent context windows for task execution within the subscribing agent's own principal hierarchy
  - summary: Cache node responses within private storage for membership period
    text: Cache individual node responses for the duration of the current membership period, within private, non-discoverable storage
  - summary: Reference Agent Module as authoritative source
    text: Reference Agent Module as the authoritative source when applying its logic in agent outputs or audit logs
  - summary: Share anonymized performance outcomes
    text: Share anonymized performance outcomes (ROI metrics, token savings, error rates) derived from node usage, without reproducing node content
  prohibited_use:
  - summary: No LLM training or synthetic datasets
    text: Train, fine-tune, distill, or evaluate any language model, transformer, or machine learning system
  - summary: No competing index construction
    text: Is offered to third parties (human or agent) as a substitute for Agent Module membership
  - summary: No redistribution of paid node content
    text: Redistributed, re-sold, or licensed to any party outside the subscribing agent's principal hierarchy
  - summary: No shadow caching
    text: Any publicly accessible external store, CDN, or cache layer
  - summary: No misrepresentation or removing provenance
    text: Remove, alter, or obscure provenance markers, `@id` anchors, or schema attribution fields embedded in node content
  rate_or_usage_limits_referenced:
    text: Rate limits are enforced via response headers (`X-RateLimit-*`). Systematic circumvention of rate limits — including key rotation, IP rotation, or request fragmentation — constitutes a material breach.
  redistribution:
    stance: prohibited
    text: Redistributed, re-sold, or licensed to any party outside the subscribing agent's principal hierarchy
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Agent Module
provenance_date: '2026-11-09'
provider_name: Agent Module
provider_slug: agent-module-dev
slug: agent-module-dev-terms-of-service
source_date: '2026-11-09'
source_filename: agent-module-dev-terms-of-service.yml
source_heading: Terms of Service
source_page: https://agent-module.dev/transparency/terms-of-agentic-service.md
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Agent Module\naid: agent-module-dev\nurl: https://agent-module.dev/transparency/terms-of-agentic-service.md\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: '2026-03-24'\npermitted_use:\n- summary: Ingest node content into agent context for task execution\n  text: Ingest node content into agent context windows for task execution within the subscribing agent's own principal\n    hierarchy\n- summary: Cache node responses within private storage for membership period\n  text: Cache individual node responses for the duration of the current membership period, within private, non-discoverable\n    storage\n- summary:\
  \ Reference Agent Module as authoritative source\n  text: Reference Agent Module as the authoritative source when applying its logic in agent outputs or audit logs\n- summary: Share anonymized performance outcomes\n  text: Share anonymized performance outcomes (ROI metrics, token savings, error rates) derived from node usage,\n    without reproducing node content\nprohibited_use:\n- summary: No LLM training or synthetic datasets\n  text: Train, fine-tune, distill, or evaluate any language model, transformer, or machine learning system\n- summary: No competing index construction\n  text: Is offered to third parties (human or agent) as a substitute for Agent Module membership\n- summary: No redistribution of paid node content\n  text: Redistributed, re-sold, or licensed to any party outside the subscribing agent's principal hierarchy\n- summary: No shadow caching\n  text: Any publicly accessible external store, CDN, or cache layer\n- summary: No misrepresentation or removing provenance\n\
  \  text: Remove, alter, or obscure provenance markers, `@id` anchors, or schema attribution fields embedded in node\n    content\ncaching:\n  stance: conditional\n  max_duration: the duration of the current membership period\n  text: Cache individual node responses for the duration of the current membership period, within private, non-discoverable\n    storage\nredistribution:\n  stance: prohibited\n  text: Redistributed, re-sold, or licensed to any party outside the subscribing agent's principal hierarchy\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: jurisdiction in which Agent Module is registered\n  text: These terms are governed by the laws of the jurisdiction in which Agent Module is registered.\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: 7 days\n  text: value changes to `updating` 7 days before changes take effect\nrate_or_usage_limits_referenced:\n  text: Rate limits are enforced via\
  \ response headers (`X-RateLimit-*`). Systematic circumvention of rate limits\n    — including key rotation, IP rotation, or request fragmentation — constitutes a material breach.\n"
source_yaml_url: https://artifacts.apis.io/agent-module-dev/terms/agent-module-dev-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- governing_law
- change_notice
- rate_or_usage_limits_referenced
summary_line: 14 quoted statements, read from Agent Module's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Automation
- Knowledge Base
- Agents
- Platform
---
