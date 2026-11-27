---
api_specs:
- filename: youscan-data-import-api-openapi.yml
  format: yaml
  label: YouScan Data Import API
  slug: youscan-data-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youscan/openapi/youscan-data-import-api-openapi.yml
- filename: youscan-history-api-openapi.yml
  format: yaml
  label: YouScan History API
  slug: youscan-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youscan/openapi/youscan-history-api-openapi.yml
- filename: youscan-mentions-api-openapi.yml
  format: yaml
  label: YouScan Mentions API
  slug: youscan-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youscan/openapi/youscan-mentions-api-openapi.yml
- filename: youscan-spaces-api-openapi.yml
  format: yaml
  label: YouScan Spaces API
  slug: youscan-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youscan/openapi/youscan-spaces-api-openapi.yml
- filename: youscan-statistics-api-openapi.yml
  format: yaml
  label: YouScan Statistics API
  slug: youscan-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youscan/openapi/youscan-statistics-api-openapi.yml
- filename: youscan-tags-api-openapi.yml
  format: yaml
  label: YouScan Tags API
  slug: youscan-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youscan/openapi/youscan-tags-api-openapi.yml
- filename: youscan-topics-api-openapi.yml
  format: yaml
  label: YouScan Topics API
  slug: youscan-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youscan/openapi/youscan-topics-api-openapi.yml
- filename: youscan-webhook-api-openapi.yml
  format: yaml
  label: YouScan Webhook API
  slug: youscan-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youscan/openapi/youscan-webhook-api-openapi.yml
claim_count: 11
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
    period: null
    text: null
  effective_date: September 30, 2026
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: UNDER NO CIRCUMSTANCES SHALL THE COMPANY’S LIABILITY EXCEED $1,000 USD, REGARDLESS OF THE AMOUNT PAID BY THE CLIENT.
  permitted_use:
  - summary: 'Permitted Purpose: commercial brand insight from Data Analysis'
    text: The creation by the Client, through Data Analysis, of commercially valuable information concerning brand image
  - summary: Deliverables for legitimate business purposes
    text: The creation by the Client, through Data Analysis, of commercially valuable information
  - summary: API use for internal business purposes
    text: solely for the Client’s internal business purposes and only during the Term specified in the applicable fully executed Order Form
  prohibited_use:
  - summary: No AI model training or dataset building without approval
    text: The Client shall not use, and shall not permit any third party to use, any data, content, materials, exports, API outputs, reports, metadata, media links, public data, or other information obtained from or through the YouScan Services for the purpose of training, fine-tuning, developing, improving, benchmarking, validating, or creating any artificial intelligence, machine learning
  - summary: No competing products from API misuse
    text: Using the Company’s API in any manner not expressly authorized by the Company, including accessing it to create similar or competitive products or services
  - summary: No public display of Mention Wall or derived data
    text: Public display of the YouScan Social Media Mention Wall or data derived therefrom, in any form
  - summary: No public reference to data origin
    text: Publicly referencing the data obtained through the Service without prior written consent from the Company.
  - summary: No unlawful or discriminatory analysis
    text: conducting analysis or research for any unlawful or discriminatory purposes
  rate_or_usage_limits_referenced:
    text: 'Monthly mentions collection per topic: 5,000 (five thousand)'
  redistribution:
    stance: conditional
    text: without the prior written consent of YouScan, and subject to applicable law, display, distribute, or otherwise make data collected via the YouScan Platform available to any member of the intelligence community, or any government or public-sector entity
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: YouScan
provenance_date: '2026-11-10'
provider_name: YouScan
provider_slug: youscan
slug: youscan-terms-of-service
source_date: '2026-11-10'
source_filename: youscan-terms-of-service.yml
source_heading: Terms of Service
source_page: https://youscan.io/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: YouScan\naid: youscan\nurl: https://youscan.io/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: September 30, 2026\npermitted_use:\n- summary: 'Permitted Purpose: commercial brand insight from Data Analysis'\n  text: The creation by the Client, through Data Analysis, of commercially valuable information concerning brand\n    image\n- summary: Deliverables for legitimate business purposes\n  text: The creation by the Client, through Data Analysis, of commercially valuable information\n- summary: API use for internal business purposes\n  text: solely for the Client’s internal\
  \ business purposes and only during the Term specified in the applicable\n    fully executed Order Form\nprohibited_use:\n- summary: No AI model training or dataset building without approval\n  text: The Client shall not use, and shall not permit any third party to use, any data, content, materials, exports,\n    API outputs, reports, metadata, media links, public data, or other information obtained from or through the\n    YouScan Services for the purpose of training, fine-tuning, developing, improving, benchmarking, validating,\n    or creating any artificial intelligence, machine learning\n- summary: No competing products from API misuse\n  text: Using the Company’s API in any manner not expressly authorized by the Company, including accessing it to\n    create similar or competitive products or services\n- summary: No public display of Mention Wall or derived data\n  text: Public display of the YouScan Social Media Mention Wall or data derived therefrom, in any form\n- summary: No\
  \ public reference to data origin\n  text: Publicly referencing the data obtained through the Service without prior written consent from the Company.\n- summary: No unlawful or discriminatory analysis\n  text: conducting analysis or research for any unlawful or discriminatory purposes\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: without the prior written consent of YouScan, and subject to applicable law, display, distribute, or otherwise\n    make data collected via the YouScan Platform available to any member of the intelligence community, or any government\n    or public-sector entity\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: UNDER NO CIRCUMSTANCES SHALL THE COMPANY’S LIABILITY EXCEED $1,000 USD, REGARDLESS OF THE AMOUNT PAID BY\n    THE CLIENT.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text:\
  \ null\nrate_or_usage_limits_referenced:\n  text: 'Monthly mentions collection per topic: 5,000 (five thousand)'\n"
source_yaml_url: https://artifacts.apis.io/youscan/terms/youscan-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- liability_cap
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from YouScan's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Social Media Listening
- Social Intelligence
- Consumer Insights
- Sentiment Analysis
- Media Monitoring
- Analytics
- Artificial Intelligence
---
