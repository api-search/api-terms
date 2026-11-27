---
api_specs:
- filename: barogo-areas-api-openapi.yml
  format: yaml
  label: Barogo Areas API
  slug: barogo-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barogo/openapi/barogo-areas-api-openapi.yml
- filename: barogo-delivery-api-openapi.yml
  format: yaml
  label: Barogo Delivery API
  slug: barogo-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barogo/openapi/barogo-delivery-api-openapi.yml
- filename: barogo-deposits-api-openapi.yml
  format: yaml
  label: Barogo Deposits API
  slug: barogo-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barogo/openapi/barogo-deposits-api-openapi.yml
- filename: barogo-orders-api-openapi.yml
  format: yaml
  label: Barogo Orders API
  slug: barogo-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barogo/openapi/barogo-orders-api-openapi.yml
- filename: barogo-stores-api-openapi.yml
  format: yaml
  label: Barogo Stores API
  slug: barogo-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barogo/openapi/barogo-stores-api-openapi.yml
claim_count: 4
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
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: 이 경우 손해배상한도액은 50만원으로 하되 운송물의 가액에 따라 할증요금을 지급하는 경우의 손해배상한도액은 각 배송가액 구간별 배송물의 최고가액으로 합니다.
  prohibited_use:
  - summary: Hazardous items refused
    text: ⑦ 배송물이 화약류, 인화물질 등 위험한 물건인 경우
  - summary: Illegal items refused
    text: ⑧ 배송물이 밀수품, 군수품, 부정임산물 등 위법한 물건인 경우
  rate_or_usage_limits_referenced:
    text: ⑤ 배송물의 가액이 300만원을 초과하는 경우
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Barogo
provenance_date: '2026-11-09'
provider_name: Barogo
provider_slug: barogo
slug: barogo-terms-of-service
source_date: '2026-11-09'
source_filename: barogo-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.barogo.com/policy/delivery
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Barogo\naid: barogo\nurl: https://www.barogo.com/policy/delivery\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use: []\nprohibited_use:\n- summary: Hazardous items refused\n  text: ⑦ 배송물이 화약류, 인화물질 등 위험한 물건인 경우\n- summary: Illegal items refused\n  text: ⑧ 배송물이 밀수품, 군수품, 부정임산물 등 위법한 물건인 경우\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: 이 경우 손해배상한도액은 50만원으로 하되 운송물의 가액에 따라 할증요금을 지급하는 경우의 손해배상한도액은 각 배송가액\
  \ 구간별 배송물의 최고가액으로 합니다.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: ⑤ 배송물의 가액이 300만원을 초과하는 경우\n"
source_yaml_url: https://artifacts.apis.io/barogo/terms/barogo-terms-of-service.yml
stated_fields:
- prohibited_use
- liability_cap
- rate_or_usage_limits_referenced
summary_line: 4 quoted statements, read from Barogo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Delivery
- Logistics
- Last Mile Delivery
- Food Delivery
- Couriers
- Fulfillment
- Order
- Webhook
- South Korea
- Transportation
- Marketplace
---
