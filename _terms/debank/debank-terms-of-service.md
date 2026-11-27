---
api_specs:
- filename: debank-account-api-openapi.yml
  format: yaml
  label: DeBank Account API
  slug: debank-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debank/openapi/debank-account-api-openapi.yml
- filename: debank-app-protocol-api-openapi.yml
  format: yaml
  label: DeBank App Protocol API
  slug: debank-app-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debank/openapi/debank-app-protocol-api-openapi.yml
- filename: debank-chain-api-openapi.yml
  format: yaml
  label: DeBank Chain API
  slug: debank-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debank/openapi/debank-chain-api-openapi.yml
- filename: debank-cloud-api-openapi.yml
  format: yaml
  label: DeBank Cloud API
  slug: debank-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debank/openapi/debank-cloud-api-openapi.yml
- filename: debank-official-api-openapi.yml
  format: yaml
  label: DeBank Official API
  slug: debank-official-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debank/openapi/debank-official-api-openapi.yml
- filename: debank-pool-api-openapi.yml
  format: yaml
  label: DeBank Pool API
  slug: debank-pool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debank/openapi/debank-pool-api-openapi.yml
- filename: debank-protocol-api-openapi.yml
  format: yaml
  label: DeBank Protocol API
  slug: debank-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debank/openapi/debank-protocol-api-openapi.yml
- filename: debank-token-api-openapi.yml
  format: yaml
  label: DeBank Token API
  slug: debank-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debank/openapi/debank-token-api-openapi.yml
- filename: debank-user-api-openapi.yml
  format: yaml
  label: DeBank User API
  slug: debank-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debank/openapi/debank-user-api-openapi.yml
- filename: debank-wallet-api-openapi.yml
  format: yaml
  label: DeBank Wallet API
  slug: debank-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debank/openapi/debank-wallet-api-openapi.yml
claim_count: 8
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
    period: seven days
    text: The changes will become effective seven days after posting and Subscriber may terminate the Agreement without penalty upon notice to DeBank Cloud within seven days of the effective date of the revised Terms.
  effective_date: 25-OCT-2022
  governing_law:
    jurisdiction: Singapore
    text: This Agreement will be governed by, interpreted, and enforced in accordance with the laws of Singapore.
  liability_cap:
    text: null
  permitted_use:
  - summary: Subscription use of services
    text: These terms of service (these "terms") govern subscription to and use of DeBank Cloud 's services.
  prohibited_use:
  - summary: Fraudulent or unlawful use
    text: Subscriber shall not use the Services to store, transmit for fraudulent purposes or in violation of applicable laws and governmental regulations;
  - summary: Circumventing usage or capacity limits
    text: Subscriber shall not permit direct or indirect access to or use the Services in a way that circumvents a usage or capacity limit of the Services
  rate_or_usage_limits_referenced:
    text: Subscriber shall not permit direct or indirect access to or use the Services in a way that circumvents a usage or capacity limit of the Services
  redistribution:
    stance: prohibited
    text: Subscriber shall not resell or share your account and data with other entities.
  termination_notice:
    period: two weeks
    text: DeBank Cloud reserves the right to terminate this Agreement at its sole discretion without liability and an Email notice will be sent to the Subscriber at least two weeks in advance before the termination.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: DeBank
provenance_date: '2026-11-09'
provider_name: DeBank
provider_slug: debank
slug: debank-terms-of-service
source_date: '2026-11-09'
source_filename: debank-terms-of-service.yml
source_heading: Terms of Service
source_page: https://docs.cloud.debank.com/en/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: DeBank\naid: debank\nurl: https://docs.cloud.debank.com/en/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 25-OCT-2022\npermitted_use:\n- summary: Subscription use of services\n  text: These terms of service (these \"terms\") govern subscription to and use of DeBank Cloud 's services.\nprohibited_use:\n- summary: Fraudulent or unlawful use\n  text: Subscriber shall not use the Services to store, transmit for fraudulent purposes or in violation of applicable\n    laws and governmental regulations;\n- summary: Circumventing usage or capacity limits\n  text: Subscriber shall not permit direct or\
  \ indirect access to or use the Services in a way that circumvents a\n    usage or capacity limit of the Services\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: Subscriber shall not resell or share your account and data with other entities.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Singapore\n  text: This Agreement will be governed by, interpreted, and enforced in accordance with the laws of Singapore.\nliability_cap:\n  text: null\ntermination_notice:\n  period: two weeks\n  text: DeBank Cloud reserves the right to terminate this Agreement at its sole discretion without liability and\n    an Email notice will be sent to the Subscriber at least two weeks in advance before the termination.\nchange_notice:\n  period: seven days\n  text: The changes will become effective seven days after posting and Subscriber may terminate the Agreement without\n    penalty upon notice to DeBank Cloud\
  \ within seven days of the effective date of the revised Terms.\nrate_or_usage_limits_referenced:\n  text: Subscriber shall not permit direct or indirect access to or use the Services in a way that circumvents a\n    usage or capacity limit of the Services\n"
source_yaml_url: https://artifacts.apis.io/debank/terms/debank-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 8 quoted statements, read from DeBank's own page on 2026-11-09.
synthetic: false
tags:
- Web3
- DeFi
- Blockchain
- Cryptocurrency
- Portfolio Tracking
- On-Chain Data
- Wallets
- Token Data
- NFT
- Ethereum
- OAuth
- Market Data
- Authentication
---
