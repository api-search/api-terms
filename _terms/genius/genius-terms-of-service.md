---
api_specs:
- filename: genius-account-api-openapi.yml
  format: yaml
  label: Genius Account API
  slug: genius-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-account-api-openapi.yml
- filename: genius-albums-api-openapi.yml
  format: yaml
  label: Genius Albums API
  slug: genius-albums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-albums-api-openapi.yml
- filename: genius-annotations-api-openapi.yml
  format: yaml
  label: Genius Annotations API
  slug: genius-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-annotations-api-openapi.yml
- filename: genius-artists-api-openapi.yml
  format: yaml
  label: Genius Artists API
  slug: genius-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-artists-api-openapi.yml
- filename: genius-referents-api-openapi.yml
  format: yaml
  label: Genius Referents API
  slug: genius-referents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-referents-api-openapi.yml
- filename: genius-search-api-openapi.yml
  format: yaml
  label: Genius Search API
  slug: genius-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-search-api-openapi.yml
- filename: genius-songs-api-openapi.yml
  format: yaml
  label: Genius Songs API
  slug: genius-songs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-songs-api-openapi.yml
- filename: genius-users-api-openapi.yml
  format: yaml
  label: Genius Users API
  slug: genius-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-users-api-openapi.yml
- filename: genius-web-pages-api-openapi.yml
  format: yaml
  label: Genius Web Pages API
  slug: genius-web-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genius/openapi/genius-web-pages-api-openapi.yml
claim_count: 10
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
    period: seven (7) days
    text: If we modify these Terms, we will post a notice at the top of our Service for a period of seven (7) days.
  effective_date: 'Last Updated: January 13, 2026'
  governing_law:
    jurisdiction: New York
    text: These Terms will be governed by the internal substantive laws of the State of New York, without respect to its conflict of laws principles.
  liability_cap:
    text: IN NO EVENT SHALL GENIUS' TOTAL LIABILITY TO YOU FOR ALL DAMAGES, LOSSES OR CAUSES OF ACTION EXCEED THE AMOUNT YOU HAVE PAID GENIUS IN THE LAST SIX (6) MONTHS, OR, IF GREATER, FIFTY DOLLARS ($50).
  permitted_use:
  - summary: Limited personal-use license to the Service
    text: Subject to the terms and conditions of these Terms, you are hereby granted a non-exclusive, limited, non-transferable, freely revocable license to use the Service as permitted by the features of the Service.
  - summary: Personal use only
    text: The Service is for your personal use and may not be used for direct commercial endeavors without the express written consent of Genius.
  prohibited_use:
  - summary: No scraping, data mining, or AI use
    text: In connection with your use of the Service you shall not engage in or use any data mining, robots, scraping or similar data gathering or extraction methods, including for any purposes related to AI machine learning/use on AI platforms.
  - summary: No harvesting of Service contents by automated scripts
    text: harvesting or collecting, through use of automated scripts or otherwise, the contents of the Service or email addresses, contact information or other private information of other Users from the Service for any purpose
  rate_or_usage_limits_referenced:
    text: You acknowledge that Genius may establish general practices and limits concerning use of the Service, including without limitation the maximum period of time that data or other content will be retained by Genius and the maximum storage space
  redistribution:
    stance: prohibited
    text: you agree not to sell, license, rent, modify, distribute, copy, reproduce, transmit, publicly display, publicly perform, publish, adapt, edit or create derivative works from any Genius Content.
  termination_notice:
    period: null
    text: You agree that any termination of your access to the Service under any provision of these Terms may be effected without prior notice
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Genius
provenance_date: '2026-11-09'
provider_name: Genius
provider_slug: genius
slug: genius-terms-of-service
source_date: '2026-11-09'
source_filename: genius-terms-of-service.yml
source_heading: Terms of Service
source_page: https://genius.com/static/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Genius\naid: genius\nurl: https://genius.com/static/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last Updated: January 13, 2026'\npermitted_use:\n- summary: Limited personal-use license to the Service\n  text: Subject to the terms and conditions of these Terms, you are hereby granted a non-exclusive, limited, non-transferable,\n    freely revocable license to use the Service as permitted by the features of the Service.\n- summary: Personal use only\n  text: The Service is for your personal use and may not be used for direct commercial endeavors without the express\n    written consent of Genius.\n\
  prohibited_use:\n- summary: No scraping, data mining, or AI use\n  text: In connection with your use of the Service you shall not engage in or use any data mining, robots, scraping\n    or similar data gathering or extraction methods, including for any purposes related to AI machine learning/use\n    on AI platforms.\n- summary: No harvesting of Service contents by automated scripts\n  text: harvesting or collecting, through use of automated scripts or otherwise, the contents of the Service or\n    email addresses, contact information or other private information of other Users from the Service for any purpose\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: you agree not to sell, license, rent, modify, distribute, copy, reproduce, transmit, publicly display, publicly\n    perform, publish, adapt, edit or create derivative works from any Genius Content.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction:\
  \ New York\n  text: These Terms will be governed by the internal substantive laws of the State of New York, without respect\n    to its conflict of laws principles.\nliability_cap:\n  text: IN NO EVENT SHALL GENIUS' TOTAL LIABILITY TO YOU FOR ALL DAMAGES, LOSSES OR CAUSES OF ACTION EXCEED THE\n    AMOUNT YOU HAVE PAID GENIUS IN THE LAST SIX (6) MONTHS, OR, IF GREATER, FIFTY DOLLARS ($50).\ntermination_notice:\n  period: null\n  text: You agree that any termination of your access to the Service under any provision of these Terms may be effected\n    without prior notice\nchange_notice:\n  period: seven (7) days\n  text: If we modify these Terms, we will post a notice at the top of our Service for a period of seven (7) days.\nrate_or_usage_limits_referenced:\n  text: You acknowledge that Genius may establish general practices and limits concerning use of the Service, including\n    without limitation the maximum period of time that data or other content will be retained by Genius and the\n\
  \    maximum storage space\n"
source_yaml_url: https://artifacts.apis.io/genius/terms/genius-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 10 quoted statements, read from Genius's own page on 2026-11-09.
synthetic: false
tags:
- Music
- Lyrics
- Annotation
- Crowdsourced
- Reference Data
- Public APIs
---
