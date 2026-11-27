---
api_specs:
- filename: spotify-albums-api-openapi.yml
  format: yaml
  label: Spotify Albums API
  slug: spotify-albums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-albums-api-openapi.yml
- filename: spotify-artists-api-openapi.yml
  format: yaml
  label: Spotify Artists API
  slug: spotify-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-artists-api-openapi.yml
- filename: spotify-audiobooks-api-openapi.yml
  format: yaml
  label: Spotify Audiobooks API
  slug: spotify-audiobooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-audiobooks-api-openapi.yml
- filename: spotify-categories-api-openapi.yml
  format: yaml
  label: Spotify Categories API
  slug: spotify-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-categories-api-openapi.yml
- filename: spotify-chapters-api-openapi.yml
  format: yaml
  label: Spotify Chapters API
  slug: spotify-chapters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-chapters-api-openapi.yml
- filename: spotify-episodes-api-openapi.yml
  format: yaml
  label: Spotify Episodes API
  slug: spotify-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-episodes-api-openapi.yml
- filename: spotify-genres-api-openapi.yml
  format: yaml
  label: Spotify Genres API
  slug: spotify-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-genres-api-openapi.yml
- filename: spotify-library-api-openapi.yml
  format: yaml
  label: Spotify Library API
  slug: spotify-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-library-api-openapi.yml
- filename: spotify-markets-api-openapi.yml
  format: yaml
  label: Spotify Markets API
  slug: spotify-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-markets-api-openapi.yml
- filename: spotify-player-api-openapi.yml
  format: yaml
  label: Spotify Player API
  slug: spotify-player-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-player-api-openapi.yml
- filename: spotify-playlists-api-openapi.yml
  format: yaml
  label: Spotify Playlists API
  slug: spotify-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-playlists-api-openapi.yml
- filename: spotify-search-api-openapi.yml
  format: yaml
  label: Spotify Search API
  slug: spotify-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-search-api-openapi.yml
- filename: spotify-shows-api-openapi.yml
  format: yaml
  label: Spotify Shows API
  slug: spotify-shows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-shows-api-openapi.yml
- filename: spotify-tracks-api-openapi.yml
  format: yaml
  label: Spotify Tracks API
  slug: spotify-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-tracks-api-openapi.yml
- filename: spotify-users-api-openapi.yml
  format: yaml
  label: Spotify Users API
  slug: spotify-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-users-api-openapi.yml
claim_count: 11
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: conditional
    text: Do not locally cache any Spotify Content, except as strictly necessary to enhance the performance of your SDA and its functionality
  change_notice:
    period: null
    text: If a revision is material we will notify you (for example via our developer blog or by email).
  effective_date: Version 10 , effective as of 15 May, 2025
  governing_law:
    jurisdiction: California, USA
    text: These Developer Terms are governed by and construed in accordance with the laws of the State of California without regard to conflicts of law principles
  liability_cap:
    text: YOU AGREE THAT SPOTIFY’S AGGREGATE LIABILITY UNDER THESES DEVELOPER TERMS IS LIMITED TO FIVE HUNDRED DOLLARS ($500).
  permitted_use:
  - summary: Developer licence to build SDAs
    text: Use the Spotify Platform to develop and distribute Streaming SDAs and Non-Streaming SDAs that comply with the Branding Guidelines
  prohibited_use:
  - summary: No AI/ML training or ingestion
    text: Do not misuse the Spotify Platform, including by using the Spotify Platform or any Spotify Content to train a machine learning or AI model or otherwise ingesting Spotify Content into a machine learning or AI model
  - summary: No robots or bulk retrieval
    text: using any robot, spider, site search/retrieval application, or other tool to retrieve, duplicate, or index any portion of the Spotify Service or Spotify Content
  - summary: No stream ripping
    text: facilitating “stream ripping” or other functionalities that make it easier for users to capture or otherwise make permanent copies of Spotify Content
  rate_or_usage_limits_referenced:
    text: Spotify may limit the number of service calls that your SDA may make, the volume of Spotify Content that may be accessed, or anything else about the Spotify Service as Spotify deems appropriate, in its sole discretion, without notice.
  redistribution:
    stance: prohibited
    text: Except as otherwise set out in these Developer Terms, do not transfer Spotify Content to third parties
  termination_notice:
    period: null
    text: Any licenses contained in these Developer Terms will terminate automatically and without notice if you fail to comply with them.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Spotify
provenance_date: '2026-11-10'
provider_name: Spotify
provider_slug: spotify
slug: spotify-terms-of-service
source_date: '2026-11-10'
source_filename: spotify-terms-of-service.yml
source_heading: Terms of Service
source_page: https://developer.spotify.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Spotify\naid: spotify\nurl: https://developer.spotify.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: Version 10 , effective as of 15 May, 2025\npermitted_use:\n- summary: Developer licence to build SDAs\n  text: Use the Spotify Platform to develop and distribute Streaming SDAs and Non-Streaming SDAs that comply with\n    the Branding Guidelines\nprohibited_use:\n- summary: No AI/ML training or ingestion\n  text: Do not misuse the Spotify Platform, including by using the Spotify Platform or any Spotify Content to train\n    a machine learning or AI model or otherwise ingesting Spotify\
  \ Content into a machine learning or AI model\n- summary: No robots or bulk retrieval\n  text: using any robot, spider, site search/retrieval application, or other tool to retrieve, duplicate, or index\n    any portion of the Spotify Service or Spotify Content\n- summary: No stream ripping\n  text: facilitating “stream ripping” or other functionalities that make it easier for users to capture or otherwise\n    make permanent copies of Spotify Content\ncaching:\n  stance: conditional\n  max_duration: null\n  text: Do not locally cache any Spotify Content, except as strictly necessary to enhance the performance of your\n    SDA and its functionality\nredistribution:\n  stance: prohibited\n  text: Except as otherwise set out in these Developer Terms, do not transfer Spotify Content to third parties\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: California, USA\n  text: These Developer Terms are governed by and construed in accordance with the laws of the State\
  \ of California\n    without regard to conflicts of law principles\nliability_cap:\n  text: YOU AGREE THAT SPOTIFY’S AGGREGATE LIABILITY UNDER THESES DEVELOPER TERMS IS LIMITED TO FIVE HUNDRED DOLLARS\n    ($500).\ntermination_notice:\n  period: null\n  text: Any licenses contained in these Developer Terms will terminate automatically and without notice if you fail\n    to comply with them.\nchange_notice:\n  period: null\n  text: If a revision is material we will notify you (for example via our developer blog or by email).\nrate_or_usage_limits_referenced:\n  text: Spotify may limit the number of service calls that your SDA may make, the volume of Spotify Content that\n    may be accessed, or anything else about the Spotify Service as Spotify deems appropriate, in its sole discretion,\n    without notice.\n"
source_yaml_url: https://artifacts.apis.io/spotify/terms/spotify-terms-of-service.yml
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
summary_line: 11 quoted statements, read from Spotify's own page on 2026-11-10.
synthetic: false
tags:
- Music
- Audio
- Streaming
- Podcasts
- Playlists
- Spotify
---
