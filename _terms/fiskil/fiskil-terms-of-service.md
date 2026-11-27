---
api_specs:
- filename: fiskil-auth-api-openapi.yml
  format: yaml
  label: FISKIL Auth API
  slug: fiskil-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiskil/openapi/fiskil-auth-api-openapi.yml
- filename: fiskil-banking-api-openapi.yml
  format: yaml
  label: FISKIL Banking API
  slug: fiskil-banking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiskil/openapi/fiskil-banking-api-openapi.yml
- filename: fiskil-common-api-openapi.yml
  format: yaml
  label: FISKIL Common API
  slug: fiskil-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiskil/openapi/fiskil-common-api-openapi.yml
- filename: fiskil-consent-api-openapi.yml
  format: yaml
  label: FISKIL Consent API
  slug: fiskil-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiskil/openapi/fiskil-consent-api-openapi.yml
- filename: fiskil-end-users-api-openapi.yml
  format: yaml
  label: FISKIL End users API
  slug: fiskil-end-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiskil/openapi/fiskil-end-users-api-openapi.yml
- filename: fiskil-energy-api-openapi.yml
  format: yaml
  label: FISKIL Energy API
  slug: fiskil-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiskil/openapi/fiskil-energy-api-openapi.yml
- filename: fiskil-institutions-api-openapi.yml
  format: yaml
  label: FISKIL Institutions API
  slug: fiskil-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiskil/openapi/fiskil-institutions-api-openapi.yml
- filename: fiskil-transactions-api-openapi.yml
  format: yaml
  label: FISKIL Transactions API
  slug: fiskil-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiskil/openapi/fiskil-transactions-api-openapi.yml
claim_count: 11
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
    text: We will notify you of material changes via email or our platform.
  governing_law:
    jurisdiction: Australia
    text: These Terms are governed by the laws of Australia.
  liability_cap:
    text: Fiskil's total liability is limited to the amount you have paid for the services in the last six months.
  permitted_use:
  - summary: Non-exclusive access to services
    text: Fiskil grants you a non-exclusive, non-transferable, and revocable right to access and use Fiskil's services for the intended purposes.
  prohibited_use:
  - summary: Reverse engineering and derivative works
    text: Attempt to reverse engineer, decompile, disassemble, or otherwise discover the source code or algorithms of the services. Modify, translate, or create derivative works based on the services.
  - summary: Resale or distribution of services or derived data
    text: Sell, resell, license, sublicense, or distribute the services or data derived from the services to any third party.
  - summary: Unlawful use
    text: Use the services for any unlawful or unauthorized purpose.
  - summary: Public performance disclosure
    text: Publicly disseminate performance information about the services without prior written approval from Fiskil.
  - summary: Consumer report use
    text: Use the services in any manner that could be deemed a "consumer report" under the Fair Credit Reporting Act (FCRA) or similar regulation.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: Sell, resell, license, sublicense, or distribute the services or data derived from the services to any third party.
  termination_notice:
    period: null
    text: You may terminate your account at any time by contacting Fiskil support at support@fiskil.com.au.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: FISKIL
provenance_date: '2026-11-09'
provider_name: FISKIL
provider_slug: fiskil
slug: fiskil-terms-of-service
source_date: '2026-11-09'
source_filename: fiskil-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.fiskil.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: FISKIL\naid: fiskil\nurl: https://www.fiskil.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Non-exclusive access to services\n  text: Fiskil grants you a non-exclusive, non-transferable, and revocable right to access and use Fiskil's services\n    for the intended purposes.\nprohibited_use:\n- summary: Reverse engineering and derivative works\n  text: Attempt to reverse engineer, decompile, disassemble, or otherwise discover the source code or algorithms\n    of the services. Modify, translate, or create derivative works based on the services.\n- summary:\
  \ Resale or distribution of services or derived data\n  text: Sell, resell, license, sublicense, or distribute the services or data derived from the services to any third\n    party.\n- summary: Unlawful use\n  text: Use the services for any unlawful or unauthorized purpose.\n- summary: Public performance disclosure\n  text: Publicly disseminate performance information about the services without prior written approval from Fiskil.\n- summary: Consumer report use\n  text: Use the services in any manner that could be deemed a \"consumer report\" under the Fair Credit Reporting\n    Act (FCRA) or similar regulation.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: Sell, resell, license, sublicense, or distribute the services or data derived from the services to any third\n    party.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Australia\n  text: These Terms are governed by the laws of Australia.\n\
  liability_cap:\n  text: Fiskil's total liability is limited to the amount you have paid for the services in the last six months.\ntermination_notice:\n  period: null\n  text: You may terminate your account at any time by contacting Fiskil support at support@fiskil.com.au.\nchange_notice:\n  period: null\n  text: We will notify you of material changes via email or our platform.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/fiskil/terms/fiskil-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
summary_line: 11 quoted statements, read from FISKIL's own page on 2026-11-09.
synthetic: false
tags:
- Open Banking
- Data Sharing
- Financial Services
- API Platform
- North America
---
