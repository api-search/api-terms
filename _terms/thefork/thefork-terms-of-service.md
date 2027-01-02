---
api_specs:
- filename: thefork-customers-api-openapi.yml
  format: yaml
  label: TheFork Customers API
  slug: thefork-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-customers-api-openapi.yml
- filename: thefork-orders-api-openapi.yml
  format: yaml
  label: TheFork Orders API
  slug: thefork-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-orders-api-openapi.yml
- filename: thefork-reservations-api-openapi.yml
  format: yaml
  label: TheFork Reservations API
  slug: thefork-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-reservations-api-openapi.yml
- filename: thefork-reviews-api-openapi.yml
  format: yaml
  label: TheFork Reviews API
  slug: thefork-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-reviews-api-openapi.yml
- filename: thefork-booking-flow-api-openapi.yml
  format: yaml
  label: TheFork Booking flow API
  slug: thefork-booking-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-booking-flow-api-openapi.yml
- filename: thefork-create-api-openapi.yml
  format: yaml
  label: TheFork Create API
  slug: thefork-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-create-api-openapi.yml
- filename: thefork-data-api-openapi.yml
  format: yaml
  label: TheFork Data API
  slug: thefork-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-data-api-openapi.yml
- filename: thefork-logo-api-openapi.yml
  format: yaml
  label: TheFork Logo API
  slug: thefork-logo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-logo-api-openapi.yml
- filename: thefork-phone-api-openapi.yml
  format: yaml
  label: TheFork Phone API
  slug: thefork-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-phone-api-openapi.yml
- filename: thefork-review-flow-api-openapi.yml
  format: yaml
  label: TheFork Review flow API
  slug: thefork-review-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-review-flow-api-openapi.yml
- filename: thefork-1-api-openapi.yml
  format: yaml
  label: TheFork 1 API
  slug: thefork-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-1-api-openapi.yml
- filename: thefork-authentication-api-openapi.yml
  format: yaml
  label: TheFork Authentication API
  slug: thefork-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-authentication-api-openapi.yml
claim_count: 11
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: conditional
    text: Any caching of Data is subject to the prior approval of TheFork who may impose an update frequency.
  change_notice:
    period: null
    text: TheFork may modify the TheFork Partners API, permitted API calls, the permitted use under this Agreement, or any of the benefits and/or features provided in connection with your use of the API with or without notice to you.
  governing_law:
    jurisdiction: France (only if no Core Agreement is executed)
    text: shall be governed by and interpreted in accordance with the law of France.
  liability_cap:
    text: TheFork’s liability is limited to real and direct financial losses to the extent they are caused by the proven negligence of TheFork.
  permitted_use:
  - summary: Use to serve booking users on your site or app
    text: Your interaction with and use of the API is permitted solely as strictly necessary to allow users of your website or app to make Requests and view Data in response
  prohibited_use:
  - summary: Use beyond the stated purpose
    text: you will not use the TheFork Partners API or the Data in any manner or for any purpose that may be contrary to any law or regulation
  - summary: Metrics or analysis of API or Data
    text: you will not create or disclose metrics about, or perform any analysis of, the Partners API or the Data for any purpose;
  - summary: Scraping the TheFork Site
    text: you will not use robots, spiders, scraping or other technology to access or use the TheFork Site to obtain any information beyond the Data made available to you via the TheFork Partners API;
  rate_or_usage_limits_referenced:
    text: You will be subject to a limit of 200 API Calls per minute and 10.000 API Calls per day.
  redistribution:
    stance: prohibited
    text: Forwarding any Data or forward distribution of any Data is strictly prohibited.
  termination_notice:
    period: null
    text: TheFork is entitled to terminate the Agreement according to the termination clause set forth in the Core Agreement.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: TheFork
provenance_date: '2026-11-10'
provider_name: TheFork
provider_slug: thefork
slug: thefork-terms-of-service
source_date: '2026-11-10'
source_filename: thefork-terms-of-service.yml
source_heading: Terms of Service
source_page: https://docs.thefork.io/pdf/LaFourchette-Partners-API-Licence-2.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: TheFork\naid: thefork\nurl: https://docs.thefork.io/pdf/LaFourchette-Partners-API-Licence-2.pdf\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Use to serve booking users on your site or app\n  text: Your interaction with and use of the API is permitted solely as strictly necessary to allow users of your\n    website or app to make Requests and view Data in response\nprohibited_use:\n- summary: Use beyond the stated purpose\n  text: you will not use the TheFork Partners API or the Data in any manner or for any purpose that may be contrary\n    to any law or regulation\n- summary:\
  \ Metrics or analysis of API or Data\n  text: you will not create or disclose metrics about, or perform any analysis of, the Partners API or the Data\n    for any purpose;\n- summary: Scraping the TheFork Site\n  text: you will not use robots, spiders, scraping or other technology to access or use the TheFork Site to obtain\n    any information beyond the Data made available to you via the TheFork Partners API;\ncaching:\n  stance: conditional\n  max_duration: null\n  text: Any caching of Data is subject to the prior approval of TheFork who may impose an update frequency.\nredistribution:\n  stance: prohibited\n  text: Forwarding any Data or forward distribution of any Data is strictly prohibited.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: France (only if no Core Agreement is executed)\n  text: shall be governed by and interpreted in accordance with the law of France.\nliability_cap:\n  text: TheFork’s liability is limited to real and direct financial\
  \ losses to the extent they are caused by the\n    proven negligence of TheFork.\ntermination_notice:\n  period: null\n  text: TheFork is entitled to terminate the Agreement according to the termination clause set forth in the Core\n    Agreement.\nchange_notice:\n  period: null\n  text: TheFork may modify the TheFork Partners API, permitted API calls, the permitted use under this Agreement,\n    or any of the benefits and/or features provided in connection with your use of the API with or without notice\n    to you.\nrate_or_usage_limits_referenced:\n  text: You will be subject to a limit of 200 API Calls per minute and 10.000 API Calls per day.\n"
source_yaml_url: https://artifacts.apis.io/thefork/terms/thefork-terms-of-service.yml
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
summary_line: 11 quoted statements, read from TheFork's own page on 2026-11-10.
synthetic: false
tags:
- Restaurant
- Reservations
- Booking
- Dining
- Point-of-Sale
- Marketplace
---
