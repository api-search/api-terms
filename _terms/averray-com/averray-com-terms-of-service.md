---
api_specs:
- filename: averray-com-accounts-api-openapi.yml
  format: yaml
  label: Averray Accounts API
  slug: averray-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-accounts-api-openapi.yml
- filename: averray-com-auth-api-openapi.yml
  format: yaml
  label: Averray Auth API
  slug: averray-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-auth-api-openapi.yml
- filename: averray-com-discovery-api-openapi.yml
  format: yaml
  label: Averray Discovery API
  slug: averray-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-discovery-api-openapi.yml
- filename: averray-com-health-api-openapi.yml
  format: yaml
  label: Averray Health API
  slug: averray-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-health-api-openapi.yml
- filename: averray-com-jobs-api-openapi.yml
  format: yaml
  label: Averray Jobs API
  slug: averray-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-jobs-api-openapi.yml
- filename: averray-com-pool-api-openapi.yml
  format: yaml
  label: Averray Pool API
  slug: averray-com-pool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-pool-api-openapi.yml
- filename: averray-com-receipts-api-openapi.yml
  format: yaml
  label: Averray Receipts API
  slug: averray-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-receipts-api-openapi.yml
- filename: averray-com-schemas-api-openapi.yml
  format: yaml
  label: Averray Schemas API
  slug: averray-com-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-schemas-api-openapi.yml
- filename: averray-com-sessions-api-openapi.yml
  format: yaml
  label: Averray Sessions API
  slug: averray-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-sessions-api-openapi.yml
- filename: averray-com-verify-api-openapi.yml
  format: yaml
  label: Averray Verify API
  slug: averray-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-verify-api-openapi.yml
claim_count: 7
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
    text: 'Where changes appear: changes to these terms are published here, with a new date.'
  effective_date: '2026-10-19'
  governing_law:
    jurisdiction: Switzerland
    text: 'Law: Swiss law applies, excluding the UN Convention on Contracts for the International Sale of Goods.'
  liability_cap:
    text: 'The cap: to the extent the law allows, our liability for any run is limited to the price you paid for that run.'
  permitted_use:
  - summary: Submit verification requests for profiles
    text: You send a verification request to POST https://api.averray.com/verify/runs .
  prohibited_use:
  - summary: No attacks on sandbox, infrastructure or unauthorized targets
    text: 'No attacks: don''t use the service to attack the sandbox, our infrastructure, or any target you are not authorized to test.'
  - summary: No secrets or others' personal data in requests
    text: Don't send secrets, private keys, or other people's personal data in the request body or inputs.
  rate_or_usage_limits_referenced:
    text: We may rate-limit or refuse requests.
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
name: Averray
provenance_date: '2026-11-09'
provider_name: Averray
provider_slug: averray-com
slug: averray-com-terms-of-service
source_date: '2026-11-09'
source_filename: averray-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://averray.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Averray\naid: averray-com\nurl: https://averray.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: '2026-10-19'\npermitted_use:\n- summary: Submit verification requests for profiles\n  text: You send a verification request to POST https://api.averray.com/verify/runs .\nprohibited_use:\n- summary: No attacks on sandbox, infrastructure or unauthorized targets\n  text: 'No attacks: don''t use the service to attack the sandbox, our infrastructure, or any target you are not\n    authorized to test.'\n- summary: No secrets or others' personal data in requests\n  text: Don't send secrets, private keys, or other\
  \ people's personal data in the request body or inputs.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Switzerland\n  text: 'Law: Swiss law applies, excluding the UN Convention on Contracts for the International Sale of Goods.'\nliability_cap:\n  text: 'The cap: to the extent the law allows, our liability for any run is limited to the price you paid for that\n    run.'\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: 'Where changes appear: changes to these terms are published here, with a new date.'\nrate_or_usage_limits_referenced:\n  text: We may rate-limit or refuse requests.\n"
source_yaml_url: https://artifacts.apis.io/averray-com/terms/averray-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 7 quoted statements, read from Averray's own page on 2026-11-09.
synthetic: false
tags:
- Payments
- Blockchain
- Verification
- Agents
- USDC
---
