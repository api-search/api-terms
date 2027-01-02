---
api_specs:
- filename: spoken-md-balance-api-openapi.yml
  format: yaml
  label: spoken-md Balance API
  slug: spoken-md-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoken-md/openapi/spoken-md-balance-api-openapi.yml
- filename: spoken-md-buy-api-openapi.yml
  format: yaml
  label: spoken-md Buy API
  slug: spoken-md-buy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoken-md/openapi/spoken-md-buy-api-openapi.yml
- filename: spoken-md-following-api-openapi.yml
  format: yaml
  label: spoken-md Following API
  slug: spoken-md-following-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoken-md/openapi/spoken-md-following-api-openapi.yml
- filename: spoken-md-new-api-openapi.yml
  format: yaml
  label: spoken-md New API
  slug: spoken-md-new-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoken-md/openapi/spoken-md-new-api-openapi.yml
- filename: spoken-md-podcasts-api-openapi.yml
  format: yaml
  label: spoken-md Podcasts API
  slug: spoken-md-podcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoken-md/openapi/spoken-md-podcasts-api-openapi.yml
- filename: spoken-md-search-api-openapi.yml
  format: yaml
  label: spoken-md Search API
  slug: spoken-md-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoken-md/openapi/spoken-md-search-api-openapi.yml
- filename: spoken-md-top-up-api-openapi.yml
  format: yaml
  label: spoken-md Top Up API
  slug: spoken-md-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoken-md/openapi/spoken-md-top-up-api-openapi.yml
- filename: spoken-md-transcripts-api-openapi.yml
  format: yaml
  label: spoken-md Transcripts API
  slug: spoken-md-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoken-md/openapi/spoken-md-transcripts-api-openapi.yml
claim_count: 14
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: conditional
    text: Repeat fetches through the API keep working from Spoken's cache after an upstream withdrawal.
  change_notice:
    period: null
    text: Material changes will be communicated via the email associated with your API key.
  effective_date: September 2026
  governing_law:
    jurisdiction: Netherlands
    text: These terms are governed by the laws of the Netherlands.
  liability_cap:
    text: Our total liability is limited to the amount you have paid for credits in the 12 months preceding the claim.
  permitted_use:
  - summary: Any lawful API use
    text: You may use the API for any lawful purpose.
  - summary: Keep and use fetched transcripts
    text: Keep the transcripts you fetch for as long as you like — including in a permanent personal or internal archive, a knowledge base, a vector store, or an LLM's context window.
  - summary: Quote and publish derived work
    text: Search them, analyse them, summarise them, quote passages from them in what you build and show those to your own users, publish the work you produce from them, and automate all of it.
  prohibited_use:
  - summary: No redistribution as dataset or resale
    text: Redistribute raw transcripts as a standalone dataset or corpus, resell API access or credits, or use transcripts fetched from Spoken to build or train a competing transcript or podcast-data API.
  - summary: No reselling raw API access
    text: Resell raw API access or credits to third parties
  - summary: No circumventing authentication or limits
    text: Attempt to circumvent authentication or credit limits
  - summary: No overloading the API
    text: Use the service to overload or disrupt the API infrastructure
  rate_or_usage_limits_referenced:
    text: Attempt to circumvent authentication or credit limits
  redistribution:
    stance: prohibited
    text: Redistribute raw transcripts as a standalone dataset or corpus, resell API access or credits, or use transcripts fetched from Spoken to build or train a competing transcript or podcast-data API.
  termination_notice:
    period: null
    text: We may suspend or terminate your API key if you violate these terms; unused credits are not refunded in that case. You may stop using the service at any time
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: spoken-md
provenance_date: '2026-11-10'
provider_name: spoken-md
provider_slug: spoken-md
slug: spoken-md-terms-of-service
source_date: '2026-11-10'
source_filename: spoken-md-terms-of-service.yml
source_heading: Terms of Service
source_page: https://spoken.md/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: spoken-md\naid: spoken-md\nurl: https://spoken.md/terms.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: September 2026\npermitted_use:\n- summary: Any lawful API use\n  text: You may use the API for any lawful purpose.\n- summary: Keep and use fetched transcripts\n  text: Keep the transcripts you fetch for as long as you like — including in a permanent personal or internal archive,\n    a knowledge base, a vector store, or an LLM's context window.\n- summary: Quote and publish derived work\n  text: Search them, analyse them, summarise them, quote passages from them in what you build and show those to\n\
  \    your own users, publish the work you produce from them, and automate all of it.\nprohibited_use:\n- summary: No redistribution as dataset or resale\n  text: Redistribute raw transcripts as a standalone dataset or corpus, resell API access or credits, or use transcripts\n    fetched from Spoken to build or train a competing transcript or podcast-data API.\n- summary: No reselling raw API access\n  text: Resell raw API access or credits to third parties\n- summary: No circumventing authentication or limits\n  text: Attempt to circumvent authentication or credit limits\n- summary: No overloading the API\n  text: Use the service to overload or disrupt the API infrastructure\ncaching:\n  stance: conditional\n  max_duration: null\n  text: Repeat fetches through the API keep working from Spoken's cache after an upstream withdrawal.\nredistribution:\n  stance: prohibited\n  text: Redistribute raw transcripts as a standalone dataset or corpus, resell API access or credits, or use transcripts\n\
  \    fetched from Spoken to build or train a competing transcript or podcast-data API.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Netherlands\n  text: These terms are governed by the laws of the Netherlands.\nliability_cap:\n  text: Our total liability is limited to the amount you have paid for credits in the 12 months preceding the claim.\ntermination_notice:\n  period: null\n  text: We may suspend or terminate your API key if you violate these terms; unused credits are not refunded in\n    that case. You may stop using the service at any time\nchange_notice:\n  period: null\n  text: Material changes will be communicated via the email associated with your API key.\nrate_or_usage_limits_referenced:\n  text: Attempt to circumvent authentication or credit limits\n"
source_yaml_url: https://artifacts.apis.io/spoken-md/terms/spoken-md-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 14 quoted statements, read from spoken-md's own page on 2026-11-10.
synthetic: false
tags:
- Podcasts
- Transcripts
- Markdown
- Artificial Intelligence
---
