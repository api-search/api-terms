---
api_specs:
- filename: postscript-subscribers-api-openapi.yml
  format: yaml
  label: Postscript Subscribers API
  slug: postscript-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postscript/openapi/postscript-subscribers-api-openapi.yml
- filename: postscript-events-api-openapi.yml
  format: yaml
  label: Postscript Events API
  slug: postscript-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postscript/openapi/postscript-events-api-openapi.yml
- filename: postscript-keywords-api-openapi.yml
  format: yaml
  label: Postscript Keywords API
  slug: postscript-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postscript/openapi/postscript-keywords-api-openapi.yml
- filename: postscript-messages-api-openapi.yml
  format: yaml
  label: Postscript Messages API
  slug: postscript-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postscript/openapi/postscript-messages-api-openapi.yml
- filename: postscript-webhooks-api-openapi.yml
  format: yaml
  label: Postscript Webhooks API
  slug: postscript-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postscript/openapi/postscript-webhooks-api-openapi.yml
- filename: postscript-compliance-api-openapi.yml
  format: yaml
  label: Postscript Compliance API
  slug: postscript-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postscript/openapi/postscript-compliance-api-openapi.yml
- filename: postscript-identity-api-openapi.yml
  format: yaml
  label: Postscript Identity API
  slug: postscript-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postscript/openapi/postscript-identity-api-openapi.yml
