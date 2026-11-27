---
api_specs:
- filename: egrul-org-openapi-generated.yml
  format: yaml
  label: egrul-org API
  slug: egrul-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egrul-org/openapi/_ae-authored/egrul-org-openapi-generated.yml
claim_count: 12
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
    text: Оператор вправе изменять настоящие Условия в одностороннем порядке. Актуальная редакция всегда доступна по адресу egrul.org/terms/ .
  effective_date: Действуют с 30.09.2026.
  governing_law:
    jurisdiction: Russian Federation
    text: К настоящим Условиям применяется законодательство Российской Федерации.
  liability_cap:
    text: Ответственность Оператора перед пользователем по любым основаниям ограничивается суммой, уплаченной пользователем за подписку за последние 3 месяца.
  permitted_use:
  - summary: Access to registry data via site, API and MCP
    text: Сервис предоставляет доступ к сведениям из ЕГРЮЛ, ЕГРИП, бухгалтерской отчётности, а также иным открытым государственным реестрам и данным
  - summary: Free daily limit plus paid subscription
    text: Часть данных доступна бесплатно в рамках дневного лимита запросов, часть — по платной подписке.
  prohibited_use:
  - summary: Exceeding or circumventing request limits
    text: не превышать установленные тарифом лимиты запросов и не предпринимать попыток их обойти
  - summary: Automated scraping bypassing API/auth
    text: не использовать автоматизированный сбор данных с обходом ограничений API и авторизации
  - summary: Misattributing data source
    text: не выдавать данные, полученные через Сервис, за собственные оригинальные сведения, если это вводит третьих лиц в заблуждение относительно источника
  - summary: Unlawful use
    text: не использовать Сервис для действий, нарушающих законодательство Российской Федерации
  rate_or_usage_limits_referenced:
    text: Часть данных доступна бесплатно в рамках дневного лимита запросов, часть — по платной подписке.
  redistribution:
    stance: conditional
    text: не выдавать данные, полученные через Сервис, за собственные оригинальные сведения, если это вводит третьих лиц в заблуждение относительно источника
  termination_notice:
    period: null
    text: Оператор вправе приостановить или прекратить доступ пользователя к Сервису при нарушении настоящих Условий, превышении лимитов способом, создающим избыточную нагрузку на инфраструктуру, либо при подозрении на мошеннические действия, без предварительного уведомления.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: egrul-org
provenance_date: '2026-11-09'
provider_name: egrul-org
provider_slug: egrul-org
slug: egrul-org-terms-of-service
source_date: '2026-11-09'
source_filename: egrul-org-terms-of-service.yml
source_heading: Terms of Service
source_page: https://egrul.org/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: egrul-org\naid: egrul-org\nurl: https://egrul.org/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Действуют с 30.09.2026.\npermitted_use:\n- summary: Access to registry data via site, API and MCP\n  text: Сервис предоставляет доступ к сведениям из ЕГРЮЛ, ЕГРИП, бухгалтерской отчётности, а также иным открытым\n    государственным реестрам и данным\n- summary: Free daily limit plus paid subscription\n  text: Часть данных доступна бесплатно в рамках дневного лимита запросов, часть — по платной подписке.\nprohibited_use:\n- summary: Exceeding or circumventing request limits\n  text: не превышать установленные\
  \ тарифом лимиты запросов и не предпринимать попыток их обойти\n- summary: Automated scraping bypassing API/auth\n  text: не использовать автоматизированный сбор данных с обходом ограничений API и авторизации\n- summary: Misattributing data source\n  text: не выдавать данные, полученные через Сервис, за собственные оригинальные сведения, если это вводит третьих\n    лиц в заблуждение относительно источника\n- summary: Unlawful use\n  text: не использовать Сервис для действий, нарушающих законодательство Российской Федерации\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: не выдавать данные, полученные через Сервис, за собственные оригинальные сведения, если это вводит третьих\n    лиц в заблуждение относительно источника\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Russian Federation\n  text: К настоящим Условиям применяется законодательство Российской Федерации.\nliability_cap:\n  text:\
  \ Ответственность Оператора перед пользователем по любым основаниям ограничивается суммой, уплаченной пользователем\n    за подписку за последние 3 месяца.\ntermination_notice:\n  period: null\n  text: Оператор вправе приостановить или прекратить доступ пользователя к Сервису при нарушении настоящих Условий,\n    превышении лимитов способом, создающим избыточную нагрузку на инфраструктуру, либо при подозрении на мошеннические\n    действия, без предварительного уведомления.\nchange_notice:\n  period: null\n  text: Оператор вправе изменять настоящие Условия в одностороннем порядке. Актуальная редакция всегда доступна\n    по адресу egrul.org/terms/ .\nrate_or_usage_limits_referenced:\n  text: Часть данных доступна бесплатно в рамках дневного лимита запросов, часть — по платной подписке.\n"
source_yaml_url: https://artifacts.apis.io/egrul-org/terms/egrul-org-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from egrul-org's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- Government
- Data
- Russia
---
