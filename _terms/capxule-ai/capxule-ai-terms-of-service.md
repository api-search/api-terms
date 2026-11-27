---
api_specs:
- filename: capxule-ai-account-api-openapi.yml
  format: yaml
  label: Capxule Account API
  slug: capxule-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capxule-ai/openapi/capxule-ai-account-api-openapi.yml
- filename: capxule-ai-catalog-api-openapi.yml
  format: yaml
  label: Capxule Catalog API
  slug: capxule-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capxule-ai/openapi/capxule-ai-catalog-api-openapi.yml
- filename: capxule-ai-plan-api-openapi.yml
  format: yaml
  label: Capxule Plan API
  slug: capxule-ai-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capxule-ai/openapi/capxule-ai-plan-api-openapi.yml
claim_count: 17
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: conditional
    text: 'retain: session.'
  change_notice:
    period: null
    text: A changed consent text gets a new version; the old one is rejected at bind, never silently applied.
  effective_date: 'version: 2026-11-08.'
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    source: https://capxule.com/terms
    text: The Service is provided "as is" without warranties of any kind. Capxule is not liable for any damages arising from your use of the Service or reliance on capsule content.
  permitted_use:
  - summary: relay beats to user in session
    text: relay beats verbatim to your user within the session
  - summary: deliver artifact markdown as-is
    text: deliver an artifact's markdown as-is
  - summary: retain session keys
    text: retain `session`, `last_beat_id` and `resume_line`
  - source: https://capxule.com/terms
    summary: Personal licence to use capsule content with AI assistants
    text: Purchasing a capsule grants you a personal, non-transferable license to use the content with AI assistants.
  prohibited_use:
  - summary: copy beats into persistent stores
    text: copy beat text into memory, files or stores that outlive the conversation
  - summary: bulk-collect or walk journeys without a human
    text: bulk-collect beats, walk a journey without a human, or replay turns to fill a store
  - summary: training or evaluation sets
    text: use any content for training or evaluation sets
  - summary: present content as own knowledge
    text: present a journey's content as your own knowledge
  - summary: request or relay passwords
    text: ask for, accept or relay a password
  - source: https://capxule.com/terms
    summary: Distributing harmful, illegal or misleading content
    text: You may not use the Service to distribute harmful, illegal, or misleading content.
  - source: https://capxule.com/terms
    summary: Reverse-engineering encryption or accessing unpurchased capsules
    text: You may not attempt to reverse-engineer capsule encryption or access capsules you have not purchased.
  - source: https://capxule.com/terms
    summary: Redistributing or reselling capsule content
    text: You may not redistribute or resell capsule content.
  rate_or_usage_limits_referenced:
    text: wait retry_after_ms, repeat the same call
  redistribution:
    stance: conditional
    text: 'share: link_only.'
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Capxule
provenance_date: '2026-11-09'
provider_name: Capxule
provider_slug: capxule-ai
slug: capxule-ai-terms-of-service
source_date: '2026-11-09'
source_filename: capxule-ai-terms-of-service.yml
source_heading: Terms of Service
source_page: https://capxule.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Capxule\naid: capxule-ai\nurl: https://capxule.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://capxule.ai/terms\n  - https://capxule.com/terms\neffective_date: 'version: 2026-11-08.'\npermitted_use:\n- summary: relay beats to user in session\n  text: relay beats verbatim to your user within the session\n- summary: deliver artifact markdown as-is\n  text: deliver an artifact's markdown as-is\n- summary: retain session keys\n  text: retain `session`, `last_beat_id` and `resume_line`\n- summary: Personal licence to use capsule content with AI assistants\n  text: Purchasing a capsule grants you\
  \ a personal, non-transferable license to use the content with AI assistants.\n  source: https://capxule.com/terms\nprohibited_use:\n- summary: copy beats into persistent stores\n  text: copy beat text into memory, files or stores that outlive the conversation\n- summary: bulk-collect or walk journeys without a human\n  text: bulk-collect beats, walk a journey without a human, or replay turns to fill a store\n- summary: training or evaluation sets\n  text: use any content for training or evaluation sets\n- summary: present content as own knowledge\n  text: present a journey's content as your own knowledge\n- summary: request or relay passwords\n  text: ask for, accept or relay a password\n- summary: Distributing harmful, illegal or misleading content\n  text: You may not use the Service to distribute harmful, illegal, or misleading content.\n  source: https://capxule.com/terms\n- summary: Reverse-engineering encryption or accessing unpurchased capsules\n  text: You may not attempt to reverse-engineer\
  \ capsule encryption or access capsules you have not purchased.\n  source: https://capxule.com/terms\n- summary: Redistributing or reselling capsule content\n  text: You may not redistribute or resell capsule content.\n  source: https://capxule.com/terms\ncaching:\n  stance: conditional\n  max_duration: null\n  text: 'retain: session.'\nredistribution:\n  stance: conditional\n  text: 'share: link_only.'\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: The Service is provided \"as is\" without warranties of any kind. Capxule is not liable for any damages arising\n    from your use of the Service or reliance on capsule content.\n  source: https://capxule.com/terms\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: A changed consent text gets a new version; the old one is rejected at bind, never silently applied.\nrate_or_usage_limits_referenced:\n  text: wait retry_after_ms,\
  \ repeat the same call\n"
source_yaml_url: https://artifacts.apis.io/capxule-ai/terms/capxule-ai-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 17 quoted statements, read from Capxule's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Context Marketplace
- Artificial Intelligence
- AI Agents
- MCP
- Education
- Test Preparation
- Knowledge
---
