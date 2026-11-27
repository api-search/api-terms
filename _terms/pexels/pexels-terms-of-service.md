---
api_specs:
- filename: pexels-collections-api-openapi.yml
  format: yaml
  label: Pexels Collections API
  slug: pexels-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexels/openapi/pexels-collections-api-openapi.yml
- filename: pexels-photos-api-openapi.yml
  format: yaml
  label: Pexels Photos API
  slug: pexels-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexels/openapi/pexels-photos-api-openapi.yml
- filename: pexels-videos-api-openapi.yml
  format: yaml
  label: Pexels Videos API
  slug: pexels-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexels/openapi/pexels-videos-api-openapi.yml
claim_count: 13
description: ''
doc:
  attribution:
    required: false
    text: You do not need to credit Pexels or the contributor of Content when you use it, but it is certainly appreciated when you do so
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: We will seek to provide you with reasonable notice of any change to the Terms that, in our sole determination, materially adversely affect your rights or your use of the Service.
  effective_date: 'Last updated: October 20th, 2026'
  governing_law:
    jurisdiction: Federal Republic of Germany
    text: The law of the Federal Republic of Germany applies to the contractual relationship between the users and Pexels.
  liability_cap:
    text: PEXELS SHALL NOT BE LIABLE TO YOU OR TO ANY OTHER PERSON OR ENTITY FOR ANY GENERAL, PUNITIVE, SPECIAL, INDIRECT, CONSEQUENTIAL OR INCIDENTAL DAMAGES
  permitted_use:
  - summary: CC0 content, no attribution
    text: the CC0 Content can be used for all personal and commercial purposes without attributing the author/ content owner of the CC0 Content or Pexels.
  - summary: Pexels License download rights
    text: we grant you an irrevocable, worldwide, perpetual (or as long as allowed by law), non-exclusive and royalty-free right to download, use, copy, modify or adapt the Content for commercial or non-commercial purposes
  prohibited_use:
  - summary: No standalone sale or distribution
    text: You cannot sell or distribute the Content (either in digital or physical form) on a Standalone basis.
  - summary: Scraping and automated collection
    text: Data mining, extraction, scraping and the use of programs or robots for automatic data collection and/or extraction of digital data on the Service and/or the content available therein is strictly prohibited for all unauthorised purposes, including without limitation for machine learning purposes.
  - summary: Political or offensive contexts
    text: You cannot use any Content on or in conjunction with anything pornographic, obscene, offensive
  - summary: Trademarks and logos
    text: If Content depicts any trademarks, logos or brands (whether two- or three-dimensional), you cannot use that Content for commercial purposes in relation to goods and services
  rate_or_usage_limits_referenced:
    text: Bulk, large-scale or systematic copying of Content is strictly prohibited unless explicit permission has been granted by us.
  redistribution:
    stance: conditional
    text: You cannot sell or distribute the Content (either in digital or physical form) on a Standalone basis.
  termination_notice:
    period: null
    text: Upon termination, your right to use the Service will immediately cease.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Pexels
provenance_date: '2026-11-10'
provider_name: Pexels
provider_slug: pexels
slug: pexels-terms-of-service
source_date: '2026-11-10'
source_filename: pexels-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.pexels.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Pexels\naid: pexels\nurl: https://www.pexels.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: October 20th, 2026'\npermitted_use:\n- summary: CC0 content, no attribution\n  text: the CC0 Content can be used for all personal and commercial purposes without attributing the author/ content\n    owner of the CC0 Content or Pexels.\n- summary: Pexels License download rights\n  text: we grant you an irrevocable, worldwide, perpetual (or as long as allowed by law), non-exclusive and royalty-free\n    right to download, use, copy, modify or adapt the Content for commercial or non-commercial\
  \ purposes\nprohibited_use:\n- summary: No standalone sale or distribution\n  text: You cannot sell or distribute the Content (either in digital or physical form) on a Standalone basis.\n- summary: Scraping and automated collection\n  text: Data mining, extraction, scraping and the use of programs or robots for automatic data collection and/or\n    extraction of digital data on the Service and/or the content available therein is strictly prohibited for all\n    unauthorised purposes, including without limitation for machine learning purposes.\n- summary: Political or offensive contexts\n  text: You cannot use any Content on or in conjunction with anything pornographic, obscene, offensive\n- summary: Trademarks and logos\n  text: If Content depicts any trademarks, logos or brands (whether two- or three-dimensional), you cannot use that\n    Content for commercial purposes in relation to goods and services\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n\
  \  stance: conditional\n  text: You cannot sell or distribute the Content (either in digital or physical form) on a Standalone basis.\nattribution:\n  required: false\n  text: You do not need to credit Pexels or the contributor of Content when you use it, but it is certainly appreciated\n    when you do so\ngoverning_law:\n  jurisdiction: Federal Republic of Germany\n  text: The law of the Federal Republic of Germany applies to the contractual relationship between the users and\n    Pexels.\nliability_cap:\n  text: PEXELS SHALL NOT BE LIABLE TO YOU OR TO ANY OTHER PERSON OR ENTITY FOR ANY GENERAL, PUNITIVE, SPECIAL, INDIRECT,\n    CONSEQUENTIAL OR INCIDENTAL DAMAGES\ntermination_notice:\n  period: null\n  text: Upon termination, your right to use the Service will immediately cease.\nchange_notice:\n  period: null\n  text: We will seek to provide you with reasonable notice of any change to the Terms that, in our sole determination,\n    materially adversely affect your rights or your use\
  \ of the Service.\nrate_or_usage_limits_referenced:\n  text: Bulk, large-scale or systematic copying of Content is strictly prohibited unless explicit permission has\n    been granted by us.\n"
source_yaml_url: https://artifacts.apis.io/pexels/terms/pexels-terms-of-service.yml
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
summary_line: 13 quoted statements, read from Pexels's own page on 2026-11-10.
synthetic: false
tags:
- Photos
- Stock Media
- Video
---
