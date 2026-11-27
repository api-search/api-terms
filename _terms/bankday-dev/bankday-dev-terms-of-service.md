---
api_specs:
- filename: bankday-dev-account-api-openapi.yml
  format: yaml
  label: bankday-dev Account API
  slug: bankday-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankday-dev/openapi/bankday-dev-account-api-openapi.yml
- filename: bankday-dev-ach-api-openapi.yml
  format: yaml
  label: bankday-dev Ach API
  slug: bankday-dev-ach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankday-dev/openapi/bankday-dev-ach-api-openapi.yml
- filename: bankday-dev-business-day-api-openapi.yml
  format: yaml
  label: bankday-dev Business Day API
  slug: bankday-dev-business-day-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankday-dev/openapi/bankday-dev-business-day-api-openapi.yml
- filename: bankday-dev-business-days-api-openapi.yml
  format: yaml
  label: bankday-dev Business Days API
  slug: bankday-dev-business-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankday-dev/openapi/bankday-dev-business-days-api-openapi.yml
- filename: bankday-dev-calendars-api-openapi.yml
  format: yaml
  label: bankday-dev Calendars API
  slug: bankday-dev-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankday-dev/openapi/bankday-dev-calendars-api-openapi.yml
- filename: bankday-dev-fx-api-openapi.yml
  format: yaml
  label: bankday-dev Fx API
  slug: bankday-dev-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankday-dev/openapi/bankday-dev-fx-api-openapi.yml
- filename: bankday-dev-holidays-api-openapi.yml
  format: yaml
  label: bankday-dev Holidays API
  slug: bankday-dev-holidays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankday-dev/openapi/bankday-dev-holidays-api-openapi.yml
- filename: bankday-dev-minimum-wage-api-openapi.yml
  format: yaml
  label: bankday-dev Minimum Wage API
  slug: bankday-dev-minimum-wage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankday-dev/openapi/bankday-dev-minimum-wage-api-openapi.yml
- filename: bankday-dev-payroll-api-openapi.yml
  format: yaml
  label: bankday-dev Payroll API
  slug: bankday-dev-payroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankday-dev/openapi/bankday-dev-payroll-api-openapi.yml
- filename: bankday-dev-today-api-openapi.yml
  format: yaml
  label: bankday-dev Today API
  slug: bankday-dev-today-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankday-dev/openapi/bankday-dev-today-api-openapi.yml
claim_count: 10
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: conditional
    text: Caching responses inside your own product is fine.
  change_notice:
    period: 30 days
    text: We may update these terms with 30 days' notice by email for material changes.
  effective_date: '2026-11-03'
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: our total liability is limited to the fees you paid in the 3 months before the claim.
  permitted_use:
  - summary: Use of calendar, holiday and date data via API
    text: Bankday provides calendar, holiday and date-calculation data via an API.
  - summary: Caching responses in own product
    text: Caching responses inside your own product is fine.
  prohibited_use:
  - summary: Reselling raw API access
    text: Do not resell raw access to the API as a competing data feed
  - summary: Bypassing quotas or overloading
    text: attempt to bypass quotas, or overload the Service.
  rate_or_usage_limits_referenced:
    text: attempt to bypass quotas
  redistribution:
    stance: prohibited
    text: Do not resell raw access to the API as a competing data feed
  termination_notice:
    period: null
    text: You can cancel any time from the dashboard; access continues until the end of the paid period, then reverts to the Free plan.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: bankday-dev
provenance_date: '2026-11-09'
provider_name: bankday-dev
provider_slug: bankday-dev
slug: bankday-dev-terms-of-service
source_date: '2026-11-09'
source_filename: bankday-dev-terms-of-service.yml
source_heading: Terms of Service
source_page: https://bankday.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: bankday-dev\naid: bankday-dev\nurl: https://bankday.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: '2026-11-03'\npermitted_use:\n- summary: Use of calendar, holiday and date data via API\n  text: Bankday provides calendar, holiday and date-calculation data via an API.\n- summary: Caching responses in own product\n  text: Caching responses inside your own product is fine.\nprohibited_use:\n- summary: Reselling raw API access\n  text: Do not resell raw access to the API as a competing data feed\n- summary: Bypassing quotas or overloading\n  text: attempt to bypass quotas, or overload the Service.\n\
  caching:\n  stance: conditional\n  max_duration: null\n  text: Caching responses inside your own product is fine.\nredistribution:\n  stance: prohibited\n  text: Do not resell raw access to the API as a competing data feed\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: our total liability is limited to the fees you paid in the 3 months before the claim.\ntermination_notice:\n  period: null\n  text: You can cancel any time from the dashboard; access continues until the end of the paid period, then reverts\n    to the Free plan.\nchange_notice:\n  period: 30 days\n  text: We may update these terms with 30 days' notice by email for material changes.\nrate_or_usage_limits_referenced:\n  text: attempt to bypass quotas\n"
source_yaml_url: https://artifacts.apis.io/bankday-dev/terms/bankday-dev-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 10 quoted statements, read from bankday-dev's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- Calendar
- Payments
---
