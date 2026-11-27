---
api_specs:
- filename: fastino-labs-anthropic-compat-api-openapi.yml
  format: yaml
  label: Fastino Labs Anthropic Compat API
  slug: fastino-labs-anthropic-compat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastino-labs/openapi/fastino-labs-anthropic-compat-api-openapi.yml
- filename: fastino-labs-inference-api-openapi.yml
  format: yaml
  label: Fastino Labs Inference API
  slug: fastino-labs-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastino-labs/openapi/fastino-labs-inference-api-openapi.yml
- filename: fastino-labs-inference-history-api-openapi.yml
  format: yaml
  label: Fastino Labs Inference History API
  slug: fastino-labs-inference-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastino-labs/openapi/fastino-labs-inference-history-api-openapi.yml
- filename: fastino-labs-openai-compat-api-openapi.yml
  format: yaml
  label: Fastino Labs Openai Compat API
  slug: fastino-labs-openai-compat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastino-labs/openapi/fastino-labs-openai-compat-api-openapi.yml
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
    period: 30 days' notice
    text: Material changes will be communicated via the Fastino platform or by email to registered account holders with 30 days' notice.
  effective_date: August 6, 2026
  governing_law:
    jurisdiction: Delaware, United States
    text: These Terms shall be governed by and construed in accordance with the laws of the State of Delaware, United States, without regard to conflict of law principles.
  liability_cap:
    text: Fastino's aggregate liability to you for any and all claims arising out of or related to these Terms or your use of the platform shall not exceed the greater of (a) the total fees paid by you to Fastino, Inc. in the twelve (12) months immediately preceding the event giving rise to the claim, or (b) one hundred U.S. dollars ($100).
  permitted_use:
  - summary: Use of platform for fine-tuning and related services
    text: Fastino is an AI/ML platform for fine-tuning small language models. Our services include dataset generation, model training, evaluation, deployment, and related tools.
  prohibited_use:
  - summary: Using outputs to train competing models
    text: Use platform outputs — including inference responses, generated datasets, model weights, or evaluation data — to train, fine-tune, distill, or otherwise improve models or services that compete with Fastino, Inc..
  - summary: Scraping or systematic copying of outputs
    text: Programmatically extract, scrape, harvest, or systematically copy platform outputs, model responses, or metadata outside normal, authorized API use.
  - summary: Circumventing rate or credit limits
    text: Create multiple accounts, rotate credentials, use proxies, or employ any other method to evade or circumvent credit limits, rate limits, usage quotas, or billing controls.
  rate_or_usage_limits_referenced:
    text: Fastino, Inc. enforces credit-based rate limits on inference usage. Credit limits vary by plan and reset on a daily basis at the team's configured reset time
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: 30 days' notice
    text: We may suspend or terminate your access to the platform at any time for violation of these terms — including the prohibited uses described in Section 4 — or for any other reason with 30 days' notice.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Fastino Labs
provenance_date: '2026-11-09'
provider_name: Fastino Labs
provider_slug: fastino-labs
slug: fastino-labs-terms-of-service
source_date: '2026-11-09'
source_filename: fastino-labs-terms-of-service.yml
source_heading: Terms of Service
source_page: https://agent.fastino.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Fastino Labs\naid: fastino-labs\nurl: https://agent.fastino.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: August 6, 2026\npermitted_use:\n- summary: Use of platform for fine-tuning and related services\n  text: Fastino is an AI/ML platform for fine-tuning small language models. Our services include dataset generation,\n    model training, evaluation, deployment, and related tools.\nprohibited_use:\n- summary: Using outputs to train competing models\n  text: Use platform outputs — including inference responses, generated datasets, model weights, or evaluation data\n    — to train, fine-tune, distill,\
  \ or otherwise improve models or services that compete with Fastino, Inc..\n- summary: Scraping or systematic copying of outputs\n  text: Programmatically extract, scrape, harvest, or systematically copy platform outputs, model responses, or\n    metadata outside normal, authorized API use.\n- summary: Circumventing rate or credit limits\n  text: Create multiple accounts, rotate credentials, use proxies, or employ any other method to evade or circumvent\n    credit limits, rate limits, usage quotas, or billing controls.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Delaware, United States\n  text: These Terms shall be governed by and construed in accordance with the laws of the State of Delaware, United\n    States, without regard to conflict of law principles.\nliability_cap:\n  text: Fastino's aggregate liability to you for any and all\
  \ claims arising out of or related to these Terms or\n    your use of the platform shall not exceed the greater of (a) the total fees paid by you to Fastino, Inc. in\n    the twelve (12) months immediately preceding the event giving rise to the claim, or (b) one hundred U.S. dollars\n    ($100).\ntermination_notice:\n  period: 30 days' notice\n  text: We may suspend or terminate your access to the platform at any time for violation of these terms — including\n    the prohibited uses described in Section 4 — or for any other reason with 30 days' notice.\nchange_notice:\n  period: 30 days' notice\n  text: Material changes will be communicated via the Fastino platform or by email to registered account holders\n    with 30 days' notice.\nrate_or_usage_limits_referenced:\n  text: Fastino, Inc. enforces credit-based rate limits on inference usage. Credit limits vary by plan and reset\n    on a daily basis at the team's configured reset time\n"
source_yaml_url: https://artifacts.apis.io/fastino-labs/terms/fastino-labs-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from Fastino Labs's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Small Language Models
- Fine-Tuning
- Inference
- Named Entity Recognition
- Information Extraction
- LLM
- Agents
- PII Detection
- Model Training
- Foundation Models
---
