---
api_specs:
- filename: allratestoday-com-authentication-api-openapi.yml
  format: yaml
  label: allratestoday-com Authentication API
  slug: allratestoday-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allratestoday-com/openapi/allratestoday-com-authentication-api-openapi.yml
- filename: allratestoday-com-central-bank-rates-api-openapi.yml
  format: yaml
  label: allratestoday-com Central Bank Rates API
  slug: allratestoday-com-central-bank-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allratestoday-com/openapi/allratestoday-com-central-bank-rates-api-openapi.yml
- filename: allratestoday-com-compatibility-api-openapi.yml
  format: yaml
  label: allratestoday-com Compatibility API
  slug: allratestoday-com-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allratestoday-com/openapi/allratestoday-com-compatibility-api-openapi.yml
- filename: allratestoday-com-market-rates-api-openapi.yml
  format: yaml
  label: allratestoday-com Market Rates API
  slug: allratestoday-com-market-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allratestoday-com/openapi/allratestoday-com-market-rates-api-openapi.yml
- filename: allratestoday-com-open-endpoints-api-openapi.yml
  format: yaml
  label: allratestoday-com Open Endpoints API
  slug: allratestoday-com-open-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allratestoday-com/openapi/allratestoday-com-open-endpoints-api-openapi.yml
- filename: allratestoday-com-reference-rate-api-openapi.yml
  format: yaml
  label: allratestoday-com Reference Rate API
  slug: allratestoday-com-reference-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allratestoday-com/openapi/allratestoday-com-reference-rate-api-openapi.yml
claim_count: 14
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
    period: reasonable notice
    text: Change pricing or rate limits with reasonable notice
  effective_date: 'Last updated: November 2026'
  governing_law:
    jurisdiction: England and Wales
    text: These Terms shall be governed by and construed in accordance with the laws of England and Wales, and the courts of England and Wales shall have exclusive jurisdiction over any dispute arising from these Terms or the Services.
  liability_cap:
    text: Our total liability shall not exceed the amount you paid us in the past 12 months, or $100, whichever is greater.
  permitted_use:
  - summary: API use with a registered key
    text: 'To access our API, you must: Register for an account and obtain an API key'
  - summary: Keyless endpoints usable commercially
    text: 'Exception: the open ECB endpoint /api/open/latest/{BASE} , the drop-in compatibility endpoints under /api/compat/ and the embeddable widgets may be used commercially without a key, provided they follow section 3.4'
  - summary: Back-end and library use without link
    text: 'Other keyless use needs no link: back-end processing (invoicing, accounting and ERP synchronisation, reports, scheduled jobs), libraries and packages that pass the data to other code'
  prohibited_use:
  - summary: Competing service
    text: Use the API to build a competing service
  - summary: Free tier in commercial product
    text: Use the free tier or the keyless official-rate endpoints in a commercial product, a paid service, or a public display
  - summary: Circumventing limits
    text: Attempt to circumvent rate limits or security measures
  - summary: Reverse engineering
    text: Reverse engineer or attempt to extract source code
  - summary: Unlawful use
    text: Use the API for any illegal or unauthorized purpose
  rate_or_usage_limits_referenced:
    text: API usage is subject to rate limits based on your subscription plan
  redistribution:
    stance: conditional
    text: Resell or redistribute API data without permission
  termination_notice:
    period: without prior notice
    text: We may terminate or suspend your access to our Services immediately, without prior notice, for any reason, including breach of these Terms.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: allratestoday-com
provenance_date: '2026-11-09'
provider_name: allratestoday-com
provider_slug: allratestoday-com
slug: allratestoday-com-terms-of-service
source_date: '2026-11-09'
source_filename: allratestoday-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://allratestoday.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: allratestoday-com\naid: allratestoday-com\nurl: https://allratestoday.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: November 2026'\npermitted_use:\n- summary: API use with a registered key\n  text: 'To access our API, you must: Register for an account and obtain an API key'\n- summary: Keyless endpoints usable commercially\n  text: 'Exception: the open ECB endpoint /api/open/latest/{BASE} , the drop-in compatibility endpoints under /api/compat/\n    and the embeddable widgets may be used commercially without a key, provided they follow section 3.4'\n- summary: Back-end and library\
  \ use without link\n  text: 'Other keyless use needs no link: back-end processing (invoicing, accounting and ERP synchronisation, reports,\n    scheduled jobs), libraries and packages that pass the data to other code'\nprohibited_use:\n- summary: Competing service\n  text: Use the API to build a competing service\n- summary: Free tier in commercial product\n  text: Use the free tier or the keyless official-rate endpoints in a commercial product, a paid service, or a public\n    display\n- summary: Circumventing limits\n  text: Attempt to circumvent rate limits or security measures\n- summary: Reverse engineering\n  text: Reverse engineer or attempt to extract source code\n- summary: Unlawful use\n  text: Use the API for any illegal or unauthorized purpose\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: Resell or redistribute API data without permission\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction:\
  \ England and Wales\n  text: These Terms shall be governed by and construed in accordance with the laws of England and Wales, and the\n    courts of England and Wales shall have exclusive jurisdiction over any dispute arising from these Terms or the\n    Services.\nliability_cap:\n  text: Our total liability shall not exceed the amount you paid us in the past 12 months, or $100, whichever is\n    greater.\ntermination_notice:\n  period: without prior notice\n  text: We may terminate or suspend your access to our Services immediately, without prior notice, for any reason,\n    including breach of these Terms.\nchange_notice:\n  period: reasonable notice\n  text: Change pricing or rate limits with reasonable notice\nrate_or_usage_limits_referenced:\n  text: API usage is subject to rate limits based on your subscription plan\n"
source_yaml_url: https://artifacts.apis.io/allratestoday-com/terms/allratestoday-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 14 quoted statements, read from allratestoday-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Exchange Rates
- Data
---
