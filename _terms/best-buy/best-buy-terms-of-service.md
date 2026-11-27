---
api_specs:
- filename: best-buy-products-api-openapi.yml
  format: yaml
  label: Best Buy Products API
  slug: best-buy-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/best-buy/openapi/best-buy-products-api-openapi.yml
- filename: best-buy-recommendations-api-openapi.yml
  format: yaml
  label: Best Buy Recommendations API
  slug: best-buy-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/best-buy/openapi/best-buy-recommendations-api-openapi.yml
- filename: best-buy-stores-api-openapi.yml
  format: yaml
  label: Best Buy Stores API
  slug: best-buy-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/best-buy/openapi/best-buy-stores-api-openapi.yml
claim_count: 14
description: ''
doc:
  attribution:
    required: true
    text: You must clearly and conspicuously attribute the source of all Content as received from Best Buy.
  caching:
    max_duration: seventy-two (72) hours
    stance: conditional
    text: store or cache any Content except on a temporary basis not to exceed seventy-two (72) hours solely as necessary to provide better response times for displaying such Content.
  change_notice:
    period: null
    text: We may change the Terms at any time, by posting amended Terms on the Best Buy Developer website.
  effective_date: Last updated, February 23, 2021
  governing_law:
    jurisdiction: Federal Arbitration Act (arbitration provision only)
    text: This dispute resolution provision shall be governed by the Federal Arbitration Act.
  liability_cap:
    text: BEST BUY AND ITS RELATED ENTITIES ARE NOT LIABLE FOR ANY DIRECT, INDIRECT, PUNITIVE, SPECIAL, INCIDENTAL, CONSEQUENTIAL, OR EXEMPLARY DAMAGES
  permitted_use:
  - summary: Limited API/content license for own applications
    text: Best Buy grants you a limited, non-exclusive, revocable, non-sublicensable and non-transferable license to access and use the Service and the Content
  - summary: Use in applications or websites you operate, tied to Best Buy sales
    text: solely in software application(s) you develop ("Applications") or on websites you create and/or operate and make available to customers through the internet, and in connection with offers to sell or sales of our products and services.
  prohibited_use:
  - summary: No reproduction, modification, sale or derivative works
    text: Except as otherwise authorized under the Governing Agreements you will not reproduce, modify, sell, distribute, download, transmit, or create derivative works of the Service or the Content
  - summary: No reverse engineering of software or API
    text: You will not modify, decompile, or reverse engineer any software or API
  - summary: No impersonation of Best Buy
    text: Pretend to be Best Buy, any of its Related Entities, or someone else, or otherwise misrepresent your identity or affiliation
  - summary: No third-party access without authorization
    text: Provide, procure or permit third party access to the Best Buy API Services unless expressly authorized by Best Buy
  rate_or_usage_limits_referenced:
    text: Best Buy limits the number of calls that can be made using each assigned API Key during a given time period.
  redistribution:
    stance: prohibited
    text: Except as otherwise authorized under the Governing Agreements you will not reproduce, modify, sell, distribute, download, transmit, or create derivative works of the Service or the Content
  termination_notice:
    period: null
    text: We may at any time terminate the Terms, your participation in the Service, or the Service, with or without notice to you.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Best Buy
provenance_date: '2026-11-09'
provider_name: Best Buy
provider_slug: best-buy
slug: best-buy-terms-of-service
source_date: '2026-11-09'
source_filename: best-buy-terms-of-service.yml
source_heading: Terms of Service
source_page: https://developer.bestbuy.com/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Best Buy\naid: best-buy\nurl: https://developer.bestbuy.com/legal\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Last updated, February 23, 2021\npermitted_use:\n- summary: Limited API/content license for own applications\n  text: Best Buy grants you a limited, non-exclusive, revocable, non-sublicensable and non-transferable license\n    to access and use the Service and the Content\n- summary: Use in applications or websites you operate, tied to Best Buy sales\n  text: solely in software application(s) you develop (\"Applications\") or on websites you create and/or operate\n    and make available to customers\
  \ through the internet, and in connection with offers to sell or sales of our\n    products and services.\nprohibited_use:\n- summary: No reproduction, modification, sale or derivative works\n  text: Except as otherwise authorized under the Governing Agreements you will not reproduce, modify, sell, distribute,\n    download, transmit, or create derivative works of the Service or the Content\n- summary: No reverse engineering of software or API\n  text: You will not modify, decompile, or reverse engineer any software or API\n- summary: No impersonation of Best Buy\n  text: Pretend to be Best Buy, any of its Related Entities, or someone else, or otherwise misrepresent your identity\n    or affiliation\n- summary: No third-party access without authorization\n  text: Provide, procure or permit third party access to the Best Buy API Services unless expressly authorized by\n    Best Buy\ncaching:\n  stance: conditional\n  max_duration: seventy-two (72) hours\n  text: store or cache any Content\
  \ except on a temporary basis not to exceed seventy-two (72) hours solely as necessary\n    to provide better response times for displaying such Content.\nredistribution:\n  stance: prohibited\n  text: Except as otherwise authorized under the Governing Agreements you will not reproduce, modify, sell, distribute,\n    download, transmit, or create derivative works of the Service or the Content\nattribution:\n  required: true\n  text: You must clearly and conspicuously attribute the source of all Content as received from Best Buy.\ngoverning_law:\n  jurisdiction: Federal Arbitration Act (arbitration provision only)\n  text: This dispute resolution provision shall be governed by the Federal Arbitration Act.\nliability_cap:\n  text: BEST BUY AND ITS RELATED ENTITIES ARE NOT LIABLE FOR ANY DIRECT, INDIRECT, PUNITIVE, SPECIAL, INCIDENTAL,\n    CONSEQUENTIAL, OR EXEMPLARY DAMAGES\ntermination_notice:\n  period: null\n  text: We may at any time terminate the Terms, your participation in the Service,\
  \ or the Service, with or without\n    notice to you.\nchange_notice:\n  period: null\n  text: We may change the Terms at any time, by posting amended Terms on the Best Buy Developer website.\nrate_or_usage_limits_referenced:\n  text: Best Buy limits the number of calls that can be made using each assigned API Key during a given time period.\n"
source_yaml_url: https://artifacts.apis.io/best-buy/terms/best-buy-terms-of-service.yml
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
summary_line: 14 quoted statements, read from Best Buy's own page on 2026-11-09.
synthetic: false
tags:
- Fortune 100
- Retail
- Consumer Electronics
- E-Commerce
- Product
- Stores
---
