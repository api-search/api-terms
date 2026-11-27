---
api_specs:
- filename: standard-compute-completions-api-openapi.yml
  format: yaml
  label: Standard Compute Completions API
  slug: standard-compute-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-compute/openapi/standard-compute-completions-api-openapi.yml
- filename: standard-compute-healthz-api-openapi.yml
  format: yaml
  label: Standard Compute Healthz API
  slug: standard-compute-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-compute/openapi/standard-compute-healthz-api-openapi.yml
- filename: standard-compute-install-ps1-api-openapi.yml
  format: yaml
  label: Standard Compute Install.ps1 API
  slug: standard-compute-install-ps1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-compute/openapi/standard-compute-install-ps1-api-openapi.yml
- filename: standard-compute-install-sh-api-openapi.yml
  format: yaml
  label: Standard Compute Install.sh API
  slug: standard-compute-install-sh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-compute/openapi/standard-compute-install-sh-api-openapi.yml
- filename: standard-compute-messages-api-openapi.yml
  format: yaml
  label: Standard Compute Messages API
  slug: standard-compute-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-compute/openapi/standard-compute-messages-api-openapi.yml
- filename: standard-compute-models-api-openapi.yml
  format: yaml
  label: Standard Compute Models API
  slug: standard-compute-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-compute/openapi/standard-compute-models-api-openapi.yml
- filename: standard-compute-responses-api-openapi.yml
  format: yaml
  label: Standard Compute Responses API
  slug: standard-compute-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-compute/openapi/standard-compute-responses-api-openapi.yml
- filename: standard-compute-chat-completions-api-openapi.yml
  format: yaml
  label: Standard Compute Chat Completions API
  slug: standard-compute-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-compute/openapi/standard-compute-chat-completions-api-openapi.yml
claim_count: 8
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
    period: at least 14 days
    text: If we make material changes we will notify you by email or by placing a notice on the website at least 14 days before the changes take effect.
  effective_date: Updated October 25, 2026
  governing_law:
    jurisdiction: Norway
    text: These terms shall be governed by and construed in accordance with the laws of Norway, without regard to its conflict of law principles.
  liability_cap:
    text: Our total liability for any claim arising from or related to the service is limited to the amount you paid us in the 12 months preceding the claim.
  permitted_use:
  - summary: Use of service via API key with agents and OpenAI-compatible tools
    text: You receive an API key that can be used with AI agents and any OpenAI-compatible tool to send requests through our OpenAI-compatible API.
  - summary: User retains rights to prompts and outputs
    text: You retain all rights to the prompts you submit and the outputs you receive through the service.
  prohibited_use:
  - summary: Illegal or harmful content generation
    text: You may not use the service to generate content that is illegal, harmful, or violates the acceptable-use policies of the upstream model providers.
  - summary: Use of Standard Compute name/logo without permission
    text: The Standard Compute name, logo, and website content are our property and may not be used without permission.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: Where possible we will provide notice before taking action.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Standard Compute
provenance_date: '2026-11-10'
provider_name: Standard Compute
provider_slug: standard-compute
slug: standard-compute-terms-of-service
source_date: '2026-11-10'
source_filename: standard-compute-terms-of-service.yml
source_heading: Terms of Service
source_page: https://standardcompute.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Standard Compute\naid: standard-compute\nurl: https://standardcompute.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Updated October 25, 2026\npermitted_use:\n- summary: Use of service via API key with agents and OpenAI-compatible tools\n  text: You receive an API key that can be used with AI agents and any OpenAI-compatible tool to send requests through\n    our OpenAI-compatible API.\n- summary: User retains rights to prompts and outputs\n  text: You retain all rights to the prompts you submit and the outputs you receive through the service.\nprohibited_use:\n- summary: Illegal or harmful content\
  \ generation\n  text: You may not use the service to generate content that is illegal, harmful, or violates the acceptable-use\n    policies of the upstream model providers.\n- summary: Use of Standard Compute name/logo without permission\n  text: The Standard Compute name, logo, and website content are our property and may not be used without permission.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Norway\n  text: These terms shall be governed by and construed in accordance with the laws of Norway, without regard to\n    its conflict of law principles.\nliability_cap:\n  text: Our total liability for any claim arising from or related to the service is limited to the amount you paid\n    us in the 12 months preceding the claim.\ntermination_notice:\n  period: null\n  text: Where possible we will provide notice before taking action.\nchange_notice:\n\
  \  period: at least 14 days\n  text: If we make material changes we will notify you by email or by placing a notice on the website at least 14\n    days before the changes take effect.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/standard-compute/terms/standard-compute-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
summary_line: 8 quoted statements, read from Standard Compute's own page on 2026-11-10.
synthetic: false
tags:
- LLM API
- Flat-rate
- Subscription
- AI Agents
- Inference
- Model Routing
- AI Gateway
- Developer Tools
- Coding Agents
- OpenAI-Compatible
---
