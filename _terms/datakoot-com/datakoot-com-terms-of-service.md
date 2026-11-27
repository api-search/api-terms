---
api_specs:
- filename: datakoot-com-base-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Base Intel API
  slug: datakoot-com-base-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-base-intel-api-openapi.yml
- filename: datakoot-com-domain-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Domain Intel API
  slug: datakoot-com-domain-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-domain-intel-api-openapi.yml
- filename: datakoot-com-economy-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Economy Intel API
  slug: datakoot-com-economy-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-economy-intel-api-openapi.yml
- filename: datakoot-com-filings-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Filings Intel API
  slug: datakoot-com-filings-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-filings-intel-api-openapi.yml
- filename: datakoot-com-koot-api-openapi.yml
  format: yaml
  label: datakoot-com Koot API
  slug: datakoot-com-koot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-koot-api-openapi.yml
- filename: datakoot-com-market-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Market Intel API
  slug: datakoot-com-market-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-market-intel-api-openapi.yml
- filename: datakoot-com-package-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Package Intel API
  slug: datakoot-com-package-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-package-intel-api-openapi.yml
- filename: datakoot-com-regulatory-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Regulatory Intel API
  slug: datakoot-com-regulatory-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-regulatory-intel-api-openapi.yml
- filename: datakoot-com-security-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Security Intel API
  slug: datakoot-com-security-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-security-intel-api-openapi.yml
- filename: datakoot-com-weather-geo-api-openapi.yml
  format: yaml
  label: datakoot-com Weather & Geo API
  slug: datakoot-com-weather-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-weather-geo-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: true
    text: Where a source requires attribution (for example World Bank and OSV under CC-BY, or ECB data), that attribution is carried in the responses and must be preserved.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: We may modify, suspend, or discontinue any part of the Services, and may update these terms.
  effective_date: Last updated 24 October 2026
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: Our total liability for any claim will not exceed the greater of the amount you paid us in the twelve months before the claim, or fifty U.S. dollars.
  permitted_use:
  - summary: Automated agent access
    text: Automated agent access is expected and welcome, within the plan limits.
  - summary: AI agent use of data
    text: delivered in a form AI agents can use directly
  prohibited_use:
  - summary: Unlawful use
    text: use the Services for anything unlawful
  - summary: Circumventing limits
    text: attempt to break, overload, or circumvent rate limits or access controls
  - summary: Reselling raw bulk data
    text: resell raw bulk data as a competing dataset
  - summary: Violating upstream source terms
    text: use the Services in a way that violates the terms of the upstream data sources
  rate_or_usage_limits_referenced:
    text: The free tier allows 100 keyless calls per UTC day, counted per caller with no signup.
  redistribution:
    stance: conditional
    text: Domain and company registration data (WHOIS/RDAP) is provided for lookup and verification use; you may not redistribute it as a standalone commercial dataset.
  termination_notice:
    period: null
    text: We may suspend access that violates these terms.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: datakoot-com
provenance_date: '2026-11-09'
provider_name: datakoot-com
provider_slug: datakoot-com
slug: datakoot-com-terms-of-service
source_date: '2026-11-09'
source_filename: datakoot-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://datakoot.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: datakoot-com\naid: datakoot-com\nurl: https://datakoot.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Last updated 24 October 2026\npermitted_use:\n- summary: Automated agent access\n  text: Automated agent access is expected and welcome, within the plan limits.\n- summary: AI agent use of data\n  text: delivered in a form AI agents can use directly\nprohibited_use:\n- summary: Unlawful use\n  text: use the Services for anything unlawful\n- summary: Circumventing limits\n  text: attempt to break, overload, or circumvent rate limits or access controls\n- summary: Reselling raw bulk data\n  text: resell\
  \ raw bulk data as a competing dataset\n- summary: Violating upstream source terms\n  text: use the Services in a way that violates the terms of the upstream data sources\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: Domain and company registration data (WHOIS/RDAP) is provided for lookup and verification use; you may not\n    redistribute it as a standalone commercial dataset.\nattribution:\n  required: true\n  text: Where a source requires attribution (for example World Bank and OSV under CC-BY, or ECB data), that attribution\n    is carried in the responses and must be preserved.\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: Our total liability for any claim will not exceed the greater of the amount you paid us in the twelve months\n    before the claim, or fifty U.S. dollars.\ntermination_notice:\n  period: null\n  text: We may suspend access that violates these terms.\nchange_notice:\n\
  \  period: null\n  text: We may modify, suspend, or discontinue any part of the Services, and may update these terms.\nrate_or_usage_limits_referenced:\n  text: The free tier allows 100 keyless calls per UTC day, counted per caller with no signup.\n"
source_yaml_url: https://artifacts.apis.io/datakoot-com/terms/datakoot-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from datakoot-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data
- Artificial Intelligence
- Real-Time
- MCP
- Security
---
