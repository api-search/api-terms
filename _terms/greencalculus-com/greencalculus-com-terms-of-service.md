---
api_specs:
- filename: greencalculus-com-account-api-openapi.yml
  format: yaml
  label: greencalculus-com Account API
  slug: greencalculus-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greencalculus-com/openapi/greencalculus-com-account-api-openapi.yml
- filename: greencalculus-com-bulk-api-openapi.yml
  format: yaml
  label: greencalculus-com Bulk API
  slug: greencalculus-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greencalculus-com/openapi/greencalculus-com-bulk-api-openapi.yml
- filename: greencalculus-com-calculate-api-openapi.yml
  format: yaml
  label: greencalculus-com Calculate API
  slug: greencalculus-com-calculate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greencalculus-com/openapi/greencalculus-com-calculate-api-openapi.yml
- filename: greencalculus-com-discovery-api-openapi.yml
  format: yaml
  label: greencalculus-com Discovery API
  slug: greencalculus-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greencalculus-com/openapi/greencalculus-com-discovery-api-openapi.yml
- filename: greencalculus-com-factors-api-openapi.yml
  format: yaml
  label: greencalculus-com Factors API
  slug: greencalculus-com-factors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greencalculus-com/openapi/greencalculus-com-factors-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: true
    text: The Free, Developer and Business API plans require attribution. Where you display a figure or a calculation obtained from the GreenCalculus API, you must display the credit returned with it, as a working link.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: Where a revision would materially reduce your rights or increase your obligations, we will take reasonable steps to bring it to your attention before it takes effect
  effective_date: Effective 1 May 2026
  governing_law:
    jurisdiction: Republic of Singapore
    text: These Terms of Use are governed by and construed in accordance with the laws of the Republic of Singapore, without regard to conflict of law principles.
  liability_cap:
    text: our total aggregate liability to you for any claim arising from your use of the platform is limited to the total fees paid by you to GreenCalculus in the twelve months preceding the event giving rise to the claim — or, if no fees have been paid, SGD 100.
  permitted_use:
  - summary: Lawful internal and analytical use
    text: 'You may use GreenCalculus.com for any lawful purpose consistent with the platform’s intended function: environmental analysis, internal estimation, scenario planning, methodology research, and education.'
  prohibited_use:
  - summary: Automated scraping at scale
    text: You must not use automated bots, crawlers, scripts, or any programmatic means to extract, copy, or mirror content, data, or outputs from the platform at scale without prior written authorisation from GreenCalculus.
  - summary: Reverse engineering
    text: You must not attempt to decompile, disassemble, extract, or reverse engineer any part of the platform’s calculation logic, source code, algorithms, or proprietary methodology.
  - summary: Systematic data harvesting for competing products
    text: You must not use the platform’s calculators as a pipeline to systematically harvest emission factor data, GWP values, or other reference data for use in competing products or services.
  - summary: Reselling platform access or outputs
    text: Reselling, sublicensing, or otherwise commercialising access to the platform or its outputs
  rate_or_usage_limits_referenced:
    text: Every API plan states its quota on the plan page, and that published figure is the limit we hold you to. When you reach it, calls return 429 quota_exceeded and you are billed nothing
  redistribution:
    stance: conditional
    text: Before you redistribute factor values in bulk, resell them, or build a product on them, read that publisher’s licence.
  termination_notice:
    period: null
    text: GreenCalculus reserves the right to suspend or permanently terminate access for any user found to be in violation of this section, without prior notice and without liability.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: greencalculus-com
provenance_date: '2026-11-09'
provider_name: greencalculus-com
provider_slug: greencalculus-com
slug: greencalculus-com-terms-of-service
source_date: '2026-11-09'
source_filename: greencalculus-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://greencalculus.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: greencalculus-com\naid: greencalculus-com\nurl: https://greencalculus.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Effective 1 May 2026\npermitted_use:\n- summary: Lawful internal and analytical use\n  text: 'You may use GreenCalculus.com for any lawful purpose consistent with the platform’s intended function:\n    environmental analysis, internal estimation, scenario planning, methodology research, and education.'\nprohibited_use:\n- summary: Automated scraping at scale\n  text: You must not use automated bots, crawlers, scripts, or any programmatic means to extract, copy, or mirror\n    content,\
  \ data, or outputs from the platform at scale without prior written authorisation from GreenCalculus.\n- summary: Reverse engineering\n  text: You must not attempt to decompile, disassemble, extract, or reverse engineer any part of the platform’s\n    calculation logic, source code, algorithms, or proprietary methodology.\n- summary: Systematic data harvesting for competing products\n  text: You must not use the platform’s calculators as a pipeline to systematically harvest emission factor data,\n    GWP values, or other reference data for use in competing products or services.\n- summary: Reselling platform access or outputs\n  text: Reselling, sublicensing, or otherwise commercialising access to the platform or its outputs\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: Before you redistribute factor values in bulk, resell them, or build a product on them, read that publisher’s\n    licence.\nattribution:\n  required:\
  \ true\n  text: The Free, Developer and Business API plans require attribution. Where you display a figure or a calculation\n    obtained from the GreenCalculus API, you must display the credit returned with it, as a working link.\ngoverning_law:\n  jurisdiction: Republic of Singapore\n  text: These Terms of Use are governed by and construed in accordance with the laws of the Republic of Singapore,\n    without regard to conflict of law principles.\nliability_cap:\n  text: our total aggregate liability to you for any claim arising from your use of the platform is limited to the\n    total fees paid by you to GreenCalculus in the twelve months preceding the event giving rise to the claim —\n    or, if no fees have been paid, SGD 100.\ntermination_notice:\n  period: null\n  text: GreenCalculus reserves the right to suspend or permanently terminate access for any user found to be in\n    violation of this section, without prior notice and without liability.\nchange_notice:\n  period: null\n\
  \  text: Where a revision would materially reduce your rights or increase your obligations, we will take reasonable\n    steps to bring it to your attention before it takes effect\nrate_or_usage_limits_referenced:\n  text: Every API plan states its quota on the plan page, and that published figure is the limit we hold you to.\n    When you reach it, calls return 429 quota_exceeded and you are billed nothing\n"
source_yaml_url: https://artifacts.apis.io/greencalculus-com/terms/greencalculus-com-terms-of-service.yml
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
summary_line: 12 quoted statements, read from greencalculus-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Emissions
- Data
- Sustainability
---
