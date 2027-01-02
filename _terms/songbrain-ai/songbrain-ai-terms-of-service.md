---
api_specs:
- filename: songbrain-ai-about-api-openapi.yml
  format: yaml
  label: songbrain-ai About API
  slug: songbrain-ai-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-about-api-openapi.yml
- filename: songbrain-ai-account-api-openapi.yml
  format: yaml
  label: songbrain-ai Account API
  slug: songbrain-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-account-api-openapi.yml
- filename: songbrain-ai-examples-no-key-api-openapi.yml
  format: yaml
  label: songbrain-ai Examples (no key) API
  slug: songbrain-ai-examples-no-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-examples-no-key-api-openapi.yml
- filename: songbrain-ai-songs-api-openapi.yml
  format: yaml
  label: songbrain-ai Songs API
  slug: songbrain-ai-songs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-songs-api-openapi.yml
- filename: songbrain-ai-webhooks-api-openapi.yml
  format: yaml
  label: songbrain-ai Webhooks API
  slug: songbrain-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songbrain-ai/openapi/songbrain-ai-webhooks-api-openapi.yml
claim_count: 14
description: ''
doc:
  attribution:
    required: false
    text: No attribution to Songbrain is required.
  caching:
    max_duration: null
    stance: allowed
    text: Store them as long as you like.
  change_notice:
    period: null
    text: For material changes that affect existing accounts, we will provide reasonable advance notice (e.g. by email or in-app banner).
  effective_date: 'Last updated: November 10, 2026 (rev. 19)'
  governing_law:
    jurisdiction: Switzerland
    text: These Terms are governed by Swiss law, excluding the UN Convention on Contracts for the International Sale of Goods (CISG).
  liability_cap:
    text: For damages caused by simple negligence, we are only liable for the breach of a material contractual obligation. In such cases liability is limited to the foreseeable damages typical for this type of contract.
  permitted_use:
  - summary: Use API results in own paid product
    text: You may use the API as part of your own paid product or SaaS, including products that generate images or videos for your customers.
  - summary: Pass results to end users
    text: You may show, deliver and let your users download results, in full or in part, changed or unchanged.
  - summary: Use results to train own models
    text: You may use results to build, tune or train your own models and features (for example a video model or a recommendation system).
  prohibited_use:
  - summary: Scraping or reselling data/outputs
    text: scrape, mass-extract, or resell our data, models or analysis outputs without our prior written consent
  - summary: Reselling raw API access
    text: 'Not allowed without written consent: reselling or sublicensing raw API access (letting third parties call the API through your keys as their own API), or redistributing results in bulk as a music-analysis API or dataset of their own.'
  - summary: Circumventing limits
    text: Do not try to get around them, for example with multiple accounts or keys used to multiply the free songs.
  rate_or_usage_limits_referenced:
    text: 'The API has technical limits: file size and length, requests per minute, songs in parallel and songs per day. They are published in the API documentation and may be adjusted to protect the Service.'
  redistribution:
    stance: conditional
    text: 'Not allowed without written consent: reselling or sublicensing raw API access (letting third parties call the API through your keys as their own API), or redistributing results in bulk as a music-analysis API or dataset of their own.'
  termination_notice:
    period: null
    text: We may suspend or terminate your account if you materially breach these Terms, with notice where reasonably possible.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: songbrain-ai
provenance_date: '2026-11-10'
provider_name: songbrain-ai
provider_slug: songbrain-ai
slug: songbrain-ai-terms-of-service
source_date: '2026-11-10'
source_filename: songbrain-ai-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.songbrain.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: songbrain-ai\naid: songbrain-ai\nurl: https://www.songbrain.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: November 10, 2026 (rev. 19)'\npermitted_use:\n- summary: Use API results in own paid product\n  text: You may use the API as part of your own paid product or SaaS, including products that generate images or\n    videos for your customers.\n- summary: Pass results to end users\n  text: You may show, deliver and let your users download results, in full or in part, changed or unchanged.\n- summary: Use results to train own models\n  text: You may use results to build, tune or train\
  \ your own models and features (for example a video model or a\n    recommendation system).\nprohibited_use:\n- summary: Scraping or reselling data/outputs\n  text: scrape, mass-extract, or resell our data, models or analysis outputs without our prior written consent\n- summary: Reselling raw API access\n  text: 'Not allowed without written consent: reselling or sublicensing raw API access (letting third parties call\n    the API through your keys as their own API), or redistributing results in bulk as a music-analysis API or dataset\n    of their own.'\n- summary: Circumventing limits\n  text: Do not try to get around them, for example with multiple accounts or keys used to multiply the free songs.\ncaching:\n  stance: allowed\n  max_duration: null\n  text: Store them as long as you like.\nredistribution:\n  stance: conditional\n  text: 'Not allowed without written consent: reselling or sublicensing raw API access (letting third parties call\n    the API through your keys as their own\
  \ API), or redistributing results in bulk as a music-analysis API or dataset\n    of their own.'\nattribution:\n  required: false\n  text: No attribution to Songbrain is required.\ngoverning_law:\n  jurisdiction: Switzerland\n  text: These Terms are governed by Swiss law, excluding the UN Convention on Contracts for the International Sale\n    of Goods (CISG).\nliability_cap:\n  text: For damages caused by simple negligence, we are only liable for the breach of a material contractual obligation.\n    In such cases liability is limited to the foreseeable damages typical for this type of contract.\ntermination_notice:\n  period: null\n  text: We may suspend or terminate your account if you materially breach these Terms, with notice where reasonably\n    possible.\nchange_notice:\n  period: null\n  text: For material changes that affect existing accounts, we will provide reasonable advance notice (e.g. by email\n    or in-app banner).\nrate_or_usage_limits_referenced:\n  text: 'The API has\
  \ technical limits: file size and length, requests per minute, songs in parallel and songs per\n    day. They are published in the API documentation and may be adjusted to protect the Service.'\n"
source_yaml_url: https://artifacts.apis.io/songbrain-ai/terms/songbrain-ai-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 14 quoted statements, read from songbrain-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Music
- Video
---
