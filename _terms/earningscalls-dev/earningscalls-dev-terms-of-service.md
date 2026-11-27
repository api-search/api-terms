---
api_specs:
- filename: earningscalls-dev-companies-api-openapi.yml
  format: yaml
  label: earningscalls-dev Companies API
  slug: earningscalls-dev-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-companies-api-openapi.yml
- filename: earningscalls-dev-earnings-api-openapi.yml
  format: yaml
  label: earningscalls-dev Earnings API
  slug: earningscalls-dev-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-earnings-api-openapi.yml
- filename: earningscalls-dev-exports-api-openapi.yml
  format: yaml
  label: earningscalls-dev Exports API
  slug: earningscalls-dev-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-exports-api-openapi.yml
- filename: earningscalls-dev-issuers-api-openapi.yml
  format: yaml
  label: earningscalls-dev Issuers API
  slug: earningscalls-dev-issuers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-issuers-api-openapi.yml
- filename: earningscalls-dev-metadata-api-openapi.yml
  format: yaml
  label: earningscalls-dev Metadata API
  slug: earningscalls-dev-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-metadata-api-openapi.yml
- filename: earningscalls-dev-search-api-openapi.yml
  format: yaml
  label: earningscalls-dev Search API
  slug: earningscalls-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-search-api-openapi.yml
- filename: earningscalls-dev-speakers-api-openapi.yml
  format: yaml
  label: earningscalls-dev Speakers API
  slug: earningscalls-dev-speakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-speakers-api-openapi.yml
- filename: earningscalls-dev-transcripts-api-openapi.yml
  format: yaml
  label: earningscalls-dev Transcripts API
  slug: earningscalls-dev-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-transcripts-api-openapi.yml
- filename: earningscalls-dev-webhooks-api-openapi.yml
  format: yaml
  label: earningscalls-dev Webhooks API
  slug: earningscalls-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-webhooks-api-openapi.yml
claim_count: 16
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: conditional
    text: While the subscription is active, Customer may store and cache API responses for as long as its processing requires, including in a persistent search index, embedding store or internal archive used by Customer's own analyses and application features.
  change_notice:
    period: null
    text: Users will be notified of significant changes, and continued use of the Service constitutes acceptance of the updated Terms.
  effective_date: Updated October 9, 2026
  governing_law:
    jurisdiction: British Columbia, Canada
    text: These Terms are governed by and construed in accordance with the laws of CANADA, British Columbia, without regard to conflict of law principles.
  liability_cap:
    text: Our total aggregate liability for any claims arising from or related to the Service shall not exceed the amount paid by you to us in the twelve (12) months preceding the claim.
  permitted_use:
  - summary: Personal analysis, integration and decision support
    text: 'Subscribers may use the data and API for: Personal analysis and research Integration into proprietary applications and internal tools Decision support based on earnings call data'
  - summary: Store and cache responses while subscribed
    text: While the subscription is active, Customer may store and cache API responses for as long as its processing requires, including in a persistent search index, embedding store or internal archive used by Customer's own analyses and application features.
  - summary: Show derived analyses and short excerpts to end users
    text: Customer's products, tools and agents may present to End Users, and to any agent or system acting for an End User, only Customer's own analyses, summaries, evaluations, derived results and selected quotation excerpts.
  prohibited_use:
  - summary: Redistribution or resale of data
    text: Resell, syndicate, or redistribute the data, in whole or substantial part, to third parties — directly or indirectly, including via derivative datasets — without our prior written consent.
  - summary: Proxy or relay operation
    text: Operate the Service as a proxy or relay , i.e., re-expose the EarningsCalls API to third parties under another brand, via another API gateway, or as a tool, function or connector that a third-party agent or system can call.
  - summary: Exposing raw transcripts to end users
    text: Expose raw transcript content to End Users or their agents.
  - summary: Fanning out one key across end users
    text: Fan out a single API key across many independent end-users in a manner that materially evades tier quotas
  - summary: Bulk scraping of the archive
    text: Systematically scrape or bulk-download the archive in a way inconsistent with normal application use
  - summary: Reverse engineering
    text: Reverse engineer, decompile, or attempt to extract source code from the Service
  rate_or_usage_limits_referenced:
    text: The primary enforcement metric for each tier is the monthly API request quota and the per-minute rate limit.
  redistribution:
    stance: prohibited
    text: Resell, syndicate, or redistribute the data, in whole or substantial part, to third parties — directly or indirectly, including via derivative datasets — without our prior written consent.
  termination_notice:
    period: null
    text: We reserve the right to suspend or terminate access to the API, structured data, or documentation for any reason, including violation of these Terms.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: earningscalls-dev
