---
api_specs:
- filename: lastfm-album-api-openapi.yml
  format: yaml
  label: Last.fm Album API
  slug: lastfm-album-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-album-api-openapi.yml
- filename: lastfm-artist-api-openapi.yml
  format: yaml
  label: Last.fm Artist API
  slug: lastfm-artist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-artist-api-openapi.yml
- filename: lastfm-auth-api-openapi.yml
  format: yaml
  label: Last.fm Auth API
  slug: lastfm-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-auth-api-openapi.yml
- filename: lastfm-chart-api-openapi.yml
  format: yaml
  label: Last.fm Chart API
  slug: lastfm-chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-chart-api-openapi.yml
- filename: lastfm-geo-api-openapi.yml
  format: yaml
  label: Last.fm Geo API
  slug: lastfm-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-geo-api-openapi.yml
- filename: lastfm-library-api-openapi.yml
  format: yaml
  label: Last.fm Library API
  slug: lastfm-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-library-api-openapi.yml
- filename: lastfm-tag-api-openapi.yml
  format: yaml
  label: Last.fm Tag API
  slug: lastfm-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-tag-api-openapi.yml
- filename: lastfm-track-api-openapi.yml
  format: yaml
  label: Last.fm Track API
  slug: lastfm-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-track-api-openapi.yml
- filename: lastfm-user-api-openapi.yml
  format: yaml
  label: Last.fm User API
  slug: lastfm-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-user-api-openapi.yml
claim_count: 15
description: ''
doc:
  attribution:
    required: true
    text: You must credit Last.fm and include links to the Last.fm site when You use the Last.fm Data.
  caching:
    max_duration: null
    stance: conditional
    text: You will implement suitable caching in accordance with the HTTP headers sent with web service responses.
  change_notice:
    period: null
    text: The terms of this Agreement may be updated by Last.fm from time to time by providing you with written notice containing the updated terms.
  governing_law:
    jurisdiction: England
    text: This Agreement shall be governed by the laws of England and the parties agree to submit to the exclusive jurisdiction of the Courts of England.
  liability_cap:
    text: last.fm shall not be liable to you for any losses of any kind arising under or in relation to your use of the last.fm site or last.fm data
  permitted_use:
  - summary: Licence to copy, modify and publish API data
    text: Last.fm grants to You a worldwide, royalty-free, non-exclusive licence
  - summary: Non-commercial use only
    text: You are permitted to use the Last.fm Data solely for non-commercial purposes and for no other purpose
  prohibited_use:
  - summary: No sub-licensing
    text: You must not sub-license the Last.fm Data to others.
  - summary: No DRM on data
    text: You must not impose or apply any digital rights management technology to or on the Last.fm Data
  - summary: No streaming music
    text: This Agreement does not entitle you to stream music or other content available on the Last.fm Site.
  - summary: Commercial use without agreement
    text: Any use by You of the Last.fm Data for commercial purposes without obtaining a commercial use agreement constitutes a material breach of this Agreement
  - summary: No illegal or misleading use
    text: You will not use the Last.fm Data for any purpose that is fraudulent, misleading or illegal
  rate_or_usage_limits_referenced:
    text: a maximum of 100 MB, as may be updated by Last.fm from time to time.
  redistribution:
    stance: conditional
    text: publish, distribute or otherwise communicate the Last.fm Data or the Last.fm Data as incorporated in any Derivative Work or Collective Work to the public in any material form in any media now known.
  termination_notice:
    period: null
    text: Last.fm may at any time in its sole discretion, without liability and with or without cause terminate this Agreement
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Last.fm
provenance_date: '2026-11-09'
provider_name: Last.fm
provider_slug: lastfm
slug: lastfm-terms-of-service
source_date: '2026-11-09'
source_filename: lastfm-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.last.fm/api/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Last.fm\naid: lastfm\nurl: https://www.last.fm/api/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Licence to copy, modify and publish API data\n  text: Last.fm grants to You a worldwide, royalty-free, non-exclusive licence\n- summary: Non-commercial use only\n  text: You are permitted to use the Last.fm Data solely for non-commercial purposes and for no other purpose\nprohibited_use:\n- summary: No sub-licensing\n  text: You must not sub-license the Last.fm Data to others.\n- summary: No DRM on data\n  text: You must not impose or apply any digital rights management technology\
  \ to or on the Last.fm Data\n- summary: No streaming music\n  text: This Agreement does not entitle you to stream music or other content available on the Last.fm Site.\n- summary: Commercial use without agreement\n  text: Any use by You of the Last.fm Data for commercial purposes without obtaining a commercial use agreement\n    constitutes a material breach of this Agreement\n- summary: No illegal or misleading use\n  text: You will not use the Last.fm Data for any purpose that is fraudulent, misleading or illegal\ncaching:\n  stance: conditional\n  max_duration: null\n  text: You will implement suitable caching in accordance with the HTTP headers sent with web service responses.\nredistribution:\n  stance: conditional\n  text: publish, distribute or otherwise communicate the Last.fm Data or the Last.fm Data as incorporated in any\n    Derivative Work or Collective Work to the public in any material form in any media now known.\nattribution:\n  required: true\n  text: You must credit\
  \ Last.fm and include links to the Last.fm site when You use the Last.fm Data.\ngoverning_law:\n  jurisdiction: England\n  text: This Agreement shall be governed by the laws of England and the parties agree to submit to the exclusive\n    jurisdiction of the Courts of England.\nliability_cap:\n  text: last.fm shall not be liable to you for any losses of any kind arising under or in relation to your use of\n    the last.fm site or last.fm data\ntermination_notice:\n  period: null\n  text: Last.fm may at any time in its sole discretion, without liability and with or without cause terminate this\n    Agreement\nchange_notice:\n  period: null\n  text: The terms of this Agreement may be updated by Last.fm from time to time by providing you with written notice\n    containing the updated terms.\nrate_or_usage_limits_referenced:\n  text: a maximum of 100 MB, as may be updated by Last.fm from time to time.\n"
source_yaml_url: https://artifacts.apis.io/lastfm/terms/lastfm-terms-of-service.yml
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
summary_line: 15 quoted statements, read from Last.fm's own page on 2026-11-09.
synthetic: false
tags:
- Music
- Audio
- Scrobbling
- Recommendations
- Charts
- Public APIs
- Audio Scrobbler
---
