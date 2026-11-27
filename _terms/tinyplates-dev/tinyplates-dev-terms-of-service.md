---
api_specs:
- filename: tinyplates-dev-health-api-openapi.yml
  format: yaml
  label: tinyplates-dev Health API
  slug: tinyplates-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyplates-dev/openapi/tinyplates-dev-health-api-openapi.yml
- filename: tinyplates-dev-ingredients-api-openapi.yml
  format: yaml
  label: tinyplates-dev Ingredients API
  slug: tinyplates-dev-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyplates-dev/openapi/tinyplates-dev-ingredients-api-openapi.yml
- filename: tinyplates-dev-pantry-api-openapi.yml
  format: yaml
  label: tinyplates-dev Pantry API
  slug: tinyplates-dev-pantry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyplates-dev/openapi/tinyplates-dev-pantry-api-openapi.yml
- filename: tinyplates-dev-popular-api-openapi.yml
  format: yaml
  label: tinyplates-dev Popular API
  slug: tinyplates-dev-popular-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyplates-dev/openapi/tinyplates-dev-popular-api-openapi.yml
- filename: tinyplates-dev-recipes-api-openapi.yml
  format: yaml
  label: tinyplates-dev Recipes API
  slug: tinyplates-dev-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyplates-dev/openapi/tinyplates-dev-recipes-api-openapi.yml
- filename: tinyplates-dev-root-api-openapi.yml
  format: yaml
  label: tinyplates-dev Root API
  slug: tinyplates-dev-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyplates-dev/openapi/tinyplates-dev-root-api-openapi.yml
- filename: tinyplates-dev-search-api-openapi.yml
  format: yaml
  label: tinyplates-dev Search API
  slug: tinyplates-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyplates-dev/openapi/tinyplates-dev-search-api-openapi.yml
- filename: tinyplates-dev-shoppinglist-api-openapi.yml
  format: yaml
  label: tinyplates-dev Shopping List API
  slug: tinyplates-dev-shoppinglist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyplates-dev/openapi/tinyplates-dev-shoppinglist-api-openapi.yml
- filename: tinyplates-dev-status-api-openapi.yml
  format: yaml
  label: tinyplates-dev Status API
  slug: tinyplates-dev-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyplates-dev/openapi/tinyplates-dev-status-api-openapi.yml
- filename: tinyplates-dev-substitutions-api-openapi.yml
  format: yaml
  label: tinyplates-dev Substitutions API
  slug: tinyplates-dev-substitutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyplates-dev/openapi/tinyplates-dev-substitutions-api-openapi.yml
claim_count: 13
description: ''
doc:
  attribution:
    required: false
    text: Attribution isn’t required, but every recipe includes its url , the page it came from, if you’d like to link back.
  caching:
    max_duration: null
    stance: conditional
    text: Caching what your users request is welcome, and so is caching the versions you translate. Please don’t keep cached recipes forever, though. Recipes are updated at the source and we pick up those changes, so give your cache a TTL.
  change_notice:
    period: null
    text: Material changes will be posted here before they take effect
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: we are not liable for losses arising from its use, so far as the law allows.
  permitted_use:
  - summary: Display, translate and adapt recipes
    text: You can display, translate and adapt the recipes you get from the API, including in commercial apps.
  - summary: Lookup use for user requests
    text: This API is for looking up the recipes your users actually ask for.
  prohibited_use:
  - summary: Resale or passing off the API
    text: resell the API itself, or pass it off as your own service
  - summary: Systematic copying of the index
    text: systematically copy the index — paging through the endpoints to build your own database of it, walking the id space, or spreading that work across accounts, keys or addresses
  - summary: Unlawful use
    text: use it for anything unlawful
  - summary: Disrupting or circumventing limits
    text: attempt to disrupt the service, or work around its limits or authentication
  rate_or_usage_limits_referenced:
    text: On the free plan your account gets 50 requests a day and 300 a week across all of its keys.
  redistribution:
    stance: prohibited
    text: resell the API itself, or pass it off as your own service
  termination_notice:
    period: null
    text: You can stop using the API at any time and ask us to delete your account
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: tinyplates-dev
provenance_date: '2026-11-10'
provider_name: tinyplates-dev
provider_slug: tinyplates-dev
slug: tinyplates-dev-terms-of-service
source_date: '2026-11-10'
source_filename: tinyplates-dev-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.tinyplates.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: tinyplates-dev\naid: tinyplates-dev\nurl: https://www.tinyplates.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Display, translate and adapt recipes\n  text: You can display, translate and adapt the recipes you get from the API, including in commercial apps.\n- summary: Lookup use for user requests\n  text: This API is for looking up the recipes your users actually ask for.\nprohibited_use:\n- summary: Resale or passing off the API\n  text: resell the API itself, or pass it off as your own service\n- summary: Systematic copying of the index\n  text: systematically\
  \ copy the index — paging through the endpoints to build your own database of it, walking the\n    id space, or spreading that work across accounts, keys or addresses\n- summary: Unlawful use\n  text: use it for anything unlawful\n- summary: Disrupting or circumventing limits\n  text: attempt to disrupt the service, or work around its limits or authentication\ncaching:\n  stance: conditional\n  max_duration: null\n  text: Caching what your users request is welcome, and so is caching the versions you translate. Please don’t keep\n    cached recipes forever, though. Recipes are updated at the source and we pick up those changes, so give your\n    cache a TTL.\nredistribution:\n  stance: prohibited\n  text: resell the API itself, or pass it off as your own service\nattribution:\n  required: false\n  text: Attribution isn’t required, but every recipe includes its url , the page it came from, if you’d like to\n    link back.\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n\
  \  text: we are not liable for losses arising from its use, so far as the law allows.\ntermination_notice:\n  period: null\n  text: You can stop using the API at any time and ask us to delete your account\nchange_notice:\n  period: null\n  text: Material changes will be posted here before they take effect\nrate_or_usage_limits_referenced:\n  text: On the free plan your account gets 50 requests a day and 300 a week across all of its keys.\n"
source_yaml_url: https://artifacts.apis.io/tinyplates-dev/terms/tinyplates-dev-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 13 quoted statements, read from tinyplates-dev's own page on 2026-11-10.
synthetic: false
tags:
- Food
- Recipes
- Search
- Developers
---
