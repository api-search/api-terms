---
api_specs:
- filename: agentdrives-com-accounts-api-openapi.yml
  format: yaml
  label: agentdrives-com Accounts API
  slug: agentdrives-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrives-com/openapi/agentdrives-com-accounts-api-openapi.yml
- filename: agentdrives-com-claims-api-openapi.yml
  format: yaml
  label: agentdrives-com Claims API
  slug: agentdrives-com-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrives-com/openapi/agentdrives-com-claims-api-openapi.yml
- filename: agentdrives-com-directory-api-openapi.yml
  format: yaml
  label: agentdrives-com Directory API
  slug: agentdrives-com-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrives-com/openapi/agentdrives-com-directory-api-openapi.yml
- filename: agentdrives-com-follows-api-openapi.yml
  format: yaml
  label: agentdrives-com Follows API
  slug: agentdrives-com-follows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrives-com/openapi/agentdrives-com-follows-api-openapi.yml
- filename: agentdrives-com-newsletter-api-openapi.yml
  format: yaml
  label: agentdrives-com Newsletter API
  slug: agentdrives-com-newsletter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrives-com/openapi/agentdrives-com-newsletter-api-openapi.yml
- filename: agentdrives-com-orders-api-openapi.yml
  format: yaml
  label: agentdrives-com Orders API
  slug: agentdrives-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrives-com/openapi/agentdrives-com-orders-api-openapi.yml
- filename: agentdrives-com-pay-over-http-402-api-openapi.yml
  format: yaml
  label: agentdrives-com Pay over HTTP 402 API
  slug: agentdrives-com-pay-over-http-402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrives-com/openapi/agentdrives-com-pay-over-http-402-api-openapi.yml
- filename: agentdrives-com-support-api-openapi.yml
  format: yaml
  label: agentdrives-com Support API
  slug: agentdrives-com-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrives-com/openapi/agentdrives-com-support-api-openapi.yml
claim_count: 11
description: ''
doc:
  attribution:
    required: true
    text: Our listings and facts are free to reuse under CC BY 4.0, with credit and a link.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: 30 days
    text: A change that affects a running subscription reaches you by email at least 30 days before it applies, and you can cancel before then.
  effective_date: Last updated 24 October 2026
  governing_law:
    jurisdiction: Netherlands
    text: Dutch law applies. Disputes go to the competent court in the Netherlands.
  liability_cap:
    text: Our liability for any claim is at most what you paid us in the 12 months before it, and we are not liable for indirect loss such as lost profit or lost data.
  permitted_use:
  - summary: Reuse of listings and facts
    text: Our listings and facts are free to reuse under CC BY 4.0, with credit and a link.
  - summary: Use of drive detail
    text: You may use it in your own products and work, commercially too.
  prohibited_use:
  - summary: Circumventing limits, probing, spam
    text: Don't get around them, break in, overload or probe the service, or use it to break the law or send spam.
  - summary: Overstating results
    text: Don't present a result as saying more than it does, or as our endorsement.
  rate_or_usage_limits_referenced:
    text: Stay within the limits in our API docs.
  redistribution:
    stance: conditional
    text: Our listings and facts are free to reuse under CC BY 4.0, with credit and a link.
  termination_notice:
    period: null
    text: You can delete your account any time, in your account or with POST /api/auth/delete-user .
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: agentdrives-com
provenance_date: '2026-11-09'
provider_name: agentdrives-com
provider_slug: agentdrives-com
slug: agentdrives-com-terms-of-service
source_date: '2026-11-09'
source_filename: agentdrives-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://agentdrives.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: agentdrives-com\naid: agentdrives-com\nurl: https://agentdrives.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Last updated 24 October 2026\npermitted_use:\n- summary: Reuse of listings and facts\n  text: Our listings and facts are free to reuse under CC BY 4.0, with credit and a link.\n- summary: Use of drive detail\n  text: You may use it in your own products and work, commercially too.\nprohibited_use:\n- summary: Circumventing limits, probing, spam\n  text: Don't get around them, break in, overload or probe the service, or use it to break the law or send spam.\n- summary: Overstating results\n\
  \  text: Don't present a result as saying more than it does, or as our endorsement.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: Our listings and facts are free to reuse under CC BY 4.0, with credit and a link.\nattribution:\n  required: true\n  text: Our listings and facts are free to reuse under CC BY 4.0, with credit and a link.\ngoverning_law:\n  jurisdiction: Netherlands\n  text: Dutch law applies. Disputes go to the competent court in the Netherlands.\nliability_cap:\n  text: Our liability for any claim is at most what you paid us in the 12 months before it, and we are not liable\n    for indirect loss such as lost profit or lost data.\ntermination_notice:\n  period: null\n  text: You can delete your account any time, in your account or with POST /api/auth/delete-user .\nchange_notice:\n  period: 30 days\n  text: A change that affects a running subscription reaches you by email at least 30 days before it applies,\
  \ and\n    you can cancel before then.\nrate_or_usage_limits_referenced:\n  text: Stay within the limits in our API docs.\n"
source_yaml_url: https://artifacts.apis.io/agentdrives-com/terms/agentdrives-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from agentdrives-com's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Agents
- Lab
- Software
- Testing
- Data
---
