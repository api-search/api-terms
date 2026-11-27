---
api_specs:
- filename: pepbank-io-account-api-openapi.yml
  format: yaml
  label: PepBank Account API
  slug: pepbank-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepbank-io/openapi/pepbank-io-account-api-openapi.yml
- filename: pepbank-io-contribute-api-openapi.yml
  format: yaml
  label: PepBank Contribute API
  slug: pepbank-io-contribute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepbank-io/openapi/pepbank-io-contribute-api-openapi.yml
- filename: pepbank-io-evidence-api-openapi.yml
  format: yaml
  label: PepBank Evidence API
  slug: pepbank-io-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepbank-io/openapi/pepbank-io-evidence-api-openapi.yml
- filename: pepbank-io-exports-api-openapi.yml
  format: yaml
  label: PepBank Exports API
  slug: pepbank-io-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepbank-io/openapi/pepbank-io-exports-api-openapi.yml
- filename: pepbank-io-peptides-api-openapi.yml
  format: yaml
  label: PepBank Peptides API
  slug: pepbank-io-peptides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepbank-io/openapi/pepbank-io-peptides-api-openapi.yml
- filename: pepbank-io-records-api-openapi.yml
  format: yaml
  label: PepBank Records API
  slug: pepbank-io-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepbank-io/openapi/pepbank-io-records-api-openapi.yml
- filename: pepbank-io-sync-api-openapi.yml
  format: yaml
  label: PepBank Sync API
  slug: pepbank-io-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepbank-io/openapi/pepbank-io-sync-api-openapi.yml
claim_count: 13
description: ''
doc:
  attribution:
    required: true
    text: include the credit "Data from PepBank" with a link to the relevant PepBank page (or to pepbank.io ), link to the CC BY 4.0 license, and say if you changed the data
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: Before a material change takes effect, we will post a notice on the site and email account holders.
  effective_date: 'Last updated: November 4, 2026'
  governing_law:
    jurisdiction: State of Georgia, USA
    text: These Terms are governed by the laws of the State of Georgia, USA, without regard to conflict-of-law rules.
  liability_cap:
    text: Our total liability to you for any claim is limited to the greater of the amount you paid us in the 12 months before the claim or US$100.
  permitted_use:
  - summary: Use PepBank data under CC BY 4.0
    text: You may copy, share and adapt it, including for commercial use, as long as you follow the license.
  - summary: Use via AI apps connected to MCP/API
    text: You can use PepBank through AI apps that connect to our MCP server or API.
  prohibited_use:
  - summary: Scraping pages instead of API
    text: scrape website pages for data instead of using the API or the MCP server
  - summary: Sharing API keys
    text: share your API keys or let others use them
  - summary: Circumventing usage limits
    text: get around usage limits, for example with extra accounts, keys or IP addresses
  - summary: Unlawful use
    text: use the Service for anything unlawful
  rate_or_usage_limits_referenced:
    text: Usage limits apply and are listed on our pricing page and developer page
  redistribution:
    stance: allowed
    text: You may copy, share and adapt it, including for commercial use, as long as you follow the license.
  termination_notice:
    period: null
    text: You may stop using the Service at any time, and you can delete your account and revoke your API keys on your account page.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: PepBank
provenance_date: '2026-11-10'
provider_name: PepBank
provider_slug: pepbank-io
slug: pepbank-io-terms-of-service
source_date: '2026-11-10'
source_filename: pepbank-io-terms-of-service.yml
source_heading: Terms of Service
source_page: https://pepbank.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: PepBank\naid: pepbank-io\nurl: https://pepbank.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: November 4, 2026'\npermitted_use:\n- summary: Use PepBank data under CC BY 4.0\n  text: You may copy, share and adapt it, including for commercial use, as long as you follow the license.\n- summary: Use via AI apps connected to MCP/API\n  text: You can use PepBank through AI apps that connect to our MCP server or API.\nprohibited_use:\n- summary: Scraping pages instead of API\n  text: scrape website pages for data instead of using the API or the MCP server\n- summary: Sharing API keys\n  text:\
  \ share your API keys or let others use them\n- summary: Circumventing usage limits\n  text: get around usage limits, for example with extra accounts, keys or IP addresses\n- summary: Unlawful use\n  text: use the Service for anything unlawful\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: allowed\n  text: You may copy, share and adapt it, including for commercial use, as long as you follow the license.\nattribution:\n  required: true\n  text: include the credit \"Data from PepBank\" with a link to the relevant PepBank page (or to pepbank.io ), link\n    to the CC BY 4.0 license, and say if you changed the data\ngoverning_law:\n  jurisdiction: State of Georgia, USA\n  text: These Terms are governed by the laws of the State of Georgia, USA, without regard to conflict-of-law rules.\nliability_cap:\n  text: Our total liability to you for any claim is limited to the greater of the amount you paid us in the 12 months\n    before the claim or US$100.\n\
  termination_notice:\n  period: null\n  text: You may stop using the Service at any time, and you can delete your account and revoke your API keys on\n    your account page.\nchange_notice:\n  period: null\n  text: Before a material change takes effect, we will post a notice on the site and email account holders.\nrate_or_usage_limits_referenced:\n  text: Usage limits apply and are listed on our pricing page and developer page\n"
source_yaml_url: https://artifacts.apis.io/pepbank-io/terms/pepbank-io-terms-of-service.yml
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
summary_line: 13 quoted statements, read from PepBank's own page on 2026-11-10.
synthetic: false
tags:
- Peptides
- Research
- Database
- Biotechnology
- Free
---
