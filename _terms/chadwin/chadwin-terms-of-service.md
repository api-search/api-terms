---
api_specs:
- filename: chadwin-companies-api-openapi.yml
  format: yaml
  label: Chadwin Companies API
  slug: chadwin-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chadwin/openapi/chadwin-companies-api-openapi.yml
- filename: chadwin-company-kpis-api-openapi.yml
  format: yaml
  label: Chadwin Company KPIs API
  slug: chadwin-company-kpis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chadwin/openapi/chadwin-company-kpis-api-openapi.yml
- filename: chadwin-company-reports-api-openapi.yml
  format: yaml
  label: Chadwin Company reports API
  slug: chadwin-company-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chadwin/openapi/chadwin-company-reports-api-openapi.yml
- filename: chadwin-current-reports-api-openapi.yml
  format: yaml
  label: Chadwin Current reports API
  slug: chadwin-current-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chadwin/openapi/chadwin-current-reports-api-openapi.yml
- filename: chadwin-insider-activity-api-openapi.yml
  format: yaml
  label: Chadwin Insider activity API
  slug: chadwin-insider-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chadwin/openapi/chadwin-insider-activity-api-openapi.yml
- filename: chadwin-institutional-holdings-api-openapi.yml
  format: yaml
  label: Chadwin Institutional holdings API
  slug: chadwin-institutional-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chadwin/openapi/chadwin-institutional-holdings-api-openapi.yml
- filename: chadwin-normalized-financial-statements-api-openapi.yml
  format: yaml
  label: Chadwin Normalized financial statements API
  slug: chadwin-normalized-financial-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chadwin/openapi/chadwin-normalized-financial-statements-api-openapi.yml
claim_count: 13
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: allowed
    text: Within your plan rights, you may store, cache, transform, analyze, and display API responses.
  change_notice:
    period: 30 days
    text: We will give at least 30 days' notice before a materially adverse change to these Terms or your subscription price takes effect.
  effective_date: 20 July 2026
  governing_law:
    jurisdiction: Sweden
    text: These Terms are governed by Swedish law.
  liability_cap:
    text: Chadwin's total liability arising from the service or these Terms is limited to the fees you paid for the service during the 12 months preceding the event giving rise to the claim.
  permitted_use:
  - summary: Personal plan internal non-commercial research
    text: A Personal plan permits you to use the service for your own research and other internal, non-commercial purposes.
  - summary: Business plan internal and customer-facing use
    text: A Business plan permits internal business use and use of API results in customer-facing websites, applications, and agents operated as part of your business.
  - summary: Store, cache, transform, display responses
    text: Within your plan rights, you may store, cache, transform, analyze, and display API responses.
  - summary: Share output
    text: You may share ordinary research, analysis, and application output produced from the service.
  prohibited_use:
  - summary: Share or resell credentials
    text: 'You may not: share or resell access to your account or API credentials'
  - summary: Competing data service redistribution
    text: redistribute a substantially complete Chadwin dataset as a competing or substitute data service without a separate written agreement
  - summary: Evade limits or probe vulnerabilities
    text: evade request limits, interfere with the service, probe for vulnerabilities without authorization, or use the service unlawfully
  - summary: Endorsement misrepresentation
    text: represent that Chadwin endorses your product, analysis, or investment decisions
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: We may terminate the agreement for a material breach that you do not remedy within a reasonable time after notice, or immediately where the breach cannot be remedied
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Chadwin
provenance_date: '2026-11-09'
provider_name: Chadwin
provider_slug: chadwin
slug: chadwin-terms-of-service
source_date: '2026-11-09'
source_filename: chadwin-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.chadwin.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Chadwin\naid: chadwin\nurl: https://www.chadwin.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 20 July 2026\npermitted_use:\n- summary: Personal plan internal non-commercial research\n  text: A Personal plan permits you to use the service for your own research and other internal, non-commercial\n    purposes.\n- summary: Business plan internal and customer-facing use\n  text: A Business plan permits internal business use and use of API results in customer-facing websites, applications,\n    and agents operated as part of your business.\n- summary: Store, cache, transform, display responses\n  text:\
  \ Within your plan rights, you may store, cache, transform, analyze, and display API responses.\n- summary: Share output\n  text: You may share ordinary research, analysis, and application output produced from the service.\nprohibited_use:\n- summary: Share or resell credentials\n  text: 'You may not: share or resell access to your account or API credentials'\n- summary: Competing data service redistribution\n  text: redistribute a substantially complete Chadwin dataset as a competing or substitute data service without\n    a separate written agreement\n- summary: Evade limits or probe vulnerabilities\n  text: evade request limits, interfere with the service, probe for vulnerabilities without authorization, or use\n    the service unlawfully\n- summary: Endorsement misrepresentation\n  text: represent that Chadwin endorses your product, analysis, or investment decisions\ncaching:\n  stance: allowed\n  max_duration: null\n  text: Within your plan rights, you may store, cache, transform,\
  \ analyze, and display API responses.\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Sweden\n  text: These Terms are governed by Swedish law.\nliability_cap:\n  text: Chadwin's total liability arising from the service or these Terms is limited to the fees you paid for the\n    service during the 12 months preceding the event giving rise to the claim.\ntermination_notice:\n  period: null\n  text: We may terminate the agreement for a material breach that you do not remedy within a reasonable time after\n    notice, or immediately where the breach cannot be remedied\nchange_notice:\n  period: 30 days\n  text: We will give at least 30 days' notice before a materially adverse change to these Terms or your subscription\n    price takes effect.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/chadwin/terms/chadwin-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- governing_law
- liability_cap
- termination_notice
- change_notice
summary_line: 13 quoted statements, read from Chadwin's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data Analytics
- Integration
- Enterprise
---
