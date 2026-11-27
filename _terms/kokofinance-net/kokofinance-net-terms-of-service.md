---
api_specs:
- filename: kokofinance-net-billing-api-openapi.yml
  format: yaml
  label: kokofinance-net Billing API
  slug: kokofinance-net-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kokofinance-net/openapi/kokofinance-net-billing-api-openapi.yml
- filename: kokofinance-net-cards-api-openapi.yml
  format: yaml
  label: kokofinance-net Cards API
  slug: kokofinance-net-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kokofinance-net/openapi/kokofinance-net-cards-api-openapi.yml
- filename: kokofinance-net-developers-api-openapi.yml
  format: yaml
  label: kokofinance-net Developers API
  slug: kokofinance-net-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kokofinance-net/openapi/kokofinance-net-developers-api-openapi.yml
- filename: kokofinance-net-intelligence-api-openapi.yml
  format: yaml
  label: kokofinance-net Intelligence API
  slug: kokofinance-net-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kokofinance-net/openapi/kokofinance-net-intelligence-api-openapi.yml
- filename: kokofinance-net-international-api-openapi.yml
  format: yaml
  label: kokofinance-net International API
  slug: kokofinance-net-international-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kokofinance-net/openapi/kokofinance-net-international-api-openapi.yml
- filename: kokofinance-net-platform-api-openapi.yml
  format: yaml
  label: kokofinance-net Platform API
  slug: kokofinance-net-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kokofinance-net/openapi/kokofinance-net-platform-api-openapi.yml
- filename: kokofinance-net-portfolio-api-openapi.yml
  format: yaml
  label: kokofinance-net Portfolio API
  slug: kokofinance-net-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kokofinance-net/openapi/kokofinance-net-portfolio-api-openapi.yml
- filename: kokofinance-net-reference-api-openapi.yml
  format: yaml
  label: kokofinance-net Reference API
  slug: kokofinance-net-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kokofinance-net/openapi/kokofinance-net-reference-api-openapi.yml
claim_count: 14
description: ''
doc:
  attribution:
    required: true
    text: Attribute KoKo as the data source when displaying our data to your end users, unless otherwise agreed
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: We will make reasonable efforts to notify platform and data licensing customers of material changes.
  effective_date: 'Last Updated: July 2026'
  governing_law:
    jurisdiction: Virginia, USA
    text: These Terms & Conditions are governed by the laws of the Commonwealth of Virginia, USA.
  liability_cap:
    text: In no event shall KoKo's total liability exceed the fees paid by you to KoKo in the twelve (12) months preceding the claim
  permitted_use:
  - summary: Consumer personal use
    text: Access to the KoKo website and consumer-facing tools for personal, non-commercial use.
  - summary: Platform use within own products
    text: Programmatic access to KoKo data and tools for use within your own products and services.
  - summary: Data licensing internal and client deliverables
    text: Data licensing customers may use KoKo data within their organization and in deliverables to their clients, subject to the restrictions in Section 10.
  prohibited_use:
  - summary: No scraping outside API
    text: Scrape, crawl, or use automated means to extract data from our website outside of authorized API access
  - summary: No raw feed resale
    text: Resell or redistribute raw KoKo data feeds without a data licensing agreement
  - summary: No competing derived product
    text: Create a competing data product substantially derived from KoKo data
  - summary: No reverse engineering
    text: Reverse engineer our proprietary calculations or methodology
  rate_or_usage_limits_referenced:
    text: Subject to your subscription plan's rate limits, usage quotas, and permitted use cases.
  redistribution:
    stance: conditional
    text: may not resell, sublicense, or redistribute raw data feeds to third parties
  termination_notice:
    period: null
    text: You must discontinue use of any KoKo data in your products or deliverables within thirty (30) days of termination, unless otherwise specified in your agreement.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: kokofinance-net
provenance_date: '2026-11-09'
provider_name: kokofinance-net
provider_slug: kokofinance-net
slug: kokofinance-net-terms-of-service
source_date: '2026-11-09'
source_filename: kokofinance-net-terms-of-service.yml
source_heading: Terms of Service
source_page: https://kokofinance.net/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: kokofinance-net\naid: kokofinance-net\nurl: https://kokofinance.net/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last Updated: July 2026'\npermitted_use:\n- summary: Consumer personal use\n  text: Access to the KoKo website and consumer-facing tools for personal, non-commercial use.\n- summary: Platform use within own products\n  text: Programmatic access to KoKo data and tools for use within your own products and services.\n- summary: Data licensing internal and client deliverables\n  text: Data licensing customers may use KoKo data within their organization and in deliverables to their clients,\n\
  \    subject to the restrictions in Section 10.\nprohibited_use:\n- summary: No scraping outside API\n  text: Scrape, crawl, or use automated means to extract data from our website outside of authorized API access\n- summary: No raw feed resale\n  text: Resell or redistribute raw KoKo data feeds without a data licensing agreement\n- summary: No competing derived product\n  text: Create a competing data product substantially derived from KoKo data\n- summary: No reverse engineering\n  text: Reverse engineer our proprietary calculations or methodology\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: may not resell, sublicense, or redistribute raw data feeds to third parties\nattribution:\n  required: true\n  text: Attribute KoKo as the data source when displaying our data to your end users, unless otherwise agreed\ngoverning_law:\n  jurisdiction: Virginia, USA\n  text: These Terms & Conditions are governed by the laws of the\
  \ Commonwealth of Virginia, USA.\nliability_cap:\n  text: In no event shall KoKo's total liability exceed the fees paid by you to KoKo in the twelve (12) months preceding\n    the claim\ntermination_notice:\n  period: null\n  text: You must discontinue use of any KoKo data in your products or deliverables within thirty (30) days of termination,\n    unless otherwise specified in your agreement.\nchange_notice:\n  period: null\n  text: We will make reasonable efforts to notify platform and data licensing customers of material changes.\nrate_or_usage_limits_referenced:\n  text: Subject to your subscription plan's rate limits, usage quotas, and permitted use cases.\n"
source_yaml_url: https://artifacts.apis.io/kokofinance-net/terms/kokofinance-net-terms-of-service.yml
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
summary_line: 14 quoted statements, read from kokofinance-net's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Credit Cards
- MCP
---
