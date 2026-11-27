---
api_specs:
- filename: rottentomatoes-detailed-info-api-openapi.yml
  format: yaml
  label: Rotten Tomatoes Detailed Info API
  slug: rottentomatoes-detailed-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rottentomatoes/openapi/rottentomatoes-detailed-info-api-openapi.yml
- filename: rottentomatoes-dvd-lists-api-openapi.yml
  format: yaml
  label: Rotten Tomatoes DVD Lists API
  slug: rottentomatoes-dvd-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rottentomatoes/openapi/rottentomatoes-dvd-lists-api-openapi.yml
- filename: rottentomatoes-movie-lists-api-openapi.yml
  format: yaml
  label: Rotten Tomatoes Movie Lists API
  slug: rottentomatoes-movie-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rottentomatoes/openapi/rottentomatoes-movie-lists-api-openapi.yml
- filename: rottentomatoes-search-api-openapi.yml
  format: yaml
  label: Rotten Tomatoes Search API
  slug: rottentomatoes-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rottentomatoes/openapi/rottentomatoes-search-api-openapi.yml
- filename: rottentomatoes-top-level-lists-api-openapi.yml
  format: yaml
  label: Rotten Tomatoes Top Level Lists API
  slug: rottentomatoes-top-level-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rottentomatoes/openapi/rottentomatoes-top-level-lists-api-openapi.yml
claim_count: 11
description: ''
doc:
  attribution:
    required: true
    source: https://www.rottentomatoes.com/help_desk/licensing
    text: Brand attribution is required in every location where Rotten Tomatoes content is displayed.
  caching:
    max_duration: null
    stance: conditional
    text: You may not download (other than page caching) or modify the Services or any portion of them unless we have provided you with express written consent.
  change_notice:
    period: null
    text: We reserve the right, at our sole discretion, to modify these Terms any time by posting the amended Terms here with an updated “Last Updated” date above.
  effective_date: 'Last Updated: January 06, 2026'
  governing_law:
    jurisdiction: New York
    text: Except where prohibited by applicable law, the arbitrator shall apply the law of the state of New York without giving effect to any law that would result in the applicable of the law of any other jurisdiction.
  liability_cap:
    text: IN NO EVENT WILL THE FANDANGO PARTIES' AGGREGATE LIABILITY TO YOU IN CONNECTION WITH THE SITE AND SERVICES OR THESE TERMS EXCEED THE AMOUNT (IF ANY) PAID BY YOU TO FANDANGO IN THE SIX MONTHS IMMEDIATELY PRECEDING THE EVENT WHICH GAVE RISE TO THE LIABILITY, OR $10, WHICHEVER IS LESS.
  permitted_use:
  - summary: Personal, non-commercial use
    text: Our Site and other Services are for your personal and non-commercial use only.
  prohibited_use:
  - summary: Commercial or unauthorized use
    text: Use of the Services or any materials or content on the Services for any commercial or other unauthorized purpose is prohibited.
  - summary: Derivative use and data gathering
    text: You shall not make a derivative use of the Services (or any part thereof) for any purpose, nor shall you download or copy information of users, or otherwise engage in data mining or similar data gathering.
  - summary: Training AI on content
    text: use any content or portion of the Services for the purpose of directly or indirectly training, developing or improving a software tool or service, including any artificial intelligence tool, model, system or platform
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: Any form of transfer or sublicense, or unauthorized access, distribution, reproduction, copying, retransmission, publication, sale, or exploitation (commercial or otherwise), of any portion of the Services, including but not limited to any content, services, digital products, tools or products, is hereby expressly prohibited.
  termination_notice:
    period: null
    text: In its sole and absolute discretion, with or without notice to you, Fandango may change, suspend or terminate your use of and access to the Services
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Rotten Tomatoes
provenance_date: '2026-11-10'
provider_name: Rotten Tomatoes
provider_slug: rottentomatoes
slug: rottentomatoes-terms-of-service
source_date: '2026-11-10'
source_filename: rottentomatoes-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.rottentomatoes.com/policies/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Rotten Tomatoes\naid: rottentomatoes\nurl: https://www.rottentomatoes.com/policies/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\n  sources:\n  - https://www.rottentomatoes.com/help_desk/licensing\n  - https://www.rottentomatoes.com/policies/terms-of-use\neffective_date: 'Last Updated: January 06, 2026'\npermitted_use:\n- summary: Personal, non-commercial use\n  text: Our Site and other Services are for your personal and non-commercial use only.\nprohibited_use:\n- summary: Commercial or unauthorized use\n  text: Use of the Services or any materials or content on the Services for any commercial\
  \ or other unauthorized\n    purpose is prohibited.\n- summary: Derivative use and data gathering\n  text: You shall not make a derivative use of the Services (or any part thereof) for any purpose, nor shall you\n    download or copy information of users, or otherwise engage in data mining or similar data gathering.\n- summary: Training AI on content\n  text: use any content or portion of the Services for the purpose of directly or indirectly training, developing\n    or improving a software tool or service, including any artificial intelligence tool, model, system or platform\ncaching:\n  stance: conditional\n  max_duration: null\n  text: You may not download (other than page caching) or modify the Services or any portion of them unless we have\n    provided you with express written consent.\nredistribution:\n  stance: prohibited\n  text: Any form of transfer or sublicense, or unauthorized access, distribution, reproduction, copying, retransmission,\n    publication, sale, or exploitation\
  \ (commercial or otherwise), of any portion of the Services, including but\n    not limited to any content, services, digital products, tools or products, is hereby expressly prohibited.\nattribution:\n  required: true\n  text: Brand attribution is required in every location where Rotten Tomatoes content is displayed.\n  source: https://www.rottentomatoes.com/help_desk/licensing\ngoverning_law:\n  jurisdiction: New York\n  text: Except where prohibited by applicable law, the arbitrator shall apply the law of the state of New York without\n    giving effect to any law that would result in the applicable of the law of any other jurisdiction.\nliability_cap:\n  text: IN NO EVENT WILL THE FANDANGO PARTIES' AGGREGATE LIABILITY TO YOU IN CONNECTION WITH THE SITE AND SERVICES\n    OR THESE TERMS EXCEED THE AMOUNT (IF ANY) PAID BY YOU TO FANDANGO IN THE SIX MONTHS IMMEDIATELY PRECEDING THE\n    EVENT WHICH GAVE RISE TO THE LIABILITY, OR $10, WHICHEVER IS LESS.\ntermination_notice:\n  period: null\n\
  \  text: In its sole and absolute discretion, with or without notice to you, Fandango may change, suspend or terminate\n    your use of and access to the Services\nchange_notice:\n  period: null\n  text: We reserve the right, at our sole discretion, to modify these Terms any time by posting the amended Terms\n    here with an updated “Last Updated” date above.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/rottentomatoes/terms/rottentomatoes-terms-of-service.yml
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
summary_line: 11 quoted statements, read from Rotten Tomatoes's own page on 2026-11-10.
synthetic: false
tags:
- Movies
- Television
- Reviews
- Ratings
- Tomatometer
- Audience Score
- Entertainment
- Media
---
