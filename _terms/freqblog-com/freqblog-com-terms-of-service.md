---
api_specs:
- filename: freqblog-com-audio-api-openapi.yml
  format: yaml
  label: freqblog-com Audio API
  slug: freqblog-com-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freqblog-com/openapi/freqblog-com-audio-api-openapi.yml
- filename: freqblog-com-backfill-api-openapi.yml
  format: yaml
  label: freqblog-com Backfill API
  slug: freqblog-com-backfill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freqblog-com/openapi/freqblog-com-backfill-api-openapi.yml
- filename: freqblog-com-catalog-api-openapi.yml
  format: yaml
  label: freqblog-com Catalog API
  slug: freqblog-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freqblog-com/openapi/freqblog-com-catalog-api-openapi.yml
- filename: freqblog-com-me-api-openapi.yml
  format: yaml
  label: freqblog-com Me API
  slug: freqblog-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freqblog-com/openapi/freqblog-com-me-api-openapi.yml
- filename: freqblog-com-request-free-key-api-openapi.yml
  format: yaml
  label: freqblog-com Request Free Key API
  slug: freqblog-com-request-free-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freqblog-com/openapi/freqblog-com-request-free-key-api-openapi.yml
- filename: freqblog-com-spotify-compat-api-openapi.yml
  format: yaml
  label: freqblog-com Spotify Compat API
  slug: freqblog-com-spotify-compat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freqblog-com/openapi/freqblog-com-spotify-compat-api-openapi.yml
- filename: freqblog-com-system-api-openapi.yml
  format: yaml
  label: freqblog-com System API
  slug: freqblog-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freqblog-com/openapi/freqblog-com-system-api-openapi.yml
- filename: freqblog-com-utility-api-openapi.yml
  format: yaml
  label: freqblog-com Utility API
  slug: freqblog-com-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freqblog-com/openapi/freqblog-com-utility-api-openapi.yml
claim_count: 13
description: ''
doc:
  attribution:
    required: true
    text: Credit “Audio analysis by FreqBlog” somewhere a user can reasonably find it — an about screen, credits panel or settings page is fine.
  caching:
    max_duration: null
    stance: conditional
    text: You may cache those values and serve them to any of your users rather than re-querying per user.
  change_notice:
    period: 14 days
    text: We will notify registered users by email at least 14 days before material changes take effect.
  effective_date: 'Last updated: 3 November 2026'
  governing_law:
    jurisdiction: England and Wales
    text: These terms are governed by the laws of England and Wales.
  liability_cap:
    text: Our maximum aggregate liability to you for any claim shall not exceed the fees you paid to us in the three months preceding the claim.
  permitted_use:
  - summary: Server-side API use and display inside own application, including paid products
    text: You may call the API server-side from your application, and display, store and use the audio-feature values we return — and values you derive from them — inside that application for your users, including where it is sold as a paid product.
  - summary: Non-commercial use on free keys
    text: A free key may be used for non-commercial purposes only.
  prohibited_use:
  - summary: Bulk catalogue reproduction or resale
    text: You must not use the API to reproduce or resell bulk catalog data
  - summary: Automated attacks, scraping or abuse
    text: Conduct automated attacks, scraping, or abuse against our infrastructure
  - summary: Resale or sublicensing of access
    text: Resell, redistribute, or sublicense access to our products without our written consent
  - summary: Creating extra accounts for free allowance
    text: Creating additional accounts to get more than the free allowance breaches these terms.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: It must not be exposed to anyone outside it as an API, feed, export or dataset, and must not be used to build a product whose purpose is supplying music metadata to third parties.
  termination_notice:
    period: 30 days
    text: Apart from a breach or suspected abuse (Section 14), or if we discontinue the service, we will give you at least 30 days' notice by email before withdrawing a free key.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: freqblog-com
provenance_date: '2026-11-09'
provider_name: freqblog-com
provider_slug: freqblog-com
slug: freqblog-com-terms-of-service
source_date: '2026-11-09'
source_filename: freqblog-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://freqblog.com/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: freqblog-com\naid: freqblog-com\nurl: https://freqblog.com/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: 3 November 2026'\npermitted_use:\n- summary: Server-side API use and display inside own application, including paid products\n  text: You may call the API server-side from your application, and display, store and use the audio-feature values\n    we return — and values you derive from them — inside that application for your users, including where it is\n    sold as a paid product.\n- summary: Non-commercial use on free keys\n  text: A free key may be used for non-commercial purposes\
  \ only.\nprohibited_use:\n- summary: Bulk catalogue reproduction or resale\n  text: You must not use the API to reproduce or resell bulk catalog data\n- summary: Automated attacks, scraping or abuse\n  text: Conduct automated attacks, scraping, or abuse against our infrastructure\n- summary: Resale or sublicensing of access\n  text: Resell, redistribute, or sublicense access to our products without our written consent\n- summary: Creating extra accounts for free allowance\n  text: Creating additional accounts to get more than the free allowance breaches these terms.\ncaching:\n  stance: conditional\n  max_duration: null\n  text: You may cache those values and serve them to any of your users rather than re-querying per user.\nredistribution:\n  stance: prohibited\n  text: It must not be exposed to anyone outside it as an API, feed, export or dataset, and must not be used to\n    build a product whose purpose is supplying music metadata to third parties.\nattribution:\n  required: true\n\
  \  text: Credit “Audio analysis by FreqBlog” somewhere a user can reasonably find it — an about screen, credits panel\n    or settings page is fine.\ngoverning_law:\n  jurisdiction: England and Wales\n  text: These terms are governed by the laws of England and Wales.\nliability_cap:\n  text: Our maximum aggregate liability to you for any claim shall not exceed the fees you paid to us in the three\n    months preceding the claim.\ntermination_notice:\n  period: 30 days\n  text: Apart from a breach or suspected abuse (Section 14), or if we discontinue the service, we will give you\n    at least 30 days' notice by email before withdrawing a free key.\nchange_notice:\n  period: 14 days\n  text: We will notify registered users by email at least 14 days before material changes take effect.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/freqblog-com/terms/freqblog-com-terms-of-service.yml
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
summary_line: 13 quoted statements, read from freqblog-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Music
- Audio
- Metadata
---