claim_count: 15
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
    text: Postscript may update these Terms at any time, in its sole discretion. Postscript will notify you of changes to these Terms by posting the changes to the Postscript website, by email, or through other communications.
  effective_date: 'Last Updated: December 15, 2025'
  governing_law:
    jurisdiction: Delaware (for arbitration)
    text: Except as otherwise provided herein, the arbitrator will apply the substantive laws of Delaware, without regard to its conflict of laws rules.
  liability_cap:
    source: https://postscript.io/api-terms-of-service
    text: POSTSCRIPT’S TOTAL CUMULATIVE LIABILITY TO YOU FOR ALL CLAIMS RELATING TO THE API OR THESE API TERMS WILL NOT EXCEED $500 (USD).
  permitted_use:
  - summary: License to use services for own marketing
    text: Postscript grants you a limited, revocable, personal, non-sublicensable, non-transferable, non-exclusive license to use the Postscript Services solely for your own marketing and promotional activities
  - source: https://postscript.io/api-terms-of-service
    summary: Limited API license for authorized Developer Apps
    text: Postscript grants you a limited, revocable, personal, non-sublicensable, non-transferable, non-exclusive license to use and make calls to the API solely for the purpose of developing, implementing, and distributing a Developer App authorized by Postscript
  prohibited_use:
  - summary: Developing ML models or competing products using services
    text: Access the Postscript Services to build a competitive product or service, or to develop machine learning models or related technology.
  - summary: Reverse engineering and modification
    text: Reverse engineer, decompile, disassemble, decode, or otherwise attempt to derive or determine the source code of the Postscript Services
  - summary: Reselling or transferring services
    text: Sell, transfer, lease, sublicense, loan, distribute, or otherwise transfer to third parties the Postscript Services or any portion thereof
  - summary: Benchmarking or monitoring
    text: Use or access the Postscript Services to monitor the availability, performance, or functionality of the Postscript Services or any portion thereof, or for any similar benchmarking purposes
  - source: https://postscript.io/api-terms-of-service
    summary: Reverse engineering, cloning, or benchmarking the API
    text: clone or substantially replicate the API; remove any proprietary notices or confidentiality notices from the API or any portion of it; modify, translate, reverse engineer, disassemble, reconstruct, decompile, or create derivative works of the API
  - source: https://postscript.io/api-terms-of-service
    summary: Bypassing API limits or security
    text: bypass or circumvent any API technical restrictions or security measures, including limitations on API calls
  - source: https://postscript.io/api-terms-of-service
    summary: Developer App primarily migrating Customers off Postscript
    text: develop a Developer App whose primary purpose is to migrate Customers off of Postscript
  rate_or_usage_limits_referenced:
    text: Attempt to gain unauthorized access to, or disrupt the integrity, performance, or security of the Postscript Services, including by circumventing any rate limits or restrictions
  redistribution:
    stance: prohibited
    text: Sell, transfer, lease, sublicense, loan, distribute, or otherwise transfer to third parties the Postscript Services or any portion thereof
  termination_notice:
    period: null
    text: Postscript may immediately limit, terminate, or suspend your access to the Postscript Services, or terminate these Terms, without notice, for any reason, at any time
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Postscript
provenance_date: '2026-11-10'
provider_name: Postscript
provider_slug: postscript
slug: postscript-terms-of-service
source_date: '2026-11-10'
source_filename: postscript-terms-of-service.yml
source_heading: Terms of Service
source_page: https://postscript.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Postscript\naid: postscript\nurl: https://postscript.io/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\n  sources:\n  - https://postscript.io/api-terms-of-service\n  - https://postscript.io/terms-of-service\neffective_date: 'Last Updated: December 15, 2025'\npermitted_use:\n- summary: License to use services for own marketing\n  text: Postscript grants you a limited, revocable, personal, non-sublicensable, non-transferable, non-exclusive\n    license to use the Postscript Services solely for your own marketing and promotional activities\n- summary: Limited API license for authorized Developer\
  \ Apps\n  text: Postscript grants you a limited, revocable, personal, non-sublicensable, non-transferable, non-exclusive\n    license to use and make calls to the API solely for the purpose of developing, implementing, and distributing\n    a Developer App authorized by Postscript\n  source: https://postscript.io/api-terms-of-service\nprohibited_use:\n- summary: Developing ML models or competing products using services\n  text: Access the Postscript Services to build a competitive product or service, or to develop machine learning\n    models or related technology.\n- summary: Reverse engineering and modification\n  text: Reverse engineer, decompile, disassemble, decode, or otherwise attempt to derive or determine the source\n    code of the Postscript Services\n- summary: Reselling or transferring services\n  text: Sell, transfer, lease, sublicense, loan, distribute, or otherwise transfer to third parties the Postscript\n    Services or any portion thereof\n- summary: Benchmarking or\
  \ monitoring\n  text: Use or access the Postscript Services to monitor the availability, performance, or functionality of the\n    Postscript Services or any portion thereof, or for any similar benchmarking purposes\n- summary: Reverse engineering, cloning, or benchmarking the API\n  text: clone or substantially replicate the API; remove any proprietary notices or confidentiality notices from\n    the API or any portion of it; modify, translate, reverse engineer, disassemble, reconstruct, decompile, or create\n    derivative works of the API\n  source: https://postscript.io/api-terms-of-service\n- summary: Bypassing API limits or security\n  text: bypass or circumvent any API technical restrictions or security measures, including limitations on API calls\n  source: https://postscript.io/api-terms-of-service\n- summary: Developer App primarily migrating Customers off Postscript\n  text: develop a Developer App whose primary purpose is to migrate Customers off of Postscript\n  source: https://postscript.io/api-terms-of-service\n\
  caching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: Sell, transfer, lease, sublicense, loan, distribute, or otherwise transfer to third parties the Postscript\n    Services or any portion thereof\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Delaware (for arbitration)\n  text: Except as otherwise provided herein, the arbitrator will apply the substantive laws of Delaware, without\n    regard to its conflict of laws rules.\nliability_cap:\n  text: POSTSCRIPT’S TOTAL CUMULATIVE LIABILITY TO YOU FOR ALL CLAIMS RELATING TO THE API OR THESE API TERMS WILL\n    NOT EXCEED $500 (USD).\n  source: https://postscript.io/api-terms-of-service\ntermination_notice:\n  period: null\n  text: Postscript may immediately limit, terminate, or suspend your access to the Postscript Services, or terminate\n    these Terms, without notice, for any reason, at any time\nchange_notice:\n  period: null\n  text: Postscript\
  \ may update these Terms at any time, in its sole discretion. Postscript will notify you of changes\n    to these Terms by posting the changes to the Postscript website, by email, or through other communications.\nrate_or_usage_limits_referenced:\n  text: Attempt to gain unauthorized access to, or disrupt the integrity, performance, or security of the Postscript\n    Services, including by circumventing any rate limits or restrictions\n"
source_yaml_url: https://artifacts.apis.io/postscript/terms/postscript-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 15 quoted statements, read from Postscript's own page on 2026-11-10.
synthetic: false
tags:
- SMS
- Marketing
- Messaging
- E-Commerce
- Shopify
- RCS
- Subscribers
- Webhook
- Compliance
---
