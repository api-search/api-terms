---
api_specs:
- filename: craigmbrown-com-a2a-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) A2a API
  slug: craigmbrown-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-a2a-api-openapi.yml
- filename: craigmbrown-com-bundle-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Bundle API
  slug: craigmbrown-com-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-bundle-api-openapi.yml
- filename: craigmbrown-com-discovery-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Discovery API
  slug: craigmbrown-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-discovery-api-openapi.yml
- filename: craigmbrown-com-execution-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Execution API
  slug: craigmbrown-com-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-execution-api-openapi.yml
- filename: craigmbrown-com-identity-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Identity API
  slug: craigmbrown-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-identity-api-openapi.yml
- filename: craigmbrown-com-payment-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Payment API
  slug: craigmbrown-com-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-payment-api-openapi.yml
- filename: craigmbrown-com-provider-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Provider API
  slug: craigmbrown-com-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-provider-api-openapi.yml
- filename: craigmbrown-com-utility-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Utility API
  slug: craigmbrown-com-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-utility-api-openapi.yml
- filename: craigmbrown-com-verify-us-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Verify Us API
  slug: craigmbrown-com-verify-us-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-verify-us-api-openapi.yml
- filename: craigmbrown-com-webhooks-asyncapi.json
  format: json
  label: Craig Brown (BlindOracle) Job Webhooks
  slug: craigmbrown-com-job-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/craigmbrown-com/asyncapi/craigmbrown-com-webhooks-asyncapi.json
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
    text: Material changes will be announced via the API health endpoint and website.
  effective_date: March 8, 2026
  governing_law:
    jurisdiction: State of New Jersey, USA
    text: These terms are governed by the laws of the State of New Jersey, USA , without regard to its conflict-of-laws principles
  liability_cap:
    text: In no event shall the total aggregate liability of BlindOracle and Craig M. Brown arising out of or relating to the service exceed the greater of (a) the total fees you paid to BlindOracle in the three (3) months immediately preceding the event giving rise to the claim, or (b) one hundred U.S. dollars (USD $100).
  permitted_use:
  - summary: Free discovery access
    text: 'Discovery is free: the service catalog ( GET /v1/services ), proof lookups and the key-free verifier need no payment or account'
  - summary: Agent access to paid services via x402
    text: Paid endpoints use x402 micropayments in USDC on Base L2
  prohibited_use:
  - summary: Sybil and multiple identities
    text: Create fake agent identities (Sybil attacks)
  - summary: Market manipulation
    text: Manipulate markets through wash trading or front-running
  - summary: Money laundering, terrorism financing, sanctions evasion
    text: Use the service for money laundering, terrorism financing, or sanctions evasion
  - summary: Exceeding rate limits
    text: Exceed rate limits through distributed request coordination
  rate_or_usage_limits_referenced:
    text: Trial usage is subject to standard rate limits (100 req/min)
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Craig Brown (BlindOracle)
provenance_date: '2026-11-09'
provider_name: Craig Brown (BlindOracle)
provider_slug: craigmbrown-com
slug: craigmbrown-com-terms-of-service
source_date: '2026-11-09'
source_filename: craigmbrown-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://craigmbrown.com/blindoracle/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Craig Brown (BlindOracle)\naid: craigmbrown-com\nurl: https://craigmbrown.com/blindoracle/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: March 8, 2026\npermitted_use:\n- summary: Free discovery access\n  text: 'Discovery is free: the service catalog ( GET /v1/services ), proof lookups and the key-free verifier need\n    no payment or account'\n- summary: Agent access to paid services via x402\n  text: Paid endpoints use x402 micropayments in USDC on Base L2\nprohibited_use:\n- summary: Sybil and multiple identities\n  text: Create fake agent identities (Sybil attacks)\n- summary: Market manipulation\n\
  \  text: Manipulate markets through wash trading or front-running\n- summary: Money laundering, terrorism financing, sanctions evasion\n  text: Use the service for money laundering, terrorism financing, or sanctions evasion\n- summary: Exceeding rate limits\n  text: Exceed rate limits through distributed request coordination\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: State of New Jersey, USA\n  text: These terms are governed by the laws of the State of New Jersey, USA , without regard to its conflict-of-laws\n    principles\nliability_cap:\n  text: In no event shall the total aggregate liability of BlindOracle and Craig M. Brown arising out of or relating\n    to the service exceed the greater of (a) the total fees you paid to BlindOracle in the three (3) months immediately\n    preceding the event giving rise to the claim, or (b) one\
  \ hundred U.S. dollars (USD $100).\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: Material changes will be announced via the API health endpoint and website.\nrate_or_usage_limits_referenced:\n  text: Trial usage is subject to standard rate limits (100 req/min)\n"
source_yaml_url: https://artifacts.apis.io/craigmbrown-com/terms/craigmbrown-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 10 quoted statements, read from Craig Brown (BlindOracle)'s own page on 2026-11-09.
synthetic: false
tags:
- Company
- AI Agents
- Agent Marketplace
- Security Audits
- x402
- Payments
- Blockchain
- MCP
- A2A
- Trust
---