provenance_date: '2026-11-09'
provider_name: earningscalls-dev
provider_slug: earningscalls-dev
slug: earningscalls-dev-terms-of-service
source_date: '2026-11-09'
source_filename: earningscalls-dev-terms-of-service.yml
source_heading: Terms of Service
source_page: https://earningscalls.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: earningscalls-dev\naid: earningscalls-dev\nurl: https://earningscalls.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Updated October 9, 2026\npermitted_use:\n- summary: Personal analysis, integration and decision support\n  text: 'Subscribers may use the data and API for: Personal analysis and research Integration into proprietary applications\n    and internal tools Decision support based on earnings call data'\n- summary: Store and cache responses while subscribed\n  text: While the subscription is active, Customer may store and cache API responses for as long as its processing\n    requires, including\
  \ in a persistent search index, embedding store or internal archive used by Customer's own\n    analyses and application features.\n- summary: Show derived analyses and short excerpts to end users\n  text: Customer's products, tools and agents may present to End Users, and to any agent or system acting for an\n    End User, only Customer's own analyses, summaries, evaluations, derived results and selected quotation excerpts.\nprohibited_use:\n- summary: Redistribution or resale of data\n  text: Resell, syndicate, or redistribute the data, in whole or substantial part, to third parties — directly or\n    indirectly, including via derivative datasets — without our prior written consent.\n- summary: Proxy or relay operation\n  text: Operate the Service as a proxy or relay , i.e., re-expose the EarningsCalls API to third parties under another\n    brand, via another API gateway, or as a tool, function or connector that a third-party agent or system can call.\n- summary: Exposing raw transcripts\
  \ to end users\n  text: Expose raw transcript content to End Users or their agents.\n- summary: Fanning out one key across end users\n  text: Fan out a single API key across many independent end-users in a manner that materially evades tier quotas\n- summary: Bulk scraping of the archive\n  text: Systematically scrape or bulk-download the archive in a way inconsistent with normal application use\n- summary: Reverse engineering\n  text: Reverse engineer, decompile, or attempt to extract source code from the Service\ncaching:\n  stance: conditional\n  max_duration: null\n  text: While the subscription is active, Customer may store and cache API responses for as long as its processing\n    requires, including in a persistent search index, embedding store or internal archive used by Customer's own\n    analyses and application features.\nredistribution:\n  stance: prohibited\n  text: Resell, syndicate, or redistribute the data, in whole or substantial part, to third parties — directly or\n\
  \    indirectly, including via derivative datasets — without our prior written consent.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: British Columbia, Canada\n  text: These Terms are governed by and construed in accordance with the laws of CANADA, British Columbia, without\n    regard to conflict of law principles.\nliability_cap:\n  text: Our total aggregate liability for any claims arising from or related to the Service shall not exceed the\n    amount paid by you to us in the twelve (12) months preceding the claim.\ntermination_notice:\n  period: null\n  text: We reserve the right to suspend or terminate access to the API, structured data, or documentation for any\n    reason, including violation of these Terms.\nchange_notice:\n  period: null\n  text: Users will be notified of significant changes, and continued use of the Service constitutes acceptance of\n    the updated Terms.\nrate_or_usage_limits_referenced:\n  text: The primary enforcement metric\
  \ for each tier is the monthly API request quota and the per-minute rate limit.\n"
source_yaml_url: https://artifacts.apis.io/earningscalls-dev/terms/earningscalls-dev-terms-of-service.yml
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
summary_line: 16 quoted statements, read from earningscalls-dev's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- Data
- Transcripts
- Earnings Calls
---
