---
api_specs:
- filename: overview
  format: yaml
  label: Rightsline Rights API
  slug: rights-api
  spec_type: Postman
  url: https://www.postman.com/kinlaneapi/rightsline/overview
- filename: postman.yaml
  format: yaml
  label: Rightsline Royalties API
  slug: royalties-api
  spec_type: Postman
  url: https://postman.rightsline.com/
- filename: rightsline-availability-api-openapi.yml
  format: yaml
  label: Rightsline Availability API
  slug: rightsline-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightsline/openapi/rightsline-availability-api-openapi.yml
- filename: rightsline-catalog-api-openapi.yml
  format: yaml
  label: Rightsline Catalog API
  slug: rightsline-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightsline/openapi/rightsline-catalog-api-openapi.yml
- filename: rightsline-contacts-api-openapi.yml
  format: yaml
  label: Rightsline Contacts API
  slug: rightsline-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightsline/openapi/rightsline-contacts-api-openapi.yml
- filename: rightsline-lists-api-openapi.yml
  format: yaml
  label: Rightsline Lists API
  slug: rightsline-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightsline/openapi/rightsline-lists-api-openapi.yml
- filename: rightsline-rights-api-openapi.yml
  format: yaml
  label: Rightsline Rights API
  slug: rightsline-rights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightsline/openapi/rightsline-rights-api-openapi.yml
- filename: rightsline-royalties-api-openapi.yml
  format: yaml
  label: Rightsline Royalties API
  slug: rightsline-royalties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightsline/openapi/rightsline-royalties-api-openapi.yml
- filename: rightsline-templates-api-openapi.yml
  format: yaml
  label: Rightsline Templates API
  slug: rightsline-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightsline/openapi/rightsline-templates-api-openapi.yml
- filename: rightsline-workflows-api-openapi.yml
  format: yaml
  label: Rightsline Workflows API
  slug: rightsline-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightsline/openapi/rightsline-workflows-api-openapi.yml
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
    text: As the AI Features change, Rightsline may update this AI Addendum, and by continuing to use the AI Features after any such update, Customer agrees to and is bound by the updated version
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Customer enables AI features
    text: AI Features are disabled by default and may be enabled only by a Customer tenant administrator, who may also grant access to individual users.
  - summary: Customer retains data rights
    text: Customer retains all right, title and interest, including all intellectual property rights, in and to Customer Data;
  prohibited_use:
  - summary: No competing products or model training with outputs
    text: Customer may not use the AI Features or any Outputs to develop or improve any product or service that competes with the Model Providers or Rightsline.
  - summary: No probing or reverse engineering
    text: Customer may not probe, scan or otherwise test the vulnerability of the AI Features, or decompile, distill, jailbreak, subject the AI Features to prompt injection or another adversarial attack, reverse engineer or disassemble the AI Features
  rate_or_usage_limits_referenced:
    text: Rightsline may implement token limits, throttling, temporary suspension or other usage controls in its sole discretion.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: This AI Addendum continues in force until the Agreement expires or is terminated.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Rightsline
provenance_date: '2026-11-10'
provider_name: Rightsline
provider_slug: rightsline
slug: rightsline-terms-of-service
source_date: '2026-11-10'
source_filename: rightsline-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.rightsline.com/ai-addendum/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Rightsline\naid: rightsline\nurl: https://www.rightsline.com/ai-addendum/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Customer enables AI features\n  text: AI Features are disabled by default and may be enabled only by a Customer tenant administrator, who may\n    also grant access to individual users.\n- summary: Customer retains data rights\n  text: Customer retains all right, title and interest, including all intellectual property rights, in and to Customer\n    Data;\nprohibited_use:\n- summary: No competing products or model training with outputs\n  text: Customer may\
  \ not use the AI Features or any Outputs to develop or improve any product or service that competes\n    with the Model Providers or Rightsline.\n- summary: No probing or reverse engineering\n  text: Customer may not probe, scan or otherwise test the vulnerability of the AI Features, or decompile, distill,\n    jailbreak, subject the AI Features to prompt injection or another adversarial attack, reverse engineer or disassemble\n    the AI Features\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: This AI Addendum continues in force until the Agreement expires or is terminated.\nchange_notice:\n  period: null\n  text: As the AI Features change, Rightsline may update this AI Addendum, and by continuing to use the AI Features\n    after any such update,\
  \ Customer agrees to and is bound by the updated version\nrate_or_usage_limits_referenced:\n  text: Rightsline may implement token limits, throttling, temporary suspension or other usage controls in its sole\n    discretion.\n"
source_yaml_url: https://artifacts.apis.io/rightsline/terms/rightsline-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 7 quoted statements, read from Rightsline's own page on 2026-11-10.
synthetic: false
tags:
- Content Management
- Entertainment
- Media
- Rights Management
- Royalties
---
