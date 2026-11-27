---
api_specs:
- filename: socially-run-attributions-api-openapi.yml
  format: yaml
  label: socially-run Attributions API
  slug: socially-run-attributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socially-run/openapi/socially-run-attributions-api-openapi.yml
- filename: socially-run-dossiers-api-openapi.yml
  format: yaml
  label: socially-run Dossiers API
  slug: socially-run-dossiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socially-run/openapi/socially-run-dossiers-api-openapi.yml
- filename: socially-run-emails-api-openapi.yml
  format: yaml
  label: socially-run Emails API
  slug: socially-run-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socially-run/openapi/socially-run-emails-api-openapi.yml
- filename: socially-run-jobs-api-openapi.yml
  format: yaml
  label: socially-run Jobs API
  slug: socially-run-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socially-run/openapi/socially-run-jobs-api-openapi.yml
- filename: socially-run-platforms-api-openapi.yml
  format: yaml
  label: socially-run Platforms API
  slug: socially-run-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socially-run/openapi/socially-run-platforms-api-openapi.yml
- filename: socially-run-posts-api-openapi.yml
  format: yaml
  label: socially-run Posts API
  slug: socially-run-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socially-run/openapi/socially-run-posts-api-openapi.yml
- filename: socially-run-profiles-api-openapi.yml
  format: yaml
  label: socially-run Profiles API
  slug: socially-run-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socially-run/openapi/socially-run-profiles-api-openapi.yml
- filename: socially-run-resolve-api-openapi.yml
  format: yaml
  label: socially-run Resolve API
  slug: socially-run-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socially-run/openapi/socially-run-resolve-api-openapi.yml
- filename: socially-run-search-api-openapi.yml
  format: yaml
  label: socially-run Search API
  slug: socially-run-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socially-run/openapi/socially-run-search-api-openapi.yml
- filename: socially-run-trending-api-openapi.yml
  format: yaml
  label: socially-run Trending API
  slug: socially-run-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socially-run/openapi/socially-run-trending-api-openapi.yml
- filename: socially-run-usage-api-openapi.yml
  format: yaml
  label: socially-run Usage API
  slug: socially-run-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socially-run/openapi/socially-run-usage-api-openapi.yml
- filename: socially-run-usernames-api-openapi.yml
  format: yaml
  label: socially-run Usernames API
  slug: socially-run-usernames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socially-run/openapi/socially-run-usernames-api-openapi.yml
- filename: socially-run-web-api-openapi.yml
  format: yaml
  label: socially-run Web API
  slug: socially-run-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socially-run/openapi/socially-run-web-api-openapi.yml
- filename: socially-run-webhooks-api-openapi.yml
  format: yaml
  label: socially-run Webhooks API
  slug: socially-run-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socially-run/openapi/socially-run-webhooks-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: null
    text: The username database is built from open-source projects credited at /v1/attributions and on our data and retention page; the parts under CC BY-SA 4.0 stay under that license.
  caching:
    max_duration: null
    stance: conditional
    text: If we cannot read a source, we may return the last successful stored result at 0 credits. It keeps the original read time; it is not a new reading, and it can be of any age.
  change_notice:
    period: 15 days
    text: A material change is announced by email at least 15 days before it applies
  effective_date: Last updated October 27, 2026
  governing_law:
    jurisdiction: Brazil
    text: These terms are governed by the laws of Brazil, and disputes go to the courts of Curitiba, Paraná, without prejudice to the consumer rights that apply where you live.
  liability_cap:
    text: our total liability for any claim is limited to what you paid us in the 12 months before the claim, and we are not liable for indirect or consequential damage or for lost profits.
  permitted_use:
  - summary: Results usable within acceptable use policy
    text: The results are yours to use within the acceptable use policy; the public data inside them belongs to the people who published it.
  prohibited_use:
  - summary: No reselling raw results as people-search
    text: no reselling raw results as a people-search product
  - summary: No working around rate limits or quotas
    text: no working around rate limits, quotas or suppressions
  - summary: No decisions based solely on results
    text: You must not make a decision with legal or similarly significant effects on a person based only on our results.
  rate_or_usage_limits_referenced:
    text: It also sets a daily cap, a rate limit and a ceiling on jobs running at once.
  redistribution:
    stance: prohibited
    text: no reselling raw results as a people-search product
  termination_notice:
    period: 14 days
    text: We block access right away and hold the account for 14 days so you can undo it.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: socially-run
provenance_date: '2026-11-10'
provider_name: socially-run
provider_slug: socially-run
slug: socially-run-terms-of-service
source_date: '2026-11-10'
source_filename: socially-run-terms-of-service.yml
source_heading: Terms of Service
source_page: https://socially.run/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: socially-run\naid: socially-run\nurl: https://socially.run/en/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Last updated October 27, 2026\npermitted_use:\n- summary: Results usable within acceptable use policy\n  text: The results are yours to use within the acceptable use policy; the public data inside them belongs to the\n    people who published it.\nprohibited_use:\n- summary: No reselling raw results as people-search\n  text: no reselling raw results as a people-search product\n- summary: No working around rate limits or quotas\n  text: no working around rate limits, quotas or suppressions\n- summary:\
  \ No decisions based solely on results\n  text: You must not make a decision with legal or similarly significant effects on a person based only on our results.\ncaching:\n  stance: conditional\n  max_duration: null\n  text: If we cannot read a source, we may return the last successful stored result at 0 credits. It keeps the original\n    read time; it is not a new reading, and it can be of any age.\nredistribution:\n  stance: prohibited\n  text: no reselling raw results as a people-search product\nattribution:\n  required: null\n  text: The username database is built from open-source projects credited at /v1/attributions and on our data and\n    retention page; the parts under CC BY-SA 4.0 stay under that license.\ngoverning_law:\n  jurisdiction: Brazil\n  text: These terms are governed by the laws of Brazil, and disputes go to the courts of Curitiba, Paraná, without\n    prejudice to the consumer rights that apply where you live.\nliability_cap:\n  text: our total liability for any claim\
  \ is limited to what you paid us in the 12 months before the claim, and\n    we are not liable for indirect or consequential damage or for lost profits.\ntermination_notice:\n  period: 14 days\n  text: We block access right away and hold the account for 14 days so you can undo it.\nchange_notice:\n  period: 15 days\n  text: A material change is announced by email at least 15 days before it applies\nrate_or_usage_limits_referenced:\n  text: It also sets a daily cap, a rate limit and a ceiling on jobs running at once.\n"
source_yaml_url: https://artifacts.apis.io/socially-run/terms/socially-run-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from socially-run's own page on 2026-11-10.
synthetic: false
tags:
- Social Media
- Data API
- JSON
- MCP
- AI Agents
---
