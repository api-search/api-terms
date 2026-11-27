---
api_specs:
- filename: tavily-crawl-api-openapi.yml
  format: yaml
  label: Tavily Crawl API
  slug: tavily-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavily/openapi/tavily-crawl-api-openapi.yml
- filename: tavily-extract-api-openapi.yml
  format: yaml
  label: Tavily Extract API
  slug: tavily-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavily/openapi/tavily-extract-api-openapi.yml
- filename: tavily-map-api-openapi.yml
  format: yaml
  label: Tavily Map API
  slug: tavily-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavily/openapi/tavily-map-api-openapi.yml
- filename: tavily-research-api-openapi.yml
  format: yaml
  label: Tavily Research API
  slug: tavily-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavily/openapi/tavily-research-api-openapi.yml
- filename: tavily-search-api-openapi.yml
  format: yaml
  label: Tavily Search API
  slug: tavily-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavily/openapi/tavily-search-api-openapi.yml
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
    text: null
  effective_date: 'Last updated: May 4, 2026'
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: EXCEED THE FEES ACTUALLY PAID BY CUSTOMER TO TAVILY IN THE THREE (3) MONTHS PRIOR TO THE EVENT GIVING RISE TO THE LIABILITY
  permitted_use:
  - summary: Internal business use via API and Customer Applications
    text: solely for Customer’s internal business purposes and in accordance with the Services’ documentation
  prohibited_use:
  - summary: Competitive product building
    text: (v) access the Services in order to build a competitive product or service;
  - summary: Data mining, robots or extraction (except reasonable API use)
    text: (viii) use any data mining, robots, or similar data gathering or extraction methods through the Services (provided, that reasonable use of Tavily APIs in accordance with this Agreement will not constitute a violation of this subsection);
  - summary: Reselling or sublicensing the Services
    text: (ii) license, sublicense, resell, distribute, lease, rent, lend, transfer, assign or otherwise dispose of the Services
  - summary: Automated decisions with significant adverse impact
    text: (xvi) use the Services or the Output to make automated decisions without human oversight that have a significant adverse impact on individual rights in high-risk areas such as employment, healthcare, finance, legal, housing, insurance or social benefits
  rate_or_usage_limits_referenced:
    text: The Customer may not exceed the number of API calls (or other usage limitations, if any) expressly specified in the Order Form
  redistribution:
    stance: prohibited
    text: (ii) license, sublicense, resell, distribute, lease, rent, lend, transfer, assign or otherwise dispose of the Services (provided, that integration of the Services in Customer Applications in accordance with this Agreement will not constitute a violation of this subsection);
  termination_notice:
    period: thirty (30) days’ prior to the next billing cycle or Subscription renewal date
    text: if such is not identified then with written notice to Tavily at least thirty (30) days’ prior to the next billing cycle or Subscription renewal date.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Tavily
provenance_date: '2026-11-10'
provider_name: Tavily
provider_slug: tavily
slug: tavily-terms-of-service
source_date: '2026-11-10'
source_filename: tavily-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.tavily.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Tavily\naid: tavily\nurl: https://www.tavily.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: 'Last updated: May 4, 2026'\npermitted_use:\n- summary: Internal business use via API and Customer Applications\n  text: solely for Customer’s internal business purposes and in accordance with the Services’ documentation\nprohibited_use:\n- summary: Competitive product building\n  text: (v) access the Services in order to build a competitive product or service;\n- summary: Data mining, robots or extraction (except reasonable API use)\n  text: (viii) use any data mining, robots, or similar\
  \ data gathering or extraction methods through the Services\n    (provided, that reasonable use of Tavily APIs in accordance with this Agreement will not constitute a violation\n    of this subsection);\n- summary: Reselling or sublicensing the Services\n  text: (ii) license, sublicense, resell, distribute, lease, rent, lend, transfer, assign or otherwise dispose of\n    the Services\n- summary: Automated decisions with significant adverse impact\n  text: (xvi) use the Services or the Output to make automated decisions without human oversight that have a significant\n    adverse impact on individual rights in high-risk areas such as employment, healthcare, finance, legal, housing,\n    insurance or social benefits\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: (ii) license, sublicense, resell, distribute, lease, rent, lend, transfer, assign or otherwise dispose of\n    the Services (provided, that integration of the Services\
  \ in Customer Applications in accordance with this Agreement\n    will not constitute a violation of this subsection);\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: EXCEED THE FEES ACTUALLY PAID BY CUSTOMER TO TAVILY IN THE THREE (3) MONTHS PRIOR TO THE EVENT GIVING RISE\n    TO THE LIABILITY\ntermination_notice:\n  period: thirty (30) days’ prior to the next billing cycle or Subscription renewal date\n  text: if such is not identified then with written notice to Tavily at least thirty (30) days’ prior to the next\n    billing cycle or Subscription renewal date.\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: The Customer may not exceed the number of API calls (or other usage limitations, if any) expressly specified\n    in the Order Form\n"
source_yaml_url: https://artifacts.apis.io/tavily/terms/tavily-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- liability_cap
- termination_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from Tavily's own page on 2026-11-10.
synthetic: false
tags:
- Search
- Web Search
- AI Agents
- LLM
- Extract
- Crawl
- Sitemap
- Research
- REST
- LangChain
- LlamaIndex
- Real-Time
- A2A
---
