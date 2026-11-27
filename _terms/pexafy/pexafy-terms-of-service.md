---
api_specs:
- filename: pexafy-collections-api-openapi.yml
  format: yaml
  label: Pexafy Collections API
  slug: pexafy-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexafy/openapi/pexafy-collections-api-openapi.yml
- filename: pexafy-facets-api-openapi.yml
  format: yaml
  label: Pexafy Facets API
  slug: pexafy-facets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexafy/openapi/pexafy-facets-api-openapi.yml
- filename: pexafy-photos-api-openapi.yml
  format: yaml
  label: Pexafy Photos API
  slug: pexafy-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexafy/openapi/pexafy-photos-api-openapi.yml
- filename: pexafy-search-api-openapi.yml
  format: yaml
  label: Pexafy Search API
  slug: pexafy-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexafy/openapi/pexafy-search-api-openapi.yml
- filename: pexafy-usage-api-openapi.yml
  format: yaml
  label: Pexafy Usage API
  slug: pexafy-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexafy/openapi/pexafy-usage-api-openapi.yml
claim_count: 14
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: 24 hours
    stance: conditional
    text: Cache API responses to serve them in place of live API calls beyond a reasonable period (max 24 hours for search results)
  change_notice:
    period: null
    text: We will notify you by email or via an in-app notice.
  effective_date: 'Last updated: October 15, 2026'
  governing_law:
    jurisdiction: France
    text: These Terms are governed by the laws of France. Disputes shall be subject to the exclusive jurisdiction of the courts of Paris, France.
  liability_cap:
    text: TO THE MAXIMUM EXTENT PERMITTED BY LAW, PEXAFY SHALL NOT BE LIABLE FOR INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, OR PUNITIVE DAMAGES, OR ANY LOSS OF DATA, REVENUE, OR PROFITS.
  permitted_use:
  - summary: Use of search API and website per plan
    text: By accessing or using the Pexafy image search API and website (the "Service"), you agree to be bound by these Terms of Service
  - summary: Records kept for audit or research
    text: Keeping records of API requests and responses for audit, provenance or research reproducibility is permitted, provided they are not used to provide a search service or to redistribute photos.
  prohibited_use:
  - summary: Scraping or redistributing search index
    text: Scrape, copy, or redistribute our search index or database
  - summary: Reselling raw API data
    text: Resell raw API data to third parties as a competing search service
  - summary: Reverse engineering AI models
    text: Reverse engineer or attempt to extract our AI models or vector encodings
  - summary: Sharing API keys
    text: Share API keys between multiple users or organizations without an appropriate plan
  - summary: Circumventing rate limits
    text: Attempt to circumvent rate limiting through multiple accounts
  rate_or_usage_limits_referenced:
    text: API usage is subject to the limits of your subscription plan (requests per month, rate per minute).
  redistribution:
    stance: prohibited
    text: Scrape, copy, or redistribute our search index or database
  termination_notice:
    period: null
    text: We may suspend or terminate your account if you violate these Terms
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Pexafy
provenance_date: '2026-11-10'
provider_name: Pexafy
provider_slug: pexafy
slug: pexafy-terms-of-service
source_date: '2026-11-10'
source_filename: pexafy-terms-of-service.yml
source_heading: Terms of Service
source_page: https://pexafy.com/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Pexafy\naid: pexafy\nurl: https://pexafy.com/legal/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: October 15, 2026'\npermitted_use:\n- summary: Use of search API and website per plan\n  text: By accessing or using the Pexafy image search API and website (the \"Service\"), you agree to be bound by\n    these Terms of Service\n- summary: Records kept for audit or research\n  text: Keeping records of API requests and responses for audit, provenance or research reproducibility is permitted,\n    provided they are not used to provide a search service or to redistribute photos.\nprohibited_use:\n\
  - summary: Scraping or redistributing search index\n  text: Scrape, copy, or redistribute our search index or database\n- summary: Reselling raw API data\n  text: Resell raw API data to third parties as a competing search service\n- summary: Reverse engineering AI models\n  text: Reverse engineer or attempt to extract our AI models or vector encodings\n- summary: Sharing API keys\n  text: Share API keys between multiple users or organizations without an appropriate plan\n- summary: Circumventing rate limits\n  text: Attempt to circumvent rate limiting through multiple accounts\ncaching:\n  stance: conditional\n  max_duration: 24 hours\n  text: Cache API responses to serve them in place of live API calls beyond a reasonable period (max 24 hours for\n    search results)\nredistribution:\n  stance: prohibited\n  text: Scrape, copy, or redistribute our search index or database\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: France\n  text: These Terms are governed\
  \ by the laws of France. Disputes shall be subject to the exclusive jurisdiction\n    of the courts of Paris, France.\nliability_cap:\n  text: TO THE MAXIMUM EXTENT PERMITTED BY LAW, PEXAFY SHALL NOT BE LIABLE FOR INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL,\n    OR PUNITIVE DAMAGES, OR ANY LOSS OF DATA, REVENUE, OR PROFITS.\ntermination_notice:\n  period: null\n  text: We may suspend or terminate your account if you violate these Terms\nchange_notice:\n  period: null\n  text: We will notify you by email or via an in-app notice.\nrate_or_usage_limits_referenced:\n  text: API usage is subject to the limits of your subscription plan (requests per month, rate per minute).\n"
source_yaml_url: https://artifacts.apis.io/pexafy/terms/pexafy-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 14 quoted statements, read from Pexafy's own page on 2026-11-10.
synthetic: false
tags:
- Image
- Photos
- Stock Photos
- Image Search
- Semantic Search
- Computer Vision
- Embeddings
- MCP
- Agent-Native
- Content Licensing
---
