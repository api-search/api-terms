---
api_specs:
- filename: autofi-authorization-api-openapi.yml
  format: yaml
  label: AutoFi Authorization API
  slug: autofi-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autofi/openapi/autofi-authorization-api-openapi.yml
- filename: autofi-calculate-payment-api-openapi.yml
  format: yaml
  label: AutoFi Calculate Payment API
  slug: autofi-calculate-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autofi/openapi/autofi-calculate-payment-api-openapi.yml
- filename: autofi-dealers-api-openapi.yml
  format: yaml
  label: AutoFi Dealers API
  slug: autofi-dealers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autofi/openapi/autofi-dealers-api-openapi.yml
- filename: autofi-dealmaker-api-openapi.yml
  format: yaml
  label: AutoFi Dealmaker API
  slug: autofi-dealmaker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autofi/openapi/autofi-dealmaker-api-openapi.yml
- filename: autofi-loan-applications-api-openapi.yml
  format: yaml
  label: AutoFi Loan Applications API
  slug: autofi-loan-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autofi/openapi/autofi-loan-applications-api-openapi.yml
- filename: autofi-prequalification-api-openapi.yml
  format: yaml
  label: AutoFi Prequalification API
  slug: autofi-prequalification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autofi/openapi/autofi-prequalification-api-openapi.yml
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
    period: prior notice
    text: AutoFi may amend the terms of this Agreement or the Terms and Conditions upon providing prior notice to Licensee.
  effective_date: December 1, 2024
  governing_law:
    jurisdiction: California
    text: Licensee and AutoFi agree that any dispute arising under or related to this Agreement shall be adjudicated in the State of California.
  liability_cap:
    text: AUTOFI AND ITS AFFILIATES AND SUPPLIERS WILL UNDER NO CIRCUMSTANCES BE LIABLE TO LICENSEE, LICENSEE’S AFFILIATE, AND/OR ANY THIRD PARTY, REGARDLESS OF THE FORM OF ACTION, FOR ANY LOST PROFITS OR LOST OPPORTUNITY, OR ANY INDIRECT, SPECIAL, CONSEQUENTIAL, INCIDENTAL OR PUNITIVE DAMAGES WHATSOEVER
  permitted_use:
  - summary: Internal business use under license
    text: AutoFi grants Licensee and its Affiliates specifically identified on an Order Form a non-exclusive, limited, non-transferable, revocable license to use the Service(s) identified on the relevant Order Form, in each case solely for Licensee’s and its Affiliates’ respective internal business purposes.
  prohibited_use:
  - summary: Modifying or creating derivative works
    text: (f) modify, copy, or create derivate works of any Service or any part thereof
  - summary: Use outside the United States
    text: Licensee and its Affiliates may not use or otherwise export the Services outside of the United States.
  rate_or_usage_limits_referenced:
    text: (e) permit direct or indirect access to or use of the Services that circumvents any contractual limit
  redistribution:
    stance: prohibited
    text: (b) sell, resell, license, sublicense, distribute, rent, or lease any Service
  termination_notice:
    period: thirty (30) days
    text: A party may terminate this Agreement for cause (i) upon thirty (30) days’ notice to the other party of a material breach if such breach remains uncured at the expiration of such period
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: AutoFi
provenance_date: '2026-11-09'
provider_name: AutoFi
provider_slug: autofi
slug: autofi-terms-of-service
source_date: '2026-11-09'
source_filename: autofi-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.autofi.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: AutoFi\naid: autofi\nurl: https://www.autofi.com/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: December 1, 2024\npermitted_use:\n- summary: Internal business use under license\n  text: AutoFi grants Licensee and its Affiliates specifically identified on an Order Form a non-exclusive, limited,\n    non-transferable, revocable license to use the Service(s) identified on the relevant Order Form, in each case\n    solely for Licensee’s and its Affiliates’ respective internal business purposes.\nprohibited_use:\n- summary: Modifying or creating derivative works\n  text:\
  \ (f) modify, copy, or create derivate works of any Service or any part thereof\n- summary: Use outside the United States\n  text: Licensee and its Affiliates may not use or otherwise export the Services outside of the United States.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: (b) sell, resell, license, sublicense, distribute, rent, or lease any Service\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: California\n  text: Licensee and AutoFi agree that any dispute arising under or related to this Agreement shall be adjudicated\n    in the State of California.\nliability_cap:\n  text: AUTOFI AND ITS AFFILIATES AND SUPPLIERS WILL UNDER NO CIRCUMSTANCES BE LIABLE TO LICENSEE, LICENSEE’S AFFILIATE,\n    AND/OR ANY THIRD PARTY, REGARDLESS OF THE FORM OF ACTION, FOR ANY LOST PROFITS OR LOST OPPORTUNITY, OR ANY INDIRECT,\n    SPECIAL, CONSEQUENTIAL, INCIDENTAL OR PUNITIVE DAMAGES WHATSOEVER\ntermination_notice:\n\
  \  period: thirty (30) days\n  text: A party may terminate this Agreement for cause (i) upon thirty (30) days’ notice to the other party of a\n    material breach if such breach remains uncured at the expiration of such period\nchange_notice:\n  period: prior notice\n  text: AutoFi may amend the terms of this Agreement or the Terms and Conditions upon providing prior notice to\n    Licensee.\nrate_or_usage_limits_referenced:\n  text: (e) permit direct or indirect access to or use of the Services that circumvents any contractual limit\n"
source_yaml_url: https://artifacts.apis.io/autofi/terms/autofi-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from AutoFi's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Automotive
- Fintech
- Digital Retail
- Auto Finance
- Dealership
- Sales Enablement
- Software-as-a-Service
- Lending
- Loan Origination
- Credit Decisioning
- Payment Calculation
- Prequalification
---
