---
api_specs:
- filename: qobuz-albums-api-openapi.yml
  format: yaml
  label: Qobuz Albums API
  slug: qobuz-albums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qobuz/openapi/qobuz-albums-api-openapi.yml
- filename: qobuz-artists-api-openapi.yml
  format: yaml
  label: Qobuz Artists API
  slug: qobuz-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qobuz/openapi/qobuz-artists-api-openapi.yml
- filename: qobuz-authentication-api-openapi.yml
  format: yaml
  label: Qobuz Authentication API
  slug: qobuz-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qobuz/openapi/qobuz-authentication-api-openapi.yml
- filename: qobuz-playlists-api-openapi.yml
  format: yaml
  label: Qobuz Playlists API
  slug: qobuz-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qobuz/openapi/qobuz-playlists-api-openapi.yml
- filename: qobuz-search-api-openapi.yml
  format: yaml
  label: Qobuz Search API
  slug: qobuz-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qobuz/openapi/qobuz-search-api-openapi.yml
- filename: qobuz-tracks-api-openapi.yml
  format: yaml
  label: Qobuz Tracks API
  slug: qobuz-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qobuz/openapi/qobuz-tracks-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: true
    text: Your Application must prominently display the following “This application uses the Qobuz API but is not certified by Qobuz.”
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: Qobuz may amend this agreement at any time without notice to you. You shall be notified by email of any change.
  effective_date: 1st September 2011
  governing_law:
    jurisdiction: France
    text: This agreement shall be governed by the French law.
  liability_cap:
    text: null
  permitted_use:
  - summary: Develop applications using the API
    text: 'Qobuz grants a limited and non­exclusive right to: i. use the API for developing an Application'
  prohibited_use:
  - summary: Access outside the API
    text: accessing or giving access to the Service or Content in any other way than through the API in accordance with the Terms of Use
  - summary: Amending the API
    text: amending the API in any way
  - summary: Making available to non-users
    text: making the API, Service or Content available to any person who is not a User
  - summary: Charging for access or soliciting income
    text: charging the access to the API, the Service or the Content or solicit any income, for example through any advertising, sponsorships or subsidies
  - summary: Indexing or collecting user information
    text: indexing in any way the full or part of the Service or collect information about Users
  - summary: Disregarding geoblocking
    text: disregard the geoblocking restrictions and IP address implemented on metadatas by Qobuz
  rate_or_usage_limits_referenced:
    text: Qobuz may limit the number of calls your Application may make via the API and the extent of content that may be accessed, without notice
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: You may terminate these Terms of Use by ceasing all use of the API
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Qobuz
provenance_date: '2026-11-10'
provider_name: Qobuz
provider_slug: qobuz
slug: qobuz-terms-of-service
source_date: '2026-11-10'
source_filename: qobuz-terms-of-service.yml
source_heading: Terms of Service
source_page: http://static.qobuz.com/apps/api/QobuzAPI-TermsofUse.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Qobuz\naid: qobuz\nurl: http://static.qobuz.com/apps/api/QobuzAPI-TermsofUse.pdf\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 1st September 2011\npermitted_use:\n- summary: Develop applications using the API\n  text: 'Qobuz grants a limited and non­exclusive right to: i. use the API for developing an Application'\nprohibited_use:\n- summary: Access outside the API\n  text: accessing or giving access to the Service or Content in any other way than through the API in accordance\n    with the Terms of Use\n- summary: Amending the API\n  text: amending the API in any way\n- summary: Making available to non-users\n\
  \  text: making the API, Service or Content available to any person who is not a User\n- summary: Charging for access or soliciting income\n  text: charging the access to the API, the Service or the Content or solicit any income, for example through any\n    advertising, sponsorships or subsidies\n- summary: Indexing or collecting user information\n  text: indexing in any way the full or part of the Service or collect information about Users\n- summary: Disregarding geoblocking\n  text: disregard the geoblocking restrictions and IP address implemented on metadatas by Qobuz\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: true\n  text: Your Application must prominently display the following “This application uses the Qobuz API but is not\n    certified by Qobuz.”\ngoverning_law:\n  jurisdiction: France\n  text: This agreement shall be governed by the French law.\nliability_cap:\n  text: null\n\
  termination_notice:\n  period: null\n  text: You may terminate these Terms of Use by ceasing all use of the API\nchange_notice:\n  period: null\n  text: Qobuz may amend this agreement at any time without notice to you. You shall be notified by email of any\n    change.\nrate_or_usage_limits_referenced:\n  text: Qobuz may limit the number of calls your Application may make via the API and the extent of content that\n    may be accessed, without notice\n"
source_yaml_url: https://artifacts.apis.io/qobuz/terms/qobuz-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- attribution
- governing_law
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from Qobuz's own page on 2026-11-10.
synthetic: false
tags:
- Music Streaming
- Hi-Res Audio
- FLAC
- Lossless Audio
- Music Downloads
- Catalog Search
- Streaming URLs
- Music Metadata
- Audiophile
- France
- Music
---
