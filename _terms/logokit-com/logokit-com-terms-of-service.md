---
api_specs:
- filename: logokit-com-brand-api-api-openapi.yml
  format: yaml
  label: logokit-com Brand API
  slug: logokit-com-brand-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logokit-com/openapi/logokit-com-brand-api-api-openapi.yml
- filename: logokit-com-crypto-logo-api-api-openapi.yml
  format: yaml
  label: logokit-com Crypto Logo API
  slug: logokit-com-crypto-logo-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logokit-com/openapi/logokit-com-crypto-logo-api-api-openapi.yml
- filename: logokit-com-logo-api-api-openapi.yml
  format: yaml
  label: logokit-com Logo API
  slug: logokit-com-logo-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logokit-com/openapi/logokit-com-logo-api-api-openapi.yml
- filename: logokit-com-stock-logo-api-api-openapi.yml
  format: yaml
  label: logokit-com Stock Logo API
  slug: logokit-com-stock-logo-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logokit-com/openapi/logokit-com-stock-logo-api-api-openapi.yml
claim_count: 14
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: thirty (30) days
    stance: conditional
    text: Cached Logo Assets must be refreshed from the Service or deleted within thirty (30) days of retrieval.
  change_notice:
    period: null
    text: Users will be notified of any changes via email or an announcement on the LogoKit website.
  effective_date: Last updated on September 17, 2026
  governing_law:
    jurisdiction: Czech Republic
    text: Any disputes arising out of or in connection with these Terms shall be governed by and construed in accordance with the laws of the Czech Republic, without regard to its conflict of law provisions.
  liability_cap:
    text: The Company's liability shall be limited to the amount paid by User to the Company in the six (6) months preceding the event giving rise to the liability.
  permitted_use:
  - summary: Access logos for identification and informational purposes
    text: The Service is designed to enable developers to integrate these Logo Assets into their applications, websites, and services for identification and informational purposes.
  - summary: Enterprise server-side access and caching
    text: Users with an active Enterprise subscription may access Logo Assets through server-side API requests and cache and serve them from their own servers or CDN for display in their applications, websites, and services.
  prohibited_use:
  - summary: No reselling or redistributing assets as standalone data
    text: Reselling or redistributing Logo Assets as a standalone API, database, or data file
  - summary: No implied endorsement
    text: Using Logo Assets in a manner that suggests endorsement by or affiliation with the brand owner
  - summary: No scraping or caching outside permitted terms
    text: Extracting, scraping, or caching Logo Assets, except as permitted under Section 2.4 or a separate written agreement with the Company
  - summary: No reverse engineering
    text: Attempting to reverse engineer, decompile, or disassemble any part of the Service
  - summary: No modification or combination of logos
    text: Modify Logo Assets or combine them with other words, symbols, or designs
  rate_or_usage_limits_referenced:
    text: Use remains subject to the plan's published usage allowances.
  redistribution:
    stance: prohibited
    text: Reselling or redistributing Logo Assets as a standalone API, database, or data file
  termination_notice:
    period: null
    text: The Company reserves the right to terminate a User's access to the Service immediately and without prior notice, at its sole discretion.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: logokit-com
provenance_date: '2026-11-09'
provider_name: logokit-com
provider_slug: logokit-com
slug: logokit-com-terms-of-service
source_date: '2026-11-09'
source_filename: logokit-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://logokit.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: logokit-com\naid: logokit-com\nurl: https://logokit.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Last updated on September 17, 2026\npermitted_use:\n- summary: Access logos for identification and informational purposes\n  text: The Service is designed to enable developers to integrate these Logo Assets into their applications, websites,\n    and services for identification and informational purposes.\n- summary: Enterprise server-side access and caching\n  text: Users with an active Enterprise subscription may access Logo Assets through server-side API requests and\n    cache and serve them from\
  \ their own servers or CDN for display in their applications, websites, and services.\nprohibited_use:\n- summary: No reselling or redistributing assets as standalone data\n  text: Reselling or redistributing Logo Assets as a standalone API, database, or data file\n- summary: No implied endorsement\n  text: Using Logo Assets in a manner that suggests endorsement by or affiliation with the brand owner\n- summary: No scraping or caching outside permitted terms\n  text: Extracting, scraping, or caching Logo Assets, except as permitted under Section 2.4 or a separate written\n    agreement with the Company\n- summary: No reverse engineering\n  text: Attempting to reverse engineer, decompile, or disassemble any part of the Service\n- summary: No modification or combination of logos\n  text: Modify Logo Assets or combine them with other words, symbols, or designs\ncaching:\n  stance: conditional\n  max_duration: thirty (30) days\n  text: Cached Logo Assets must be refreshed from the Service\
  \ or deleted within thirty (30) days of retrieval.\nredistribution:\n  stance: prohibited\n  text: Reselling or redistributing Logo Assets as a standalone API, database, or data file\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Czech Republic\n  text: Any disputes arising out of or in connection with these Terms shall be governed by and construed in accordance\n    with the laws of the Czech Republic, without regard to its conflict of law provisions.\nliability_cap:\n  text: The Company's liability shall be limited to the amount paid by User to the Company in the six (6) months\n    preceding the event giving rise to the liability.\ntermination_notice:\n  period: null\n  text: The Company reserves the right to terminate a User's access to the Service immediately and without prior\n    notice, at its sole discretion.\nchange_notice:\n  period: null\n  text: Users will be notified of any changes via email or an announcement on the LogoKit website.\nrate_or_usage_limits_referenced:\n\
  \  text: Use remains subject to the plan's published usage allowances.\n"
source_yaml_url: https://artifacts.apis.io/logokit-com/terms/logokit-com-terms-of-service.yml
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
summary_line: 14 quoted statements, read from logokit-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Logo
- Branding
- Data
---
