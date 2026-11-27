---
api_specs:
- filename: replicas-analytics-api-openapi.yml
  format: yaml
  label: Replicas Analytics API
  slug: replicas-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-analytics-api-openapi.yml
- filename: replicas-api-keys-api-openapi.yml
  format: yaml
  label: Replicas API Keys API
  slug: replicas-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-api-keys-api-openapi.yml
- filename: replicas-automation-api-openapi.yml
  format: yaml
  label: Replicas Automation API
  slug: replicas-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-automation-api-openapi.yml
- filename: replicas-credentials-api-openapi.yml
  format: yaml
  label: Replicas Credentials API
  slug: replicas-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-credentials-api-openapi.yml
- filename: replicas-downloads-api-openapi.yml
  format: yaml
  label: Replicas Downloads API
  slug: replicas-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-downloads-api-openapi.yml
- filename: replicas-environments-api-openapi.yml
  format: yaml
  label: Replicas Environments API
  slug: replicas-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-environments-api-openapi.yml
- filename: replicas-google-search-console-api-openapi.yml
  format: yaml
  label: Replicas Google Search Console API
  slug: replicas-google-search-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-google-search-console-api-openapi.yml
- filename: replicas-preview-api-openapi.yml
  format: yaml
  label: Replicas Preview API
  slug: replicas-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-preview-api-openapi.yml
- filename: replicas-profile-api-openapi.yml
  format: yaml
  label: Replicas Profile API
  slug: replicas-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-profile-api-openapi.yml
- filename: replicas-replica-api-openapi.yml
  format: yaml
  label: Replicas Replica API
  slug: replicas-replica-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-replica-api-openapi.yml
- filename: replicas-repository-api-openapi.yml
  format: yaml
  label: Replicas Repository API
  slug: replicas-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-repository-api-openapi.yml
- filename: replicas-slack-api-openapi.yml
  format: yaml
  label: Replicas Slack API
  slug: replicas-slack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-slack-api-openapi.yml
- filename: replicas-terminal-api-openapi.yml
  format: yaml
  label: Replicas Terminal API
  slug: replicas-terminal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-terminal-api-openapi.yml
claim_count: 13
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
    text: we will notify you via email or through the Service prior to the changes taking effect.
  effective_date: 'Last updated: October 25, 2026'
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: Our total liability shall not exceed the amount you paid us in the twelve (12) months prior to the event giving rise to the liability.
  permitted_use:
  - summary: Programmatic access via sanctioned channels
    text: 'Programmatic, scripted, or automated access to the Service is permitted only through one of the following sanctioned channels:'
  - summary: Public REST API with API key
    text: The public Replicas REST API, authenticated using an API key issued from your organization’s settings.
  - summary: Automations feature
    text: The Automations feature, configured from your organization’s settings.
  prohibited_use:
  - summary: Unlawful or damaging use
    text: You agree not to use the Service for any unlawful purpose or in any way that could damage, disable, overburden, or impair the Service.
  - summary: Cryptocurrency mining
    text: Cryptocurrency mining or similar resource-intensive operations not related to software development
  - summary: Distributing malware
    text: Distributing malware, viruses, or other harmful code
  - summary: Headless browser automation of interactive surfaces
    text: Using headless browsers, browser-automation frameworks, or recorded sessions to drive the Dashboard, Slack, Linear, or GitHub integrations.
  - summary: Cron/CI wrapping of CLI
    text: Wrapping the Replicas CLI in cron jobs, CI pipelines, or other automated runners in order to create or interact with workspaces without human action.
  - summary: Routing programmatic use around metering
    text: Routing programmatic workloads through interactive surfaces in order to avoid the metered billing that applies to API and Automations usage.
  rate_or_usage_limits_referenced:
    text: Each billing period includes usage up to that amount.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: We may terminate or suspend your account immediately, without prior notice, for any reason, including breach of these Terms.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Replicas
provenance_date: '2026-11-10'
provider_name: Replicas
provider_slug: replicas
slug: replicas-terms-of-service
source_date: '2026-11-10'
source_filename: replicas-terms-of-service.yml
source_heading: Terms of Service
source_page: https://replicas.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Replicas\naid: replicas\nurl: https://replicas.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: October 25, 2026'\npermitted_use:\n- summary: Programmatic access via sanctioned channels\n  text: 'Programmatic, scripted, or automated access to the Service is permitted only through one of the following\n    sanctioned channels:'\n- summary: Public REST API with API key\n  text: The public Replicas REST API, authenticated using an API key issued from your organization’s settings.\n- summary: Automations feature\n  text: The Automations feature, configured from your organization’s settings.\n\
  prohibited_use:\n- summary: Unlawful or damaging use\n  text: You agree not to use the Service for any unlawful purpose or in any way that could damage, disable, overburden,\n    or impair the Service.\n- summary: Cryptocurrency mining\n  text: Cryptocurrency mining or similar resource-intensive operations not related to software development\n- summary: Distributing malware\n  text: Distributing malware, viruses, or other harmful code\n- summary: Headless browser automation of interactive surfaces\n  text: Using headless browsers, browser-automation frameworks, or recorded sessions to drive the Dashboard, Slack,\n    Linear, or GitHub integrations.\n- summary: Cron/CI wrapping of CLI\n  text: Wrapping the Replicas CLI in cron jobs, CI pipelines, or other automated runners in order to create or interact\n    with workspaces without human action.\n- summary: Routing programmatic use around metering\n  text: Routing programmatic workloads through interactive surfaces in order to avoid the\
  \ metered billing that applies\n    to API and Automations usage.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: Our total liability shall not exceed the amount you paid us in the twelve (12) months prior to the event\n    giving rise to the liability.\ntermination_notice:\n  period: null\n  text: We may terminate or suspend your account immediately, without prior notice, for any reason, including breach\n    of these Terms.\nchange_notice:\n  period: null\n  text: we will notify you via email or through the Service prior to the changes taking effect.\nrate_or_usage_limits_referenced:\n  text: Each billing period includes usage up to that amount.\n"
source_yaml_url: https://artifacts.apis.io/replicas/terms/replicas-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 13 quoted statements, read from Replicas's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Coding Agents
- Developer Tools
- Automation
- Cloud Workspaces
- MCP
- DevOps
---
