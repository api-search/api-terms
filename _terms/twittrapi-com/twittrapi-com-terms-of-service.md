---
api_specs:
- filename: twittrapi-com-account-actions-api-openapi.yml
  format: yaml
  label: twittrapi-com Account actions API
  slug: twittrapi-com-account-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-account-actions-api-openapi.yml
- filename: twittrapi-com-account-api-openapi.yml
  format: yaml
  label: twittrapi-com Account API
  slug: twittrapi-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-account-api-openapi.yml
- filename: twittrapi-com-communities-api-openapi.yml
  format: yaml
  label: twittrapi-com Communities API
  slug: twittrapi-com-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-communities-api-openapi.yml
- filename: twittrapi-com-jobs-api-openapi.yml
  format: yaml
  label: twittrapi-com Jobs API
  slug: twittrapi-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-jobs-api-openapi.yml
- filename: twittrapi-com-lists-api-openapi.yml
  format: yaml
  label: twittrapi-com Lists API
  slug: twittrapi-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-lists-api-openapi.yml
- filename: twittrapi-com-misc-api-openapi.yml
  format: yaml
  label: twittrapi-com Misc API
  slug: twittrapi-com-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-misc-api-openapi.yml
- filename: twittrapi-com-search-api-openapi.yml
  format: yaml
  label: twittrapi-com Search API
  slug: twittrapi-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-search-api-openapi.yml
- filename: twittrapi-com-trends-api-openapi.yml
  format: yaml
  label: twittrapi-com Trends API
  slug: twittrapi-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-trends-api-openapi.yml
- filename: twittrapi-com-tweets-api-openapi.yml
  format: yaml
  label: twittrapi-com Tweets API
  slug: twittrapi-com-tweets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-tweets-api-openapi.yml
- filename: twittrapi-com-users-api-openapi.yml
  format: yaml
  label: twittrapi-com Users API
  slug: twittrapi-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-users-api-openapi.yml
claim_count: 10
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: prohibited
    text: The Provider does not store X/Twitter content returned by successful API calls ; it is relayed in real time.
  change_notice:
    period: null
    text: We may modify these Terms at any time. Changes take effect when published on this page.
  effective_date: 2 November 2026
  governing_law:
    jurisdiction: Provider's place of business (not named)
    text: These Terms are governed by the law of the Provider's place of business, excluding the UN Convention on Contracts for the International Sale of Goods (CISG).
  liability_cap:
    text: the Provider's aggregate liability for any claim arising under or in connection with these Terms shall not exceed the total fees you paid to the Provider in the three (3) months preceding the event giving rise to the claim.
  permitted_use:
  - summary: Access to API service and dashboard
    text: These Terms of Service ("Terms") govern your access to and use of the API service, the customer dashboard and the associated payment features (together the "Service") provided by TwittrAPI
  - summary: Read endpoints return publicly available data
    text: 'Read endpoints return publicly available data : content that is visible on X without being a follower of the account.'
  prohibited_use:
  - summary: Circumventing service infrastructure or rate limits
    text: not circumvent, disable or otherwise interfere with the Service's infrastructure, security or rate-limiting mechanisms.
  - summary: Violating X terms or applicable law
    text: comply with the X Terms of Service and all applicable X Corp. policies; comply with all applicable laws and regulations
  rate_or_usage_limits_referenced:
    text: Paid accounts get 30 requests per second. Higher rate-limit tiers and monitoring plans are booked in the dashboard for one month at a time
  redistribution:
    stance: unstated
    text: The Service provides technical access only. We do not license any rights to the underlying X/Twitter data
  termination_notice:
    period: null
    text: The Provider may suspend or terminate your access immediately, without prior notice or liability, for any reason
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: twittrapi-com
provenance_date: '2026-11-10'
provider_name: twittrapi-com
provider_slug: twittrapi-com
slug: twittrapi-com-terms-of-service
source_date: '2026-11-10'
source_filename: twittrapi-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.twittrapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: twittrapi-com\naid: twittrapi-com\nurl: https://www.twittrapi.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 2 November 2026\npermitted_use:\n- summary: Access to API service and dashboard\n  text: These Terms of Service (\"Terms\") govern your access to and use of the API service, the customer dashboard\n    and the associated payment features (together the \"Service\") provided by TwittrAPI\n- summary: Read endpoints return publicly available data\n  text: 'Read endpoints return publicly available data : content that is visible on X without being a follower of\n    the account.'\nprohibited_use:\n\
  - summary: Circumventing service infrastructure or rate limits\n  text: not circumvent, disable or otherwise interfere with the Service's infrastructure, security or rate-limiting\n    mechanisms.\n- summary: Violating X terms or applicable law\n  text: comply with the X Terms of Service and all applicable X Corp. policies; comply with all applicable laws\n    and regulations\ncaching:\n  stance: prohibited\n  max_duration: null\n  text: The Provider does not store X/Twitter content returned by successful API calls ; it is relayed in real time.\nredistribution:\n  stance: unstated\n  text: The Service provides technical access only. We do not license any rights to the underlying X/Twitter data\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Provider's place of business (not named)\n  text: These Terms are governed by the law of the Provider's place of business, excluding the UN Convention on\n    Contracts for the International Sale of Goods (CISG).\nliability_cap:\n\
  \  text: the Provider's aggregate liability for any claim arising under or in connection with these Terms shall not\n    exceed the total fees you paid to the Provider in the three (3) months preceding the event giving rise to the\n    claim.\ntermination_notice:\n  period: null\n  text: The Provider may suspend or terminate your access immediately, without prior notice or liability, for any\n    reason\nchange_notice:\n  period: null\n  text: We may modify these Terms at any time. Changes take effect when published on this page.\nrate_or_usage_limits_referenced:\n  text: Paid accounts get 30 requests per second. Higher rate-limit tiers and monitoring plans are booked in the\n    dashboard for one month at a time\n"
source_yaml_url: https://artifacts.apis.io/twittrapi-com/terms/twittrapi-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 10 quoted statements, read from twittrapi-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Twitter
- X
- Data API
- MCP
---
