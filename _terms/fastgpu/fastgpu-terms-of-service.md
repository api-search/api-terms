---
api_specs:
- filename: fastgpu-matching-api-openapi.yml
  format: yaml
  label: FastGPU Matching API
  slug: fastgpu-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastgpu/openapi/fastgpu-matching-api-openapi.yml
- filename: fastgpu-prices-api-openapi.yml
  format: yaml
  label: FastGPU Prices API
  slug: fastgpu-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastgpu/openapi/fastgpu-prices-api-openapi.yml
- filename: fastgpu-router-api-openapi.yml
  format: yaml
  label: FastGPU Router API
  slug: fastgpu-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastgpu/openapi/fastgpu-router-api-openapi.yml
claim_count: 14
description: ''
doc:
  attribution:
    required: true
    text: Credit FastGPU by name with a link to fastgpu.co wherever the data is shown.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: When we make material changes, we will take reasonable steps to notify you, such as by posting the updated Terms with a revised effective date or by other appropriate means.
  effective_date: 'Last updated: October 4, 2026'
  governing_law:
    jurisdiction: Place where FastGPU is established (not named)
    text: These Terms, and any dispute arising out of or relating to them or to the Service, are governed by the laws applicable at the place where FastGPU is established
  liability_cap:
    text: Our total liability for all claims arising out of or relating to the Service or these Terms will not exceed the greater of the amount you paid us, if any, for the Service during the period preceding the event giving rise to the claim, or the minimum amount required by applicable law.
  permitted_use:
  - summary: Limited license for personal or internal business use
    text: grant you a limited, non-exclusive, non-transferable, revocable license to access and use the Service for your personal or internal business purposes.
  - summary: Open dataset use under CC BY 4.0
    text: That published dataset, and only that dataset, is made available under the Creative Commons Attribution 4.0 International (CC BY 4.0) license
  - summary: Automated API access within plan limits
    text: Using the API with your own key within those limits is permitted automated access.
  prohibited_use:
  - summary: Automated scraping or bulk collection from the Service
    text: use any automated means, such as bots, scrapers, or crawlers, to access or collect data from the Service, except as expressly permitted by us or by applicable law
  - summary: Reverse engineering
    text: reverse engineer, decompile, or attempt to derive the source code of any part of the Service
  - summary: Building a competing product
    text: use the Service to build a competing product or for any other purpose we reasonably prohibit
  - summary: Sharing API keys or using multiple accounts to evade limits
    text: Do not share a key, and do not use several accounts to get around a limit.
  rate_or_usage_limits_referenced:
    text: Each plan has a daily request limit and a reach into the price history. The current limits are listed at /pricing and in the API documentation at /docs
  redistribution:
    stance: conditional
    text: You may not copy, modify, distribute, sell, lease, or create derivative works from any part of the Service, or remove any proprietary notices, except as expressly permitted by these Terms or by applicable law.
  termination_notice:
    period: null
    text: We may suspend, restrict, or terminate your access to the Service, in whole or in part, at any time, with or without notice
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: FastGPU
provenance_date: '2026-11-09'
provider_name: FastGPU
provider_slug: fastgpu
slug: fastgpu-terms-of-service
source_date: '2026-11-09'
source_filename: fastgpu-terms-of-service.yml
source_heading: Terms of Service
source_page: https://fastgpu.co/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: FastGPU\naid: fastgpu\nurl: https://fastgpu.co/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: October 4, 2026'\npermitted_use:\n- summary: Limited license for personal or internal business use\n  text: grant you a limited, non-exclusive, non-transferable, revocable license to access and use the Service for\n    your personal or internal business purposes.\n- summary: Open dataset use under CC BY 4.0\n  text: That published dataset, and only that dataset, is made available under the Creative Commons Attribution\n    4.0 International (CC BY 4.0) license\n- summary: Automated API access\
  \ within plan limits\n  text: Using the API with your own key within those limits is permitted automated access.\nprohibited_use:\n- summary: Automated scraping or bulk collection from the Service\n  text: use any automated means, such as bots, scrapers, or crawlers, to access or collect data from the Service,\n    except as expressly permitted by us or by applicable law\n- summary: Reverse engineering\n  text: reverse engineer, decompile, or attempt to derive the source code of any part of the Service\n- summary: Building a competing product\n  text: use the Service to build a competing product or for any other purpose we reasonably prohibit\n- summary: Sharing API keys or using multiple accounts to evade limits\n  text: Do not share a key, and do not use several accounts to get around a limit.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: You may not copy, modify, distribute, sell, lease, or create derivative works\
  \ from any part of the Service,\n    or remove any proprietary notices, except as expressly permitted by these Terms or by applicable law.\nattribution:\n  required: true\n  text: Credit FastGPU by name with a link to fastgpu.co wherever the data is shown.\ngoverning_law:\n  jurisdiction: Place where FastGPU is established (not named)\n  text: These Terms, and any dispute arising out of or relating to them or to the Service, are governed by the laws\n    applicable at the place where FastGPU is established\nliability_cap:\n  text: Our total liability for all claims arising out of or relating to the Service or these Terms will not exceed\n    the greater of the amount you paid us, if any, for the Service during the period preceding the event giving\n    rise to the claim, or the minimum amount required by applicable law.\ntermination_notice:\n  period: null\n  text: We may suspend, restrict, or terminate your access to the Service, in whole or in part, at any time, with\n    or without\
  \ notice\nchange_notice:\n  period: null\n  text: When we make material changes, we will take reasonable steps to notify you, such as by posting the updated\n    Terms with a revised effective date or by other appropriate means.\nrate_or_usage_limits_referenced:\n  text: Each plan has a daily request limit and a reach into the price history. The current limits are listed at\n    /pricing and in the API documentation at /docs\n"
source_yaml_url: https://artifacts.apis.io/fastgpu/terms/fastgpu-terms-of-service.yml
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
summary_line: 14 quoted statements, read from FastGPU's own page on 2026-11-09.
synthetic: false
tags:
- Company
- GPU
- Cloud
- Pricing
- Artificial Intelligence
---
