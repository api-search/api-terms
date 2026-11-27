---
api_specs:
- filename: stat-api-com-dfs-api-openapi.yml
  format: yaml
  label: stat-api-com DFS API
  slug: stat-api-com-dfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-dfs-api-openapi.yml
- filename: stat-api-com-mlb-api-openapi.yml
  format: yaml
  label: stat-api-com MLB API
  slug: stat-api-com-mlb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-mlb-api-openapi.yml
- filename: stat-api-com-nba-api-openapi.yml
  format: yaml
  label: stat-api-com NBA API
  slug: stat-api-com-nba-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-nba-api-openapi.yml
- filename: stat-api-com-nfl-api-openapi.yml
  format: yaml
  label: stat-api-com NFL API
  slug: stat-api-com-nfl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-nfl-api-openapi.yml
- filename: stat-api-com-nhl-api-openapi.yml
  format: yaml
  label: stat-api-com NHL API
  slug: stat-api-com-nhl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-nhl-api-openapi.yml
- filename: stat-api-com-pga-api-openapi.yml
  format: yaml
  label: stat-api-com PGA API
  slug: stat-api-com-pga-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-pga-api-openapi.yml
- filename: stat-api-com-reference-api-openapi.yml
  format: yaml
  label: stat-api-com Reference API
  slug: stat-api-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-reference-api-openapi.yml
claim_count: 14
description: ''
doc:
  attribution:
    required: true
    text: Each Elite App must show the "Powered by STAT-API" badge that we publish at stat-api.com/license, with its link to stat-api.com
  caching:
    max_duration: null
    stance: conditional
    text: You may download, store, cache, and retain the Data, including all contest data, and build your own models on it, for your own personal use.
  change_notice:
    period: null
    text: For material changes we will provide reasonable notice (for example by posting an updated date or notifying you).
  effective_date: 'Last updated: 2026-10-30'
  governing_law:
    jurisdiction: New Jersey, USA
    text: These Terms are governed by the laws of the State of New Jersey, without regard to its conflict-of-laws rules.
  liability_cap:
    text: our total aggregate liability arising out of or relating to these Terms, the Service, or the Data will not exceed USD 100.
  permitted_use:
  - summary: Personal research use on individual plans
    text: 'On each of these four Plans, the license covers that individual''s own use: private research, sports analytics, and personal modeling.'
  - summary: Elite commercial license for an Elite App
    text: While your Plan is active and your Annual Revenue is less than USD 100,000, you may build and operate your own website, application, newsletter, bot, or social media account that relies on the Data
  prohibited_use:
  - summary: No publishing of Data
    text: You may not publish the Data in any shape or form, for example as a file, table, chart, screenshot, post, website, or application.
  - summary: No Users on lower plans
    text: The Free, Starter, and Pro Plans do not permit Users.
  - summary: No scraping or bypassing the API
    text: scrape the Service, or extract Data in a manner designed to bypass the API, your record quota, or your license
  - summary: No sportsbook or gambling operation
    text: use the Service to operate a sportsbook, betting exchange, or other gambling operation
  rate_or_usage_limits_referenced:
    text: exceed or attempt to evade the monthly record quota or rate limits applicable to your Plan
  redistribution:
    stance: prohibited
    text: You may not sell, license, sublicense, syndicate, rent, or redistribute the Data, in raw or transformed form, except in an Elite App as this Section permits, or as an Enterprise License states.
  termination_notice:
    period: null
    text: We may suspend or terminate your access, and revoke your API Key, for breach of these Terms, non-payment, abuse, security risk, or as required by law.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: stat-api-com
provenance_date: '2026-11-10'
provider_name: stat-api-com
provider_slug: stat-api-com
slug: stat-api-com-terms-of-service
source_date: '2026-11-10'
source_filename: stat-api-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://stat-api.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: stat-api-com\naid: stat-api-com\nurl: https://stat-api.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: 2026-10-30'\npermitted_use:\n- summary: Personal research use on individual plans\n  text: 'On each of these four Plans, the license covers that individual''s own use: private research, sports analytics,\n    and personal modeling.'\n- summary: Elite commercial license for an Elite App\n  text: While your Plan is active and your Annual Revenue is less than USD 100,000, you may build and operate your\n    own website, application, newsletter, bot, or social media account that relies\
  \ on the Data\nprohibited_use:\n- summary: No publishing of Data\n  text: You may not publish the Data in any shape or form, for example as a file, table, chart, screenshot, post,\n    website, or application.\n- summary: No Users on lower plans\n  text: The Free, Starter, and Pro Plans do not permit Users.\n- summary: No scraping or bypassing the API\n  text: scrape the Service, or extract Data in a manner designed to bypass the API, your record quota, or your license\n- summary: No sportsbook or gambling operation\n  text: use the Service to operate a sportsbook, betting exchange, or other gambling operation\ncaching:\n  stance: conditional\n  max_duration: null\n  text: You may download, store, cache, and retain the Data, including all contest data, and build your own models\n    on it, for your own personal use.\nredistribution:\n  stance: prohibited\n  text: You may not sell, license, sublicense, syndicate, rent, or redistribute the Data, in raw or transformed\n    form, except in\
  \ an Elite App as this Section permits, or as an Enterprise License states.\nattribution:\n  required: true\n  text: Each Elite App must show the \"Powered by STAT-API\" badge that we publish at stat-api.com/license, with its\n    link to stat-api.com\ngoverning_law:\n  jurisdiction: New Jersey, USA\n  text: These Terms are governed by the laws of the State of New Jersey, without regard to its conflict-of-laws\n    rules.\nliability_cap:\n  text: our total aggregate liability arising out of or relating to these Terms, the Service, or the Data will not\n    exceed USD 100.\ntermination_notice:\n  period: null\n  text: We may suspend or terminate your access, and revoke your API Key, for breach of these Terms, non-payment,\n    abuse, security risk, or as required by law.\nchange_notice:\n  period: null\n  text: For material changes we will provide reasonable notice (for example by posting an updated date or notifying\n    you).\nrate_or_usage_limits_referenced:\n  text: exceed or attempt\
  \ to evade the monthly record quota or rate limits applicable to your Plan\n"
source_yaml_url: https://artifacts.apis.io/stat-api-com/terms/stat-api-com-terms-of-service.yml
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
summary_line: 14 quoted statements, read from stat-api-com's own page on 2026-11-10.
synthetic: false
tags:
- Sports
- Data
- DFS
- Fantasy
---
