---
api_specs:
- filename: discogs-database-api-openapi.yml
  format: yaml
  label: Discogs Database API
  slug: discogs-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discogs/openapi/discogs-database-api-openapi.yml
- filename: discogs-image-api-openapi.yml
  format: yaml
  label: Discogs Image API
  slug: discogs-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discogs/openapi/discogs-image-api-openapi.yml
- filename: discogs-inventory-management-api-openapi.yml
  format: yaml
  label: Discogs Inventory Management API
  slug: discogs-inventory-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discogs/openapi/discogs-inventory-management-api-openapi.yml
- filename: discogs-marketplace-api-openapi.yml
  format: yaml
  label: Discogs Marketplace API
  slug: discogs-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discogs/openapi/discogs-marketplace-api-openapi.yml
- filename: discogs-user-collection-api-openapi.yml
  format: yaml
  label: Discogs User Collection API
  slug: discogs-user-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discogs/openapi/discogs-user-collection-api-openapi.yml
- filename: discogs-user-identity-api-openapi.yml
  format: yaml
  label: Discogs User Identity API
  slug: discogs-user-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discogs/openapi/discogs-user-identity-api-openapi.yml
- filename: discogs-user-lists-api-openapi.yml
  format: yaml
  label: Discogs User Lists API
  slug: discogs-user-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discogs/openapi/discogs-user-lists-api-openapi.yml
- filename: discogs-user-wantlist-api-openapi.yml
  format: yaml
  label: Discogs User Wantlist API
  slug: discogs-user-wantlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discogs/openapi/discogs-user-wantlist-api-openapi.yml
claim_count: 14
description: ''
doc:
  attribution:
    required: true
    text: 'You must display the following notice directly next to any data You use from the Discogs API: “Data provided by Discogs.”'
  caching:
    max_duration: null
    stance: conditional
    text: You may not cache or store the Content longer than is necessary to provide a service to Your application’s users.
  change_notice:
    period: null
    text: If We make any changes to the TOU that We believe to be material, then We will notify You directly (via account email or otherwise).
  effective_date: 'Last Updated: May 27th, 2025'
  governing_law:
    jurisdiction: Oregon, United States
    text: These TOU are governed by and interpreted in accordance with the laws of the State of Oregon in the United States of America, without regard to principles of conflicts of laws.
  liability_cap:
    text: WE SHALL NOT BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL OR EXEMPLARY DAMAGES, INCLUDING BUT NOT LIMITED TO, DAMAGES FOR LOSS OF PROFITS, GOODWILL, USE, DATA OR OTHER INTANGIBLE LOSSES
  permitted_use:
  - summary: Access user-generated API content
    text: Our API permits You and other developers to access user-generated Content contributed to the Discogs catalogue.
  - summary: Restricted Data license to build apps
    text: Discogs grants You a limited, personal, non-sublicensable, non-transferable, non-exclusive, revocable license to access and use the Restricted Data Content and Our API to create and run websites and applications.
  prohibited_use:
  - summary: No transfer of Restricted Data
    text: Transfer Restricted Data to any third party.
  - summary: No commercial use of Restricted Data
    text: Use Restricted Data for any commercial purposes.
  - summary: No circumventing rate limits
    text: Attempt to or actually circumvent Our rate limits, such as by creating additional API keys to overcome these limits.
  - summary: No scraping inconsistent with terms
    text: Use or attempt to use automated systems designed to access, analyze, or scrape Our online properties or applications, including Our API and/or the Content, in a way that is inconsistent with these TOU, unless expressly authorized in writing by Us.
  rate_or_usage_limits_referenced:
    text: We may apply rate limits and restrictions to the data fields displayed per application or service.
  redistribution:
    stance: prohibited
    text: Transfer Restricted Data to any third party.
  termination_notice:
    period: null
    text: We may terminate Your access to Our API at any time and for any reason, in Our sole discretion. You agree that the termination of Your access to Our API may be effected without prior notice
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Discogs
provenance_date: '2026-11-09'
provider_name: Discogs
provider_slug: discogs
slug: discogs-terms-of-service
source_date: '2026-11-09'
source_filename: discogs-terms-of-service.yml
source_heading: Terms of Service
source_page: https://support.discogs.com/hc/en-us/articles/360009334593-API-Terms-of-Use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Discogs\naid: discogs\nurl: https://support.discogs.com/hc/en-us/articles/360009334593-API-Terms-of-Use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last Updated: May 27th, 2025'\npermitted_use:\n- summary: Access user-generated API content\n  text: Our API permits You and other developers to access user-generated Content contributed to the Discogs catalogue.\n- summary: Restricted Data license to build apps\n  text: Discogs grants You a limited, personal, non-sublicensable, non-transferable, non-exclusive, revocable license\n    to access and use the Restricted Data Content and Our API to create and run\
  \ websites and applications.\nprohibited_use:\n- summary: No transfer of Restricted Data\n  text: Transfer Restricted Data to any third party.\n- summary: No commercial use of Restricted Data\n  text: Use Restricted Data for any commercial purposes.\n- summary: No circumventing rate limits\n  text: Attempt to or actually circumvent Our rate limits, such as by creating additional API keys to overcome these\n    limits.\n- summary: No scraping inconsistent with terms\n  text: Use or attempt to use automated systems designed to access, analyze, or scrape Our online properties or\n    applications, including Our API and/or the Content, in a way that is inconsistent with these TOU, unless expressly\n    authorized in writing by Us.\ncaching:\n  stance: conditional\n  max_duration: null\n  text: You may not cache or store the Content longer than is necessary to provide a service to Your application’s\n    users.\nredistribution:\n  stance: prohibited\n  text: Transfer Restricted Data to any\
  \ third party.\nattribution:\n  required: true\n  text: 'You must display the following notice directly next to any data You use from the Discogs API: “Data provided\n    by Discogs.”'\ngoverning_law:\n  jurisdiction: Oregon, United States\n  text: These TOU are governed by and interpreted in accordance with the laws of the State of Oregon in the United\n    States of America, without regard to principles of conflicts of laws.\nliability_cap:\n  text: WE SHALL NOT BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL OR EXEMPLARY DAMAGES,\n    INCLUDING BUT NOT LIMITED TO, DAMAGES FOR LOSS OF PROFITS, GOODWILL, USE, DATA OR OTHER INTANGIBLE LOSSES\ntermination_notice:\n  period: null\n  text: We may terminate Your access to Our API at any time and for any reason, in Our sole discretion. You agree\n    that the termination of Your access to Our API may be effected without prior notice\nchange_notice:\n  period: null\n  text: If We make any changes to the TOU that We believe\
  \ to be material, then We will notify You directly (via\n    account email or otherwise).\nrate_or_usage_limits_referenced:\n  text: We may apply rate limits and restrictions to the data fields displayed per application or service.\n"
source_yaml_url: https://artifacts.apis.io/discogs/terms/discogs-terms-of-service.yml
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
summary_line: 14 quoted statements, read from Discogs's own page on 2026-11-09.
synthetic: false
tags:
- Music
- Marketplace
- Catalog
- Community
- Vinyl
- Public APIs
---
