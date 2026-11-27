---
api_specs:
- filename: strava-activities-api-openapi.yml
  format: yaml
  label: Strava Activities API
  slug: strava-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strava/openapi/strava-activities-api-openapi.yml
- filename: strava-athletes-api-openapi.yml
  format: yaml
  label: Strava Athletes API
  slug: strava-athletes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strava/openapi/strava-athletes-api-openapi.yml
- filename: strava-clubs-api-openapi.yml
  format: yaml
  label: Strava Clubs API
  slug: strava-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strava/openapi/strava-clubs-api-openapi.yml
- filename: strava-gear-api-openapi.yml
  format: yaml
  label: Strava Gear API
  slug: strava-gear-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strava/openapi/strava-gear-api-openapi.yml
- filename: strava-routes-api-openapi.yml
  format: yaml
  label: Strava Routes API
  slug: strava-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strava/openapi/strava-routes-api-openapi.yml
- filename: strava-segment-efforts-api-openapi.yml
  format: yaml
  label: Strava Segment Efforts API
  slug: strava-segment-efforts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strava/openapi/strava-segment-efforts-api-openapi.yml
- filename: strava-segments-api-openapi.yml
  format: yaml
  label: Strava Segments API
  slug: strava-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strava/openapi/strava-segments-api-openapi.yml
- filename: strava-streams-api-openapi.yml
  format: yaml
  label: Strava Streams API
  slug: strava-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strava/openapi/strava-streams-api-openapi.yml
claim_count: 9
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
    period: null
    text: Strava may modify or discontinue access to the Strava API at any time for any reason.
  effective_date: June 1, 2026
  governing_law:
    jurisdiction: California, USA (Ireland for EEA users)
    text: Any dispute arising out of this Agreement shall be governed by California law and controlling U.S. federal law, without regard to conflict of law provisions thereof.
  liability_cap:
    text: STRAVA’S AGGREGATE LIABILITY UNDER THIS AGREEMENT WILL NOT EXCEED THE GREATER OF (i) THE FEES YOU PAID TO STRAVA FOR USE OF THE STRAVA API MATERIALS IN THE LAST YEAR OR (ii) ONE HUNDRED DOLLARS ($100).
  permitted_use:
  - summary: Develop registered applications that interact with the Strava Platform
    text: you are authorized to use the Strava API Materials to develop products, sites, applications or services that are registered with us and are designed to interact with and enhance the Strava Platform
  prohibited_use:
  - summary: No competing or replicating applications
    text: You may not create applications that compete with or replicate Strava functionality.
  - summary: No sharing other users' data
    text: Strava Data related to other users, even if such data is publicly viewable on the Strava Platform, may not be displayed or disclosed.
  rate_or_usage_limits_referenced:
    text: Your use of the Strava API is subject to volume limits and other use restrictions.
  redistribution:
    stance: conditional
    text: Strava Data provided by a specific user can only be displayed or disclosed in your Developer Application to that user.
  termination_notice:
    period: null
    text: Strava may terminate your access to the Strava API Materials immediately if you do not comply with the Service Terms or this Agreement
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Strava
provenance_date: '2026-11-10'
provider_name: Strava
provider_slug: strava
slug: strava-terms-of-service
source_date: '2026-11-10'
source_filename: strava-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.strava.com/legal/api
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Strava\naid: strava\nurl: https://www.strava.com/legal/api\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: June 1, 2026\npermitted_use:\n- summary: Develop registered applications that interact with the Strava Platform\n  text: you are authorized to use the Strava API Materials to develop products, sites, applications or services\n    that are registered with us and are designed to interact with and enhance the Strava Platform\nprohibited_use:\n- summary: No competing or replicating applications\n  text: You may not create applications that compete with or replicate Strava functionality.\n- summary: No sharing\
  \ other users' data\n  text: Strava Data related to other users, even if such data is publicly viewable on the Strava Platform, may not\n    be displayed or disclosed.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: Strava Data provided by a specific user can only be displayed or disclosed in your Developer Application\n    to that user.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: California, USA (Ireland for EEA users)\n  text: Any dispute arising out of this Agreement shall be governed by California law and controlling U.S. federal\n    law, without regard to conflict of law provisions thereof.\nliability_cap:\n  text: STRAVA’S AGGREGATE LIABILITY UNDER THIS AGREEMENT WILL NOT EXCEED THE GREATER OF (i) THE FEES YOU PAID TO\n    STRAVA FOR USE OF THE STRAVA API MATERIALS IN THE LAST YEAR OR (ii) ONE HUNDRED DOLLARS ($100).\ntermination_notice:\n  period: null\n  text: Strava may terminate\
  \ your access to the Strava API Materials immediately if you do not comply with the Service\n    Terms or this Agreement\nchange_notice:\n  period: null\n  text: Strava may modify or discontinue access to the Strava API at any time for any reason.\nrate_or_usage_limits_referenced:\n  text: Your use of the Strava API is subject to volume limits and other use restrictions.\n"
source_yaml_url: https://artifacts.apis.io/strava/terms/strava-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from Strava's own page on 2026-11-10.
synthetic: false
tags:
- Cycling
- Fitness
- Fitness Tracking
- Running
- Sports
---
