---
api_specs:
- filename: dadata-clean-openapi-generated.yml
  format: yaml
  label: DaData API-методы API
  slug: clean-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dadata/openapi/_ae-authored/dadata-clean-openapi-generated.yml
- filename: dadata-core-openapi-generated.yml
  format: yaml
  label: DaData core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dadata/openapi/_ae-authored/dadata-core-openapi-generated.yml
- filename: dadata-suggest-openapi-generated.yml
  format: yaml
  label: DaData API-методы API
  slug: suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dadata/openapi/_ae-authored/dadata-suggest-openapi-generated.yml
claim_count: 7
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
    text: Исполнитель вправе изменить Оферту. Изменения вступают в силу в момент их публикации на Сайте.
  effective_date: Обновили ее и разместили на Сайте 15 октября 2026 года.
  governing_law:
    jurisdiction: Russian Federation
    text: Взаимодействие Исполнителя и Пользователя регулируется данным документом и законодательством Российской Федерации.
  liability_cap:
    text: null
  permitted_use:
  - summary: Use of services per Tariffs and Offer
    text: Исполнитель оказывает Услуги согласно Тарифам и условиям Оферты.
  - summary: Services provided as is
    text: Исполнитель предоставляет Пользователю возможность пользоваться Услугами «как есть».
  prohibited_use:
  - summary: Using Podskazki for automated processing
    text: Использовать сервис «Подсказки» для автоматической обработки адресов, ФИО и email.
  - summary: Multiple registrations to bypass limits
    text: Многократно регистрироваться на Сайте для обхода ограничений Сайта на количество обработанных записей или количество запросов к Услугам.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: Оферта заключается на неопределенный срок и может быть расторгнута по инициативе любой из сторон в любое время.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: DaData
provenance_date: '2026-11-09'
provider_name: DaData
provider_slug: dadata
slug: dadata-terms-of-service
source_date: '2026-11-09'
source_filename: dadata-terms-of-service.yml
source_heading: Terms of Service
source_page: https://dadata.ru/offer/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: DaData\naid: dadata\nurl: https://dadata.ru/offer/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Обновили ее и разместили на Сайте 15 октября 2026 года.\npermitted_use:\n- summary: Use of services per Tariffs and Offer\n  text: Исполнитель оказывает Услуги согласно Тарифам и условиям Оферты.\n- summary: Services provided as is\n  text: Исполнитель предоставляет Пользователю возможность пользоваться Услугами «как есть».\nprohibited_use:\n- summary: Using Podskazki for automated processing\n  text: Использовать сервис «Подсказки» для автоматической обработки адресов, ФИО и email.\n- summary: Multiple registrations\
  \ to bypass limits\n  text: Многократно регистрироваться на Сайте для обхода ограничений Сайта на количество обработанных записей или\n    количество запросов к Услугам.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Russian Federation\n  text: Взаимодействие Исполнителя и Пользователя регулируется данным документом и законодательством Российской\n    Федерации.\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: Оферта заключается на неопределенный срок и может быть расторгнута по инициативе любой из сторон в любое\n    время.\nchange_notice:\n  period: null\n  text: Исполнитель вправе изменить Оферту. Изменения вступают в силу в момент их публикации на Сайте.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/dadata/terms/dadata-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- termination_notice
- change_notice
summary_line: 7 quoted statements, read from DaData's own page on 2026-11-09.
synthetic: false
tags:
- Data
- Russian
- Data Enrichment
- Address Standardization
---
