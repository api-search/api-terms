---
api_specs:
- filename: jobspipe-account-api-openapi.yml
  format: yaml
  label: JobsPipe Account API
  slug: jobspipe-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-account-api-openapi.yml
- filename: jobspipe-billing-api-openapi.yml
  format: yaml
  label: JobsPipe Billing API
  slug: jobspipe-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-billing-api-openapi.yml
- filename: jobspipe-companies-api-openapi.yml
  format: yaml
  label: JobsPipe Companies API
  slug: jobspipe-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-companies-api-openapi.yml
- filename: jobspipe-jobs-api-openapi.yml
  format: yaml
  label: JobsPipe Jobs API
  slug: jobspipe-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-jobs-api-openapi.yml
- filename: jobspipe-labour-market-insights-api-openapi.yml
  format: yaml
  label: JobsPipe Labour Market Insights API
  slug: jobspipe-labour-market-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-labour-market-insights-api-openapi.yml
- filename: jobspipe-monitors-api-openapi.yml
  format: yaml
  label: JobsPipe Monitors API
  slug: jobspipe-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-monitors-api-openapi.yml
- filename: jobspipe-sandbox-api-openapi.yml
  format: yaml
  label: JobsPipe Sandbox API
  slug: jobspipe-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-sandbox-api-openapi.yml
- filename: jobspipe-stack-api-openapi.yml
  format: yaml
  label: JobsPipe Stack API
  slug: jobspipe-stack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-stack-api-openapi.yml
- filename: jobspipe-technologies-api-openapi.yml
  format: yaml
  label: JobsPipe Technologies API
  slug: jobspipe-technologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-technologies-api-openapi.yml
- filename: jobspipe-contacts-api-openapi.yml
  format: yaml
  label: JobsPipe Contacts API
  slug: jobspipe-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-contacts-api-openapi.yml
- filename: jobspipe-layoffs-api-openapi.yml
  format: yaml
  label: JobsPipe Layoffs API
  slug: jobspipe-layoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-layoffs-api-openapi.yml
- filename: jobspipe-live-api-openapi.yml
  format: yaml
  label: JobsPipe Live API
  slug: jobspipe-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-live-api-openapi.yml
claim_count: 14
description: ''
doc:
  attribution:
    required: true
    text: When you display a posting, keep the link to the original posting.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: 14 days
    text: Material changes will be announced via email or in-product at least 14 days before they take effect.
  effective_date: 'Last updated: September 27, 2026'
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    source: https://jobspipe.dev/terms.md
    text: JobsPipe’s aggregate liability under these Terms will not exceed the amount you paid us in the twelve months before the event giving rise to the claim.
  permitted_use:
  - summary: Programmatic access to public job postings
    text: JobsPipe provides programmatic access to job postings that are public without a login
  - source: https://jobspipe.dev/terms.md
    summary: Programmatic access to public job postings via API/MCP
    text: JobsPipe provides programmatic access to job postings that are public without a login
  prohibited_use:
  - summary: Bulk resale or competing redistribution
    text: resell, sublicense or redistribute the data in bulk, or as a dataset, feed or API that competes with JobsPipe
  - summary: Circumventing quotas or authentication, or opening multiple free accounts
    text: attempt to circumvent quotas, rate limits or authentication, or open multiple free accounts
  - summary: Discrimination or profiling of individuals
    text: use the data to discriminate against candidates or to monitor or profile individuals
  - source: https://jobspipe.dev/terms.md
    summary: Bulk resale or competing redistribution
    text: resell, sublicense or redistribute the data in bulk, or as a dataset, feed or API that competes with JobsPipe
  - source: https://jobspipe.dev/terms.md
    summary: Circumventing quotas or authentication
    text: attempt to circumvent quotas, rate limits or authentication, or open multiple free accounts
  - source: https://jobspipe.dev/terms.md
    summary: Discrimination or profiling of individuals
    text: use the data to discriminate against candidates or to monitor or profile individuals
  rate_or_usage_limits_referenced:
    text: Plans, quotas, and rate limits are described at /#pricing and in your dashboard.
  redistribution:
    stance: conditional
    text: resell, sublicense or redistribute the data in bulk, or as a dataset, feed or API that competes with JobsPipe
  termination_notice:
    period: null
    text: You can cancel at any time in the dashboard under Settings, Billing; cancellation takes effect at the end of the current billing period
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: JobsPipe
provenance_date: '2026-11-09'
provider_name: JobsPipe
provider_slug: jobspipe
slug: jobspipe-terms-of-service
source_date: '2026-11-09'
source_filename: jobspipe-terms-of-service.yml
source_heading: Terms of Service
source_page: https://jobspipe.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: JobsPipe\naid: jobspipe\nurl: https://jobspipe.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://jobspipe.dev/terms\n  - https://jobspipe.dev/terms.md\neffective_date: 'Last updated: September 27, 2026'\npermitted_use:\n- summary: Programmatic access to public job postings\n  text: JobsPipe provides programmatic access to job postings that are public without a login\n- summary: Programmatic access to public job postings via API/MCP\n  text: JobsPipe provides programmatic access to job postings that are public without a login\n  source: https://jobspipe.dev/terms.md\nprohibited_use:\n- summary:\
  \ Bulk resale or competing redistribution\n  text: resell, sublicense or redistribute the data in bulk, or as a dataset, feed or API that competes with JobsPipe\n- summary: Circumventing quotas or authentication, or opening multiple free accounts\n  text: attempt to circumvent quotas, rate limits or authentication, or open multiple free accounts\n- summary: Discrimination or profiling of individuals\n  text: use the data to discriminate against candidates or to monitor or profile individuals\n- summary: Bulk resale or competing redistribution\n  text: resell, sublicense or redistribute the data in bulk, or as a dataset, feed or API that competes with JobsPipe\n  source: https://jobspipe.dev/terms.md\n- summary: Circumventing quotas or authentication\n  text: attempt to circumvent quotas, rate limits or authentication, or open multiple free accounts\n  source: https://jobspipe.dev/terms.md\n- summary: Discrimination or profiling of individuals\n  text: use the data to discriminate against\
  \ candidates or to monitor or profile individuals\n  source: https://jobspipe.dev/terms.md\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: resell, sublicense or redistribute the data in bulk, or as a dataset, feed or API that competes with JobsPipe\nattribution:\n  required: true\n  text: When you display a posting, keep the link to the original posting.\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: JobsPipe’s aggregate liability under these Terms will not exceed the amount you paid us in the twelve months\n    before the event giving rise to the claim.\n  source: https://jobspipe.dev/terms.md\ntermination_notice:\n  period: null\n  text: You can cancel at any time in the dashboard under Settings, Billing; cancellation takes effect at the end\n    of the current billing period\nchange_notice:\n  period: 14 days\n  text: Material changes will be announced via email or in-product at least 14\
  \ days before they take effect.\nrate_or_usage_limits_referenced:\n  text: Plans, quotas, and rate limits are described at /#pricing and in your dashboard.\n"
source_yaml_url: https://artifacts.apis.io/jobspipe/terms/jobspipe-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 14 quoted statements, read from JobsPipe's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Job
- Data
- Hiring
- JobsAPI
---
