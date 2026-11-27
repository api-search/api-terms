---
api_specs:
- filename: lenz-io-account-api-openapi.yml
  format: yaml
  label: lenz-io Account API
  slug: lenz-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenz-io/openapi/lenz-io-account-api-openapi.yml
- filename: lenz-io-ask-api-openapi.yml
  format: yaml
  label: lenz-io Ask API
  slug: lenz-io-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenz-io/openapi/lenz-io-ask-api-openapi.yml
- filename: lenz-io-assess-api-openapi.yml
  format: yaml
  label: lenz-io Assess API
  slug: lenz-io-assess-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenz-io/openapi/lenz-io-assess-api-openapi.yml
- filename: lenz-io-citecheck-api-openapi.yml
  format: yaml
  label: lenz-io Citecheck API
  slug: lenz-io-citecheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenz-io/openapi/lenz-io-citecheck-api-openapi.yml
- filename: lenz-io-discovery-api-openapi.yml
  format: yaml
  label: lenz-io Discovery API
  slug: lenz-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenz-io/openapi/lenz-io-discovery-api-openapi.yml
- filename: lenz-io-extract-api-openapi.yml
  format: yaml
  label: lenz-io Extract API
  slug: lenz-io-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenz-io/openapi/lenz-io-extract-api-openapi.yml
- filename: lenz-io-lenz-ai-fact-checking-api-api-openapi.yml
  format: yaml
  label: lenz-io Lenz — AI Fact Checking API
  slug: lenz-io-lenz-ai-fact-checking-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenz-io/openapi/lenz-io-lenz-ai-fact-checking-api-api-openapi.yml
- filename: lenz-io-library-api-openapi.yml
  format: yaml
  label: lenz-io Library API
  slug: lenz-io-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenz-io/openapi/lenz-io-library-api-openapi.yml
- filename: lenz-io-review-api-openapi.yml
  format: yaml
  label: lenz-io Review API
  slug: lenz-io-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenz-io/openapi/lenz-io-review-api-openapi.yml
- filename: lenz-io-verifications-api-openapi.yml
  format: yaml
  label: lenz-io Verifications API
  slug: lenz-io-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenz-io/openapi/lenz-io-verifications-api-openapi.yml
- filename: lenz-io-verify-api-openapi.yml
  format: yaml
  label: lenz-io Verify API
  slug: lenz-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lenz-io/openapi/lenz-io-verify-api-openapi.yml
claim_count: 13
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
    period: 30 days'
    text: We provide at least 30 days' notice before removing endpoints or making breaking changes to existing response shapes.
  effective_date: 'Last updated: October 2026'
  governing_law:
    jurisdiction: Bulgaria
    text: These Terms shall be governed by and construed in accordance with the laws of Bulgaria.
  liability_cap:
    text: Our total liability, in aggregate across all claims, shall not exceed the amount you paid us in the twelve months preceding the event giving rise to the first of them.
  permitted_use:
  - summary: Use results in reports and products
    text: You may use the results Lenz returns for your text — the verdict, the score, the summary and the citation list — in reports and products you distribute.
  - summary: Sell products embedding results
    text: You may sell products that embed results as part of a broader service, such as research reports, compliance findings or document review
  - summary: Say a claim was checked
    text: You may say that Lenz checked a claim and what verdict it gave.
  prohibited_use:
  - summary: Automated access other than API
    text: Access the service by automated means other than through the API, which includes our SDKs, MCP server and the integrations we publish, such as n8n and Zapier; or scrape data from it
  - summary: Reselling raw API access
    text: Resell raw API access, for example by offering a wrapper around /verify as a verification API of your own.
  - summary: Unlawful use
    text: Use the service for any unlawful purpose or in violation of any applicable laws or regulations
  - summary: Circumventing limits
    text: Circumvent any rate limits, access controls, or other technical measures we implement
  rate_or_usage_limits_referenced:
    text: 'Rate limits are soft-enforced: bursts above the limit may be served or may return 429 Too Many Requests depending on aggregate load. We provide no SLA on burst capacity.'
  redistribution:
    stance: conditional
    text: You may sell products that embed results as part of a broader service, such as research reports, compliance findings or document review
  termination_notice:
    period: 30 days'
    text: For a paying customer in good standing whose access we end for a reason other than breach, we give at least 30 days' written notice and a prorated refund of unused prepaid fees for the active billing period.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: lenz-io
provenance_date: '2026-11-09'
provider_name: lenz-io
provider_slug: lenz-io
slug: lenz-io-terms-of-service
source_date: '2026-11-09'
source_filename: lenz-io-terms-of-service.yml
source_heading: Terms of Service
source_page: https://lenz.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: lenz-io\naid: lenz-io\nurl: https://lenz.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: October 2026'\npermitted_use:\n- summary: Use results in reports and products\n  text: You may use the results Lenz returns for your text — the verdict, the score, the summary and the citation\n    list — in reports and products you distribute.\n- summary: Sell products embedding results\n  text: You may sell products that embed results as part of a broader service, such as research reports, compliance\n    findings or document review\n- summary: Say a claim was checked\n  text: You may say that Lenz\
  \ checked a claim and what verdict it gave.\nprohibited_use:\n- summary: Automated access other than API\n  text: Access the service by automated means other than through the API, which includes our SDKs, MCP server and\n    the integrations we publish, such as n8n and Zapier; or scrape data from it\n- summary: Reselling raw API access\n  text: Resell raw API access, for example by offering a wrapper around /verify as a verification API of your own.\n- summary: Unlawful use\n  text: Use the service for any unlawful purpose or in violation of any applicable laws or regulations\n- summary: Circumventing limits\n  text: Circumvent any rate limits, access controls, or other technical measures we implement\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: You may sell products that embed results as part of a broader service, such as research reports, compliance\n    findings or document review\nattribution:\n  required: null\n\
  \  text: null\ngoverning_law:\n  jurisdiction: Bulgaria\n  text: These Terms shall be governed by and construed in accordance with the laws of Bulgaria.\nliability_cap:\n  text: Our total liability, in aggregate across all claims, shall not exceed the amount you paid us in the twelve\n    months preceding the event giving rise to the first of them.\ntermination_notice:\n  period: 30 days'\n  text: For a paying customer in good standing whose access we end for a reason other than breach, we give at least\n    30 days' written notice and a prorated refund of unused prepaid fees for the active billing period.\nchange_notice:\n  period: 30 days'\n  text: We provide at least 30 days' notice before removing endpoints or making breaking changes to existing response\n    shapes.\nrate_or_usage_limits_referenced:\n  text: 'Rate limits are soft-enforced: bursts above the limit may be served or may return 429 Too Many Requests\n    depending on aggregate load. We provide no SLA on burst capacity.'\n"
source_yaml_url: https://artifacts.apis.io/lenz-io/terms/lenz-io-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 13 quoted statements, read from lenz-io's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Fact Checking
- Enterprise
- Audit
---
