---
api_specs:
- filename: fundz-acquisitions-api-openapi.yml
  format: yaml
  label: Fundz Acquisitions API
  slug: fundz-acquisitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundz/openapi/fundz-acquisitions-api-openapi.yml
- filename: fundz-agreements-api-openapi.yml
  format: yaml
  label: Fundz Agreements API
  slug: fundz-agreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundz/openapi/fundz-agreements-api-openapi.yml
- filename: fundz-crowdfundings-api-openapi.yml
  format: yaml
  label: Fundz Crowdfundings API
  slug: fundz-crowdfundings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundz/openapi/fundz-crowdfundings-api-openapi.yml
- filename: fundz-executives-api-openapi.yml
  format: yaml
  label: Fundz Executives API
  slug: fundz-executives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundz/openapi/fundz-executives-api-openapi.yml
- filename: fundz-fundings-api-openapi.yml
  format: yaml
  label: Fundz Fundings API
  slug: fundz-fundings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundz/openapi/fundz-fundings-api-openapi.yml
- filename: fundz-products-api-openapi.yml
  format: yaml
  label: Fundz Products API
  slug: fundz-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundz/openapi/fundz-products-api-openapi.yml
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
    period: null
    text: If we make material changes, we will provide notice through the Service or by other means.
  effective_date: 'Last Modified: October 1, 2026'
  governing_law:
    jurisdiction: Delaware
    text: These Terms shall be governed by and construed in accordance with the laws of the State of Delaware, without regard to its conflict of law principles.
  liability_cap:
    text: FUNDZ'S TOTAL AGGREGATE LIABILITY SHALL NOT EXCEED THE TOTAL FEES PAID BY YOU TO FUNDZ IN THE TWELVE (12) MONTHS PRECEDING THE EVENT GIVING RISE TO THE CLAIM.
  permitted_use:
  - summary: Agent API keys for internal use
    text: 'Metered Agent API keys are licensed for internal use only: the licensee''s own agents, workflows and team.'
  - summary: Website use on acceptance of terms
    text: The Fundz website is offered to you conditioned on your acceptance without modification of the terms, conditions, and notices contained herein.
  prohibited_use:
  - summary: No resale, scraping or competing use of data
    text: Except under a separate written data-licensing agreement, you may not resell, redistribute, scrape, or use Fundz data or API output to build, train, or improve a competing product, dataset, or model.
  - summary: No unlawful or damaging use
    text: You may not use the service in any manner that could damage, disable, overburden, or impair the Fundz servers or networks, or interfere with any other party's use and enjoyment of the service.
  rate_or_usage_limits_referenced:
    text: Metered usage is billed on the 1st for the prior month, subject to a $25 monthly minimum
  redistribution:
    stance: conditional
    text: Displaying Fundz data to the licensee's customers requires a Platform tier; white-label redistribution requires a Redistribution license.
  termination_notice:
    period: null
    text: Fundz may suspend or terminate your access to the Service at any time, with or without notice, for violations of these Terms, illegal use, or any activity that poses a risk to Fundz, its users, or its infrastructure.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Fundz
provenance_date: '2026-11-09'
provider_name: Fundz
provider_slug: fundz
slug: fundz-terms-of-service
source_date: '2026-11-09'
source_filename: fundz-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.fundz.net/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Fundz\naid: fundz\nurl: https://www.fundz.net/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last Modified: October 1, 2026'\npermitted_use:\n- summary: Agent API keys for internal use\n  text: 'Metered Agent API keys are licensed for internal use only: the licensee''s own agents, workflows and team.'\n- summary: Website use on acceptance of terms\n  text: The Fundz website is offered to you conditioned on your acceptance without modification of the terms, conditions,\n    and notices contained herein.\nprohibited_use:\n- summary: No resale, scraping or competing use of data\n  text: Except under a separate\
  \ written data-licensing agreement, you may not resell, redistribute, scrape, or use\n    Fundz data or API output to build, train, or improve a competing product, dataset, or model.\n- summary: No unlawful or damaging use\n  text: You may not use the service in any manner that could damage, disable, overburden, or impair the Fundz servers\n    or networks, or interfere with any other party's use and enjoyment of the service.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: Displaying Fundz data to the licensee's customers requires a Platform tier; white-label redistribution requires\n    a Redistribution license.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Delaware\n  text: These Terms shall be governed by and construed in accordance with the laws of the State of Delaware, without\n    regard to its conflict of law principles.\nliability_cap:\n  text: FUNDZ'S TOTAL AGGREGATE LIABILITY\
  \ SHALL NOT EXCEED THE TOTAL FEES PAID BY YOU TO FUNDZ IN THE TWELVE (12)\n    MONTHS PRECEDING THE EVENT GIVING RISE TO THE CLAIM.\ntermination_notice:\n  period: null\n  text: Fundz may suspend or terminate your access to the Service at any time, with or without notice, for violations\n    of these Terms, illegal use, or any activity that poses a risk to Fundz, its users, or its infrastructure.\nchange_notice:\n  period: null\n  text: If we make material changes, we will provide notice through the Service or by other means.\nrate_or_usage_limits_referenced:\n  text: Metered usage is billed on the 1st for the prior month, subject to a $25 monthly minimum\n"
source_yaml_url: https://artifacts.apis.io/fundz/terms/fundz-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 10 quoted statements, read from Fundz's own page on 2026-11-09.
synthetic: false
tags:
- Business Intelligence
- Funding
- Private Markets
- Mergers and Acquisitions
- SEC Filings
- Signals
- Sales Intelligence
- MCP
- Agents
---
