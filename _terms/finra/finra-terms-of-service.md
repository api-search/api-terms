---
api_specs:
- filename: finra-async-api-openapi.yml
  format: yaml
  label: FINRA Async API
  slug: finra-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finra/openapi/finra-async-api-openapi.yml
- filename: finra-datasets-api-openapi.yml
  format: yaml
  label: FINRA Datasets API
  slug: finra-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finra/openapi/finra-datasets-api-openapi.yml
- filename: finra-metadata-api-openapi.yml
  format: yaml
  label: FINRA Metadata API
  slug: finra-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finra/openapi/finra-metadata-api-openapi.yml
- filename: finra-partitions-api-openapi.yml
  format: yaml
  label: FINRA Partitions API
  slug: finra-partitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finra/openapi/finra-partitions-api-openapi.yml
claim_count: 10
description: ''
doc:
  attribution:
    required: true
    text: Developer shall identify FINRA as the owner and source of that Licensed Data
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: FINRA may modify these Terms (including the Specific Terms) at any time by posting a revised version at the FINRA Developer Center, which modifications will become effective as of the first day of the calendar month following the month in which they were first posted
  effective_date: THESE TERMS OF SERVICE WERE LAST UPDATED ON MARCH 19, 2026.
  governing_law:
    jurisdiction: State of New York
    text: are to be construed in accordance with and governed by the Laws of the State of New York
  liability_cap:
    text: THE AGGREGATE LIABILITY OF THE FINRA PARTIES WILL NOT EXCEED $100.
  permitted_use:
  - summary: Licensed use of APIs and data by Authorized Users
    text: FINRA hereby grants to Developer a nonexclusive, non-transferable (except as set forth in Section 13.1), non-sublicensable, limited license to access and use the Licensed APIs to access and use the Licensed Data.
  - summary: Developer owns Resultant Data
    text: Unless otherwise specified in the Specific Terms, as between the Parties, and subject to FINRA’s rights in the Licensed Materials, Developer will own all rights in and to Resultant Data.
  prohibited_use:
  - summary: Bulk copying, scraping and data mining
    text: use any process other than the Licensed APIs to monitor or copy the Licensed Materials in bulk, or use any data mining, scraping, or harvesting tools (including robots)
  - summary: Competing products and reverse engineering
    text: use the Licensed Materials to create any algorithm, product, or service that competes with FINRA’s products or services
  - summary: Bulk distribution or service bureau use
    text: access or use the Licensed Materials in a manner that would be typically categorized as a bulk distributor or a service bureau.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: at least 15 days’ prior notice
    text: FINRA may terminate these Terms and/or Developer’s rights with respect to any Licensed Materials with or without cause, for any or no reason, upon at least 15 days’ prior notice to Developer as set forth in the API Program Terms.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: FINRA
provenance_date: '2026-11-09'
provider_name: FINRA
provider_slug: finra
slug: finra-terms-of-service
source_date: '2026-11-09'
source_filename: finra-terms-of-service.yml
source_heading: Terms of Service
source_page: https://developer.finra.org/finra-api-terms-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: FINRA\naid: finra\nurl: https://developer.finra.org/finra-api-terms-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: THESE TERMS OF SERVICE WERE LAST UPDATED ON MARCH 19, 2026.\npermitted_use:\n- summary: Licensed use of APIs and data by Authorized Users\n  text: FINRA hereby grants to Developer a nonexclusive, non-transferable (except as set forth in Section 13.1),\n    non-sublicensable, limited license to access and use the Licensed APIs to access and use the Licensed Data.\n- summary: Developer owns Resultant Data\n  text: Unless otherwise specified in the Specific Terms, as between the Parties, and\
  \ subject to FINRA’s rights\n    in the Licensed Materials, Developer will own all rights in and to Resultant Data.\nprohibited_use:\n- summary: Bulk copying, scraping and data mining\n  text: use any process other than the Licensed APIs to monitor or copy the Licensed Materials in bulk, or use any\n    data mining, scraping, or harvesting tools (including robots)\n- summary: Competing products and reverse engineering\n  text: use the Licensed Materials to create any algorithm, product, or service that competes with FINRA’s products\n    or services\n- summary: Bulk distribution or service bureau use\n  text: access or use the Licensed Materials in a manner that would be typically categorized as a bulk distributor\n    or a service bureau.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: true\n  text: Developer shall identify FINRA as the owner and source of that Licensed Data\ngoverning_law:\n\
  \  jurisdiction: State of New York\n  text: are to be construed in accordance with and governed by the Laws of the State of New York\nliability_cap:\n  text: THE AGGREGATE LIABILITY OF THE FINRA PARTIES WILL NOT EXCEED $100.\ntermination_notice:\n  period: at least 15 days’ prior notice\n  text: FINRA may terminate these Terms and/or Developer’s rights with respect to any Licensed Materials with or\n    without cause, for any or no reason, upon at least 15 days’ prior notice to Developer as set forth in the API\n    Program Terms.\nchange_notice:\n  period: null\n  text: FINRA may modify these Terms (including the Specific Terms) at any time by posting a revised version at\n    the FINRA Developer Center, which modifications will become effective as of the first day of the calendar month\n    following the month in which they were first posted\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/finra/terms/finra-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
summary_line: 10 quoted statements, read from FINRA's own page on 2026-11-09.
synthetic: false
tags:
- Compliance
- Finance
- Regulations
- Securities
- Market Data
---
