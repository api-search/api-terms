---
api_specs:
- filename: aifra-ru-analytics-api-openapi.yml
  format: yaml
  label: AIfra Analytics API
  slug: aifra-ru-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifra-ru/openapi/aifra-ru-analytics-api-openapi.yml
- filename: aifra-ru-health-api-openapi.yml
  format: yaml
  label: AIfra Health API
  slug: aifra-ru-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifra-ru/openapi/aifra-ru-health-api-openapi.yml
- filename: aifra-ru-mcp-api-openapi.yml
  format: yaml
  label: AIfra MCP API
  slug: aifra-ru-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifra-ru/openapi/aifra-ru-mcp-api-openapi.yml
- filename: aifra-ru-previews-api-openapi.yml
  format: yaml
  label: AIfra Previews API
  slug: aifra-ru-previews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifra-ru/openapi/aifra-ru-previews-api-openapi.yml
- filename: aifra-ru-ready-api-openapi.yml
  format: yaml
  label: AIfra Ready API
  slug: aifra-ru-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifra-ru/openapi/aifra-ru-ready-api-openapi.yml
- filename: aifra-ru-remote-api-openapi.yml
  format: yaml
  label: AIfra Remote API
  slug: aifra-ru-remote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifra-ru/openapi/aifra-ru-remote-api-openapi.yml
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
    period: null
    text: Новая редакция размещается с новой версией.
  effective_date: 2026-09-23-v3
  governing_law:
    jurisdiction: Russian Federation
    text: Применяется законодательство Российской Федерации.
  liability_cap:
    text: Положения об ограничениях сервиса не исключают ответственность, которую нельзя исключить законом
  permitted_use:
  - summary: Temporary static site preview
    text: AIfra — программный сервис (SaaS) для временного показа готовых статических сайтов.
  - summary: Publish ready static files
    text: Для публикации нужны готовые статические файлы и явное принятие условий
  prohibited_use:
  - summary: Phishing, malware, data-collection forms, third-party rights
    text: Запрещены фишинг, имитация входа или оплаты для обмана, формы сбора данных и паролей, вредоносное ПО, нарушение прав третьих лиц
  - summary: Limit evasion and code execution on server
    text: Запрещены обход лимитов и защитных проверок, эксплуатация уязвимостей и попытки выполнить код на сервере.
  rate_or_usage_limits_referenced:
    text: На один source IP доступны не более 3 активных preview; один ZIP и его распакованное содержимое — до 50 MiB каждый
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
name: AIfra
provenance_date: '2026-11-09'
provider_name: AIfra
provider_slug: aifra-ru
slug: aifra-ru-terms-of-service
source_date: '2026-11-09'
source_filename: aifra-ru-terms-of-service.yml
source_heading: Terms of Service
source_page: https://aifra.ru/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: AIfra\naid: aifra-ru\nurl: https://aifra.ru/legal/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 2026-09-23-v3\npermitted_use:\n- summary: Temporary static site preview\n  text: AIfra — программный сервис (SaaS) для временного показа готовых статических сайтов.\n- summary: Publish ready static files\n  text: Для публикации нужны готовые статические файлы и явное принятие условий\nprohibited_use:\n- summary: Phishing, malware, data-collection forms, third-party rights\n  text: Запрещены фишинг, имитация входа или оплаты для обмана, формы сбора данных и паролей, вредоносное ПО, нарушение\n    прав третьих\
  \ лиц\n- summary: Limit evasion and code execution on server\n  text: Запрещены обход лимитов и защитных проверок, эксплуатация уязвимостей и попытки выполнить код на сервере.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Russian Federation\n  text: Применяется законодательство Российской Федерации.\nliability_cap:\n  text: Положения об ограничениях сервиса не исключают ответственность, которую нельзя исключить законом\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: Новая редакция размещается с новой версией.\nrate_or_usage_limits_referenced:\n  text: На один source IP доступны не более 3 активных preview; один ZIP и его распакованное содержимое — до 50\n    MiB каждый\n"
source_yaml_url: https://artifacts.apis.io/aifra-ru/terms/aifra-ru-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 8 quoted statements, read from AIfra's own page on 2026-11-09.
synthetic: false
tags:
- Software-as-a-Service
- Static-Previews
- Artificial Intelligence
- CLI
- REST
---
