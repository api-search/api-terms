---
api_specs:
- filename: recipe-api-discovery-api-openapi.yml
  format: yaml
  label: Recipe API Discovery API
  slug: recipe-api-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recipe-api/openapi/recipe-api-discovery-api-openapi.yml
- filename: recipe-api-image-generation-api-openapi.yml
  format: yaml
  label: Recipe API Image Generation API
  slug: recipe-api-image-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recipe-api/openapi/recipe-api-image-generation-api-openapi.yml
- filename: recipe-api-ingredients-api-openapi.yml
  format: yaml
  label: Recipe API Ingredients API
  slug: recipe-api-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recipe-api/openapi/recipe-api-ingredients-api-openapi.yml
- filename: recipe-api-public-api-openapi.yml
  format: yaml
  label: Recipe API Public API
  slug: recipe-api-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recipe-api/openapi/recipe-api-public-api-openapi.yml
- filename: recipe-api-recipes-api-openapi.yml
  format: yaml
  label: Recipe API Recipes API
  slug: recipe-api-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recipe-api/openapi/recipe-api-recipes-api-openapi.yml
claim_count: 15
description: ''
doc:
  attribution:
    required: false
    text: Attribution is NOT required. You may use recipe data in your applications without crediting Recipe API.
  caching:
    max_duration: 7-day local caching
    stance: conditional
    text: 'Evaluation : No caching (evaluation use only) Personal ($9/mo) : No caching (personal, non-commercial use only) Developer ($29/mo) : 24-hour local caching Production ($99/mo) : 7-day local caching Scale ($299/mo) : Persistent application caching Enterprise (quote only) : Custom caching + white-label rights'
  change_notice:
    period: 30 days
    text: For material changes, we will provide at least 30 days notice via email or a prominent notice on our website.
  effective_date: 'Last updated: August 9, 2026'
  governing_law:
    jurisdiction: England and Wales
    text: These Terms shall be governed by and construed in accordance with the laws of England and Wales, without regard to its conflict of law provisions.
  liability_cap:
    text: Our total liability to you for any claims arising from your use of the Service shall not exceed the amounts paid by you to us in the 12 months preceding the claim
  permitted_use:
  - summary: Build apps and integrate recipe data
    text: Build applications that display or utilize recipe data
  - summary: Cache responses per plan
    text: Cache API responses according to your plan's caching rights (see Section 6)
  prohibited_use:
  - summary: No resale or redistribution of raw API access
    text: Resell, sublicense, or redistribute raw API access to third parties
  - summary: No competing database or API
    text: Use the Service to build a competing recipe database or API
  - summary: No bulk extraction as dataset
    text: Bulk extract, download, or reconstruct the catalog as a standalone dataset except as expressly permitted in a written agreement
  - summary: No AI/ML training without license
    text: Use Service data to train, fine-tune, evaluate, benchmark, or develop machine learning or artificial intelligence models without a separate written license
  - summary: No automated account creation
    text: Use automated means to create accounts or generate API keys
  rate_or_usage_limits_referenced:
    text: 'Each plan has specific rate limits: Evaluation : 50 lifetime detail requests, 50 requests/day, 60 requests/minute, 50 lifetime unique recipes, Generate 1 lifetime'
  redistribution:
    stance: prohibited
    text: Resell, sublicense, or redistribute raw API access to third parties
  termination_notice:
    period: 30 days
    text: We may also terminate with 30 days notice for any reason.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Recipe API
provenance_date: '2026-11-10'
provider_name: Recipe API
provider_slug: recipe-api
slug: recipe-api-terms-of-service
source_date: '2026-11-10'
source_filename: recipe-api-terms-of-service.yml
source_heading: Terms of Service
source_page: https://recipe-api.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Recipe API\naid: recipe-api\nurl: https://recipe-api.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: August 9, 2026'\npermitted_use:\n- summary: Build apps and integrate recipe data\n  text: Build applications that display or utilize recipe data\n- summary: Cache responses per plan\n  text: Cache API responses according to your plan's caching rights (see Section 6)\nprohibited_use:\n- summary: No resale or redistribution of raw API access\n  text: Resell, sublicense, or redistribute raw API access to third parties\n- summary: No competing database or API\n  text: Use the Service to build\
  \ a competing recipe database or API\n- summary: No bulk extraction as dataset\n  text: Bulk extract, download, or reconstruct the catalog as a standalone dataset except as expressly permitted\n    in a written agreement\n- summary: No AI/ML training without license\n  text: Use Service data to train, fine-tune, evaluate, benchmark, or develop machine learning or artificial intelligence\n    models without a separate written license\n- summary: No automated account creation\n  text: Use automated means to create accounts or generate API keys\ncaching:\n  stance: conditional\n  max_duration: 7-day local caching\n  text: 'Evaluation : No caching (evaluation use only) Personal ($9/mo) : No caching (personal, non-commercial use\n    only) Developer ($29/mo) : 24-hour local caching Production ($99/mo) : 7-day local caching Scale ($299/mo) :\n    Persistent application caching Enterprise (quote only) : Custom caching + white-label rights'\nredistribution:\n  stance: prohibited\n  text: Resell,\
  \ sublicense, or redistribute raw API access to third parties\nattribution:\n  required: false\n  text: Attribution is NOT required. You may use recipe data in your applications without crediting Recipe API.\ngoverning_law:\n  jurisdiction: England and Wales\n  text: These Terms shall be governed by and construed in accordance with the laws of England and Wales, without\n    regard to its conflict of law provisions.\nliability_cap:\n  text: Our total liability to you for any claims arising from your use of the Service shall not exceed the amounts\n    paid by you to us in the 12 months preceding the claim\ntermination_notice:\n  period: 30 days\n  text: We may also terminate with 30 days notice for any reason.\nchange_notice:\n  period: 30 days\n  text: For material changes, we will provide at least 30 days notice via email or a prominent notice on our website.\nrate_or_usage_limits_referenced:\n  text: 'Each plan has specific rate limits: Evaluation : 50 lifetime detail requests, 50 requests/day,\
  \ 60 requests/minute,\n    50 lifetime unique recipes, Generate 1 lifetime'\n"
source_yaml_url: https://artifacts.apis.io/recipe-api/terms/recipe-api-terms-of-service.yml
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
summary_line: 15 quoted statements, read from Recipe API's own page on 2026-11-10.
synthetic: false
tags:
- Recipes
- Food
- Nutrition
- Ingredients
- Data
- Generative AI
- MCP
- Agents
---
