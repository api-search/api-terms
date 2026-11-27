---
api_specs:
- filename: bithot-news-agent-api-openapi.yml
  format: yaml
  label: BITHOT Agent API
  slug: bithot-news-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithot-news/openapi/bithot-news-agent-api-openapi.yml
- filename: bithot-news-dailies-api-openapi.yml
  format: yaml
  label: BITHOT Dailies API
  slug: bithot-news-dailies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithot-news/openapi/bithot-news-dailies-api-openapi.yml
- filename: bithot-news-hot-topics-api-openapi.yml
  format: yaml
  label: BITHOT Hot Topics API
  slug: bithot-news-hot-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithot-news/openapi/bithot-news-hot-topics-api-openapi.yml
- filename: bithot-news-items-api-openapi.yml
  format: yaml
  label: BITHOT Items API
  slug: bithot-news-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithot-news/openapi/bithot-news-items-api-openapi.yml
- filename: bithot-news-monthlies-api-openapi.yml
  format: yaml
  label: BITHOT Monthlies API
  slug: bithot-news-monthlies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithot-news/openapi/bithot-news-monthlies-api-openapi.yml
- filename: bithot-news-selected-api-openapi.yml
  format: yaml
  label: BITHOT Selected API
  slug: bithot-news-selected-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithot-news/openapi/bithot-news-selected-api-openapi.yml
- filename: bithot-news-stories-api-openapi.yml
  format: yaml
  label: BITHOT Stories API
  slug: bithot-news-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithot-news/openapi/bithot-news-stories-api-openapi.yml
- filename: bithot-news-weeklies-api-openapi.yml
  format: yaml
  label: BITHOT Weeklies API
  slug: bithot-news-weeklies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithot-news/openapi/bithot-news-weeklies-api-openapi.yml
claim_count: 6
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: conditional
    text: 请按响应中的缓存时间轮询
  change_notice:
    period: null
    text: null
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Anonymous use of web, RSS, public API and MCP
    text: 网页、RSS、公开 API 与 MCP 均可匿名使用。
  - summary: Anonymous read-only interfaces
    text: RSS、公开 API 和 MCP 为匿名只读接口。
  prohibited_use:
  - summary: No concurrent retries
    text: 遇到 429 请遵守 Retry-After，不要并发重试。
  rate_or_usage_limits_referenced:
    text: 请按响应中的缓存时间轮询，遇到 429 请遵守 Retry-After，不要并发重试。
  redistribution:
    stance: conditional
    text: 站内只在来源允许时展示全文，其余只展示摘要和原文链接。
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: BITHOT
provenance_date: '2026-11-09'
provider_name: BITHOT
provider_slug: bithot-news
slug: bithot-news-terms-of-service
source_date: '2026-11-09'
source_filename: bithot-news-terms-of-service.yml
source_heading: Terms of Service
source_page: https://bithot.news/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: BITHOT\naid: bithot-news\nurl: https://bithot.news/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Anonymous use of web, RSS, public API and MCP\n  text: 网页、RSS、公开 API 与 MCP 均可匿名使用。\n- summary: Anonymous read-only interfaces\n  text: RSS、公开 API 和 MCP 为匿名只读接口。\nprohibited_use:\n- summary: No concurrent retries\n  text: 遇到 429 请遵守 Retry-After，不要并发重试。\ncaching:\n  stance: conditional\n  max_duration: null\n  text: 请按响应中的缓存时间轮询\nredistribution:\n  stance: conditional\n  text: 站内只在来源允许时展示全文，其余只展示摘要和原文链接。\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction:\
  \ null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: 请按响应中的缓存时间轮询，遇到 429 请遵守 Retry-After，不要并发重试。\n"
source_yaml_url: https://artifacts.apis.io/bithot-news/terms/bithot-news-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- rate_or_usage_limits_referenced
summary_line: 6 quoted statements, read from BITHOT's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Blockchain
- Cryptocurrency
- Web3
- Memecoin
- News
---
