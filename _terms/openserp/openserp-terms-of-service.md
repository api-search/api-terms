---
api_specs:
- filename: openserp-docs-api-openapi.yml
  format: yaml
  label: OpenSERP Docs API
  slug: openserp-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openserp/openapi/openserp-docs-api-openapi.yml
- filename: openserp-health-api-openapi.yml
  format: yaml
  label: OpenSERP Health API
  slug: openserp-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openserp/openapi/openserp-health-api-openapi.yml
- filename: openserp-mega-api-openapi.yml
  format: yaml
  label: OpenSERP Mega API
  slug: openserp-mega-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openserp/openapi/openserp-mega-api-openapi.yml
- filename: openserp-search-api-openapi.yml
  format: yaml
  label: OpenSERP Search API
  slug: openserp-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openserp/openapi/openserp-search-api-openapi.yml
- filename: openserp-stats-api-openapi.yml
  format: yaml
  label: OpenSERP Stats API
  slug: openserp-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openserp/openapi/openserp-stats-api-openapi.yml
claim_count: 14
description: ''
doc:
  attribution:
    required: true
    source: https://github.com/karust/openserp/blob/main/LICENSE
    text: The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: We will give reasonable advance notice of material changes by email or a prominent website notice and state when they take effect.
  effective_date: 'Last updated: June 25, 2026'
  governing_law:
    jurisdiction: England and Wales
    text: These Terms are governed by the laws of England and Wales.
  liability_cap:
    text: OUR TOTAL LIABILITY SHALL NOT EXCEED THE AMOUNT YOU PAID US IN THE 12 MONTHS PRECEDING THE CLAIM.
  permitted_use:
  - summary: Use of search results API
    text: OpenSERP provides a search engine results API that allows programmatic access to web search results from multiple search engines.
  - source: https://github.com/karust/openserp/blob/main/LICENSE
    summary: use, copy, modify, distribute, sell copies
    text: to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software
  prohibited_use:
  - summary: Unlawful use
    text: Use the Service for any unlawful purpose
  - summary: Circumventing rate limits
    text: Attempt to circumvent rate limits or security measures
  - summary: Unauthorized reselling
    text: Resell or redistribute API access without authorization
  - summary: Scraping personal data
    text: Use the Service to scrape, harvest, or collect personal data of individuals
  - summary: Disrupting infrastructure
    text: Interfere with or disrupt the Service infrastructure
  rate_or_usage_limits_referenced:
    text: Exceed documented rate limits (currently 60 requests per minute per API key)
  redistribution:
    stance: prohibited
    text: Resell or redistribute API access without authorization
  termination_notice:
    period: null
    text: You may close your account at any time
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: OpenSERP
provenance_date: '2026-11-10'
provider_name: OpenSERP
provider_slug: openserp
slug: openserp-terms-of-service
source_date: '2026-11-10'
source_filename: openserp-terms-of-service.yml
source_heading: Terms of Service
source_page: https://openserp.org/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: OpenSERP\naid: openserp\nurl: https://openserp.org/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://github.com/karust/openserp/blob/main/LICENSE\n  - https://openserp.org/terms/\neffective_date: 'Last updated: June 25, 2026'\npermitted_use:\n- summary: Use of search results API\n  text: OpenSERP provides a search engine results API that allows programmatic access to web search results from\n    multiple search engines.\n- summary: use, copy, modify, distribute, sell copies\n  text: to deal in the Software without restriction, including without limitation the rights to use, copy, modify,\n    merge,\
  \ publish, distribute, sublicense, and/or sell copies of the Software\n  source: https://github.com/karust/openserp/blob/main/LICENSE\nprohibited_use:\n- summary: Unlawful use\n  text: Use the Service for any unlawful purpose\n- summary: Circumventing rate limits\n  text: Attempt to circumvent rate limits or security measures\n- summary: Unauthorized reselling\n  text: Resell or redistribute API access without authorization\n- summary: Scraping personal data\n  text: Use the Service to scrape, harvest, or collect personal data of individuals\n- summary: Disrupting infrastructure\n  text: Interfere with or disrupt the Service infrastructure\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: Resell or redistribute API access without authorization\nattribution:\n  required: true\n  text: The above copyright notice and this permission notice shall be included in all copies or substantial portions\n    of the Software.\n  source:\
  \ https://github.com/karust/openserp/blob/main/LICENSE\ngoverning_law:\n  jurisdiction: England and Wales\n  text: These Terms are governed by the laws of England and Wales.\nliability_cap:\n  text: OUR TOTAL LIABILITY SHALL NOT EXCEED THE AMOUNT YOU PAID US IN THE 12 MONTHS PRECEDING THE CLAIM.\ntermination_notice:\n  period: null\n  text: You may close your account at any time\nchange_notice:\n  period: null\n  text: We will give reasonable advance notice of material changes by email or a prominent website notice and state\n    when they take effect.\nrate_or_usage_limits_referenced:\n  text: Exceed documented rate limits (currently 60 requests per minute per API key)\n"
source_yaml_url: https://artifacts.apis.io/openserp/terms/openserp-terms-of-service.yml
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
summary_line: 14 quoted statements, read from OpenSERP's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Search
- SERP
- Web Scraping
- Content Extraction
- AI Grounding
- Rank Tracking
- Open Source
- Developer Tools
---
