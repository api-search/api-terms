---
api_specs:
- filename: char-gen-com-account-catalog-api-openapi.yml
  format: yaml
  label: CharGen Account & catalog API
  slug: char-gen-com-account-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/char-gen-com/openapi/char-gen-com-account-catalog-api-openapi.yml
- filename: char-gen-com-billing-api-openapi.yml
  format: yaml
  label: CharGen Billing API
  slug: char-gen-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/char-gen-com/openapi/char-gen-com-billing-api-openapi.yml
- filename: char-gen-com-entities-api-openapi.yml
  format: yaml
  label: CharGen Entities API
  slug: char-gen-com-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/char-gen-com/openapi/char-gen-com-entities-api-openapi.yml
- filename: char-gen-com-generations-api-openapi.yml
  format: yaml
  label: CharGen Generations API
  slug: char-gen-com-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/char-gen-com/openapi/char-gen-com-generations-api-openapi.yml
- filename: char-gen-com-ping-api-openapi.yml
  format: yaml
  label: CharGen Ping API
  slug: char-gen-com-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/char-gen-com/openapi/char-gen-com-ping-api-openapi.yml
- filename: char-gen-com-public-pricing-api-openapi.yml
  format: yaml
  label: CharGen Public pricing API
  slug: char-gen-com-public-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/char-gen-com/openapi/char-gen-com-public-pricing-api-openapi.yml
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
    period: 30 days
    text: until we move them to one on at least 30 days' notice by email.
  effective_date: Version 1.1, June 2026
  governing_law:
    jurisdiction: England and Wales
    text: This agreement is governed by the laws of England and Wales.
  liability_cap:
    text: each party's total aggregate liability arising out of or in connection with this agreement is capped at the total fees you paid to us in the twelve months before the event giving rise to the claim.
  permitted_use:
  - summary: Licence to call API and use Output in Partner Product
    text: We grant you a non-exclusive, non-transferable, revocable licence to call the API and to use the Output inside the Partner Product, for the term of this agreement and subject to these terms.
  - summary: Embed Output and make it available to End Users
    text: embed the Output in the Partner Product and make that Output available to your End Users as part of the Partner Product;
  prohibited_use:
  - summary: No resale or re-exposure of raw API
    text: resell, sublicense, proxy, relay, or otherwise re-expose the raw API, the API Keys, or raw API responses to your End Users or any third party as an API or developer product;
  - summary: No scraping Outputs for competing dataset or model
    text: scrape, harvest, or systematically extract Outputs to build a competing dataset, model, or service;
  - summary: No circumventing rate limits or threatening security
    text: use the API in a way that threatens the security, integrity, or availability of the Service, including circumventing rate limits or other controls.
  rate_or_usage_limits_referenced:
    text: The current limit is 120 requests per minute per API Key.
  redistribution:
    stance: conditional
    text: End Users may receive the Output as part of the Partner Product.
  termination_notice:
    period: null
    text: Either party may terminate this agreement on reasonable written notice.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: CharGen
provenance_date: '2026-11-09'
provider_name: CharGen
provider_slug: char-gen-com
slug: char-gen-com-terms-of-service
source_date: '2026-11-09'
source_filename: char-gen-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://char-gen.com/developers/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: CharGen\naid: char-gen-com\nurl: https://char-gen.com/developers/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Version 1.1, June 2026\npermitted_use:\n- summary: Licence to call API and use Output in Partner Product\n  text: We grant you a non-exclusive, non-transferable, revocable licence to call the API and to use the Output\n    inside the Partner Product, for the term of this agreement and subject to these terms.\n- summary: Embed Output and make it available to End Users\n  text: embed the Output in the Partner Product and make that Output available to your End Users as part of the\n    Partner\
  \ Product;\nprohibited_use:\n- summary: No resale or re-exposure of raw API\n  text: resell, sublicense, proxy, relay, or otherwise re-expose the raw API, the API Keys, or raw API responses\n    to your End Users or any third party as an API or developer product;\n- summary: No scraping Outputs for competing dataset or model\n  text: scrape, harvest, or systematically extract Outputs to build a competing dataset, model, or service;\n- summary: No circumventing rate limits or threatening security\n  text: use the API in a way that threatens the security, integrity, or availability of the Service, including circumventing\n    rate limits or other controls.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: End Users may receive the Output as part of the Partner Product.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: England and Wales\n  text: This agreement is governed by the laws of England and\
  \ Wales.\nliability_cap:\n  text: each party's total aggregate liability arising out of or in connection with this agreement is capped at\n    the total fees you paid to us in the twelve months before the event giving rise to the claim.\ntermination_notice:\n  period: null\n  text: Either party may terminate this agreement on reasonable written notice.\nchange_notice:\n  period: 30 days\n  text: until we move them to one on at least 30 days' notice by email.\nrate_or_usage_limits_referenced:\n  text: The current limit is 120 requests per minute per API Key.\n"
source_yaml_url: https://artifacts.apis.io/char-gen-com/terms/char-gen-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from CharGen's own page on 2026-11-09.
synthetic: false
tags:
- AI Art
- RPG Tools
- Character Generation
- Map Generation
- Campaign Building
- Audio Generation
---
