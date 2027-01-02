---
api_specs:
- filename: gusto-asyncapi.yml
  format: yaml
  label: Gusto Embedded Payroll API
  slug: embedded-payroll-api
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/gusto/refs/heads/main/openapi/gusto-asyncapi.yml
- filename: gusto-companies-api-openapi.yml
  format: yaml
  label: Gusto Companies API
  slug: gusto-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gusto/openapi/gusto-companies-api-openapi.yml
- filename: gusto-contractors-api-openapi.yml
  format: yaml
  label: Gusto Contractors API
  slug: gusto-contractors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gusto/openapi/gusto-contractors-api-openapi.yml
- filename: gusto-employees-api-openapi.yml
  format: yaml
  label: Gusto Employees API
  slug: gusto-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gusto/openapi/gusto-employees-api-openapi.yml
- filename: gusto-flows-api-openapi.yml
  format: yaml
  label: Gusto Flows API
  slug: gusto-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gusto/openapi/gusto-flows-api-openapi.yml
- filename: gusto-payrolls-api-openapi.yml
  format: yaml
  label: Gusto Payrolls API
  slug: gusto-payrolls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gusto/openapi/gusto-payrolls-api-openapi.yml
- filename: gusto-reports-api-openapi.yml
  format: yaml
  label: Gusto Reports API
  slug: gusto-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gusto/openapi/gusto-reports-api-openapi.yml
- filename: gusto-webhooks-api-openapi.yml
  format: yaml
  label: Gusto Webhooks API
  slug: gusto-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gusto/openapi/gusto-webhooks-api-openapi.yml
- filename: gusto-bank-accounts-api-openapi.yml
  format: yaml
  label: Gusto Bank Accounts API
  slug: gusto-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gusto/openapi/gusto-bank-accounts-api-openapi.yml
- filename: gusto-contractor-payments-api-openapi.yml
  format: yaml
  label: Gusto Contractor Payments API
  slug: gusto-contractor-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gusto/openapi/gusto-contractor-payments-api-openapi.yml
- filename: gusto-pay-schedules-api-openapi.yml
  format: yaml
  label: Gusto Pay Schedules API
  slug: gusto-pay-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gusto/openapi/gusto-pay-schedules-api-openapi.yml
claim_count: 9
description: ''
doc:
  attribution:
    required: true
    source: https://github.com/Gusto/embedded-react-sdk/blob/main/LICENSE
    text: You must retain, in the Source form of any Derivative Works that You distribute, all copyright, patent, trademark, and attribution notices from the Source form of the Work
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: effective upon posting of an updated version of this Agreement
  effective_date: Last updated August 1, 2025
  governing_law:
    jurisdiction: San Francisco County, CA (courts); Federal Arbitration Act for arbitration
    text: the exclusive jurisdiction and venue of any Dispute will be the state and federal courts located in the County of San Francisco, CA
  liability_cap:
    text: IN NO EVENT WILL GUSTO’S TOTAL LIABILITY FOR ANY CLAIMS ARISING OUT OF OR IN CONNECTION WITH THIS AGREEMENT OR FROM THE USE OF OR INABILITY TO USE THE PLATFORM, SERVICES, OR CONTENT EXCEED THE AMOUNTS EMPLOYER HAS PAID TO GUSTO FOR USE OF THE PLATFORM, SERVICES, OR GUSTO CONTENT IN THE SIX (6) MONTH PERIOD
  permitted_use:
  - summary: Platform use under the Terms
    text: These Terms contain the terms and conditions that govern the use of Gusto’s people platform
  prohibited_use:
  - summary: Unauthorized scraping via Administrator access
    text: in order to harvest, crawl, or scrape information from the Platform or Services without Gusto’s express written authorization.
  rate_or_usage_limits_referenced:
    text: Employer agrees to pay the fees for the Services as listed at gusto.com/product/pricing or other applicable posted or agreed upon rates for any Service.
  redistribution:
    stance: prohibited
    text: This Agreement does not grant Employer any right to copy, transmit, transfer, modify or create derivative works of the Platform, Services, or Gusto Content
  termination_notice:
    period: at any time
    text: Employer may cancel the Employer Account at any time from within the Employer Account.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Gusto
provenance_date: '2026-11-09'
provider_name: Gusto
provider_slug: gusto
slug: gusto-terms-of-service
source_date: '2026-11-09'
source_filename: gusto-terms-of-service.yml
source_heading: Terms of Service
source_page: https://gusto.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Gusto\naid: gusto\nurl: https://gusto.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\n  sources:\n  - https://github.com/Gusto/embedded-react-sdk/blob/main/LICENSE\n  - https://gusto.com/legal/terms\neffective_date: Last updated August 1, 2025\npermitted_use:\n- summary: Platform use under the Terms\n  text: These Terms contain the terms and conditions that govern the use of Gusto’s people platform\nprohibited_use:\n- summary: Unauthorized scraping via Administrator access\n  text: in order to harvest, crawl, or scrape information from the Platform or Services without Gusto’s express\n   \
  \ written authorization.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: This Agreement does not grant Employer any right to copy, transmit, transfer, modify or create derivative\n    works of the Platform, Services, or Gusto Content\nattribution:\n  required: true\n  text: You must retain, in the Source form of any Derivative Works that You distribute, all copyright, patent,\n    trademark, and attribution notices from the Source form of the Work\n  source: https://github.com/Gusto/embedded-react-sdk/blob/main/LICENSE\ngoverning_law:\n  jurisdiction: San Francisco County, CA (courts); Federal Arbitration Act for arbitration\n  text: the exclusive jurisdiction and venue of any Dispute will be the state and federal courts located in the\n    County of San Francisco, CA\nliability_cap:\n  text: IN NO EVENT WILL GUSTO’S TOTAL LIABILITY FOR ANY CLAIMS ARISING OUT OF OR IN CONNECTION WITH THIS AGREEMENT\n    OR FROM THE USE OF\
  \ OR INABILITY TO USE THE PLATFORM, SERVICES, OR CONTENT EXCEED THE AMOUNTS EMPLOYER HAS PAID\n    TO GUSTO FOR USE OF THE PLATFORM, SERVICES, OR GUSTO CONTENT IN THE SIX (6) MONTH PERIOD\ntermination_notice:\n  period: at any time\n  text: Employer may cancel the Employer Account at any time from within the Employer Account.\nchange_notice:\n  period: null\n  text: effective upon posting of an updated version of this Agreement\nrate_or_usage_limits_referenced:\n  text: Employer agrees to pay the fees for the Services as listed at gusto.com/product/pricing or other applicable\n    posted or agreed upon rates for any Service.\n"
source_yaml_url: https://artifacts.apis.io/gusto/terms/gusto-terms-of-service.yml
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
summary_line: 9 quoted statements, read from Gusto's own page on 2026-11-09.
synthetic: false
tags:
- Human Resources
- Payroll
- Benefits
- Enterprise Software
- Embedded Finance
- Employee Benefits
---
