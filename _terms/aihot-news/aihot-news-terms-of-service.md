---
api_specs:
- filename: aihot-news-agent-api-openapi.yml
  format: yaml
  label: AIHOT Agent API
  slug: aihot-news-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aihot-news/openapi/aihot-news-agent-api-openapi.yml
- filename: aihot-news-dailies-api-openapi.yml
  format: yaml
  label: AIHOT Dailies API
  slug: aihot-news-dailies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aihot-news/openapi/aihot-news-dailies-api-openapi.yml
- filename: aihot-news-hot-topics-api-openapi.yml
  format: yaml
  label: AIHOT Hot Topics API
  slug: aihot-news-hot-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aihot-news/openapi/aihot-news-hot-topics-api-openapi.yml
- filename: aihot-news-items-api-openapi.yml
  format: yaml
  label: AIHOT Items API
  slug: aihot-news-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aihot-news/openapi/aihot-news-items-api-openapi.yml
- filename: aihot-news-monthlies-api-openapi.yml
  format: yaml
  label: AIHOT Monthlies API
  slug: aihot-news-monthlies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aihot-news/openapi/aihot-news-monthlies-api-openapi.yml
- filename: aihot-news-selected-api-openapi.yml
  format: yaml
  label: AIHOT Selected API
  slug: aihot-news-selected-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aihot-news/openapi/aihot-news-selected-api-openapi.yml
- filename: aihot-news-stories-api-openapi.yml
  format: yaml
  label: AIHOT Stories API
  slug: aihot-news-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aihot-news/openapi/aihot-news-stories-api-openapi.yml
- filename: aihot-news-weeklies-api-openapi.yml
  format: yaml
  label: AIHOT Weeklies API
  slug: aihot-news-weeklies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aihot-news/openapi/aihot-news-weeklies-api-openapi.yml
claim_count: 11
description: ''
doc:
  attribution:
    required: false
    text: 公开规则允许的个人非商业、公益非商业和组织内部使用，不强制界面署名；保留机器响应中已有的来源和 canonical 信息。
  caching:
    max_duration: null
    stance: conditional
    text: 为了实现允许的用途，可以进行必要的缓存和同步。
  change_notice:
    period: null
    text: 如果因为法律、服务能力、第三方权利或安全风险需要调整规则，我们会在本页更新版本和生效信息。
  effective_date: 生效日期 2026-09-30
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: 因免费公开服务的中断、延迟、数据错误、第三方内容、兼容变化或使用方自己的判断产生的损失，原则上由使用方自行承担
  permitted_use:
  - summary: personal, public-good and internal organisational use free of charge
    text: 个人为学习、研究、阅读、收藏、提醒、私人分析，或制作不收费、不带广告和赞助、不面向客户交付的小工具、Agent 与非商业自动化而使用。
  - summary: internal organisational use without authorisation
    text: 企业、机关、学校或其他组织仅供本组织成员内部研究、内部情报、内部知识库或内部决策使用，且不向客户、公众或关联方提供产品、报告、接口或服务。
  prohibited_use:
  - summary: circumventing technical protections
    text: 不得绕过或协助绕过限流、缓存、安全措施、来源授权门禁、访问控制或其他技术保护措施。
  - summary: removing source or attribution information
    text: 不得删除、隐藏或伪造响应中的来源、canonical、署名、权利或规则信息，也不得暗示获得 AIHOT 官方背书、合作或独家授权。
  - summary: evading limits via identity rotation or proxies
    text: 也请不要通过拆分请求、轮换身份、伪造 User-Agent、代理池、多账户或多域名等方式规避限制
  rate_or_usage_limits_referenced:
    text: 请遵守公开的限流、缓存、条件请求、重试和安全要求
  redistribution:
    stance: conditional
    text: 向第三方提供或转售 AIHOT 数据、API、RSS、MCP、Webhook、SDK、代理接口、批量导出、检索服务或其他机器可读能力。
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: AIHOT
provenance_date: '2026-11-09'
provider_name: AIHOT
provider_slug: aihot-news
slug: aihot-news-terms-of-service
source_date: '2026-11-09'
source_filename: aihot-news-terms-of-service.yml
source_heading: Terms of Service
source_page: https://aihot.news/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: AIHOT\naid: aihot-news\nurl: https://aihot.news/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 生效日期 2026-09-30\npermitted_use:\n- summary: personal, public-good and internal organisational use free of charge\n  text: 个人为学习、研究、阅读、收藏、提醒、私人分析，或制作不收费、不带广告和赞助、不面向客户交付的小工具、Agent 与非商业自动化而使用。\n- summary: internal organisational use without authorisation\n  text: 企业、机关、学校或其他组织仅供本组织成员内部研究、内部情报、内部知识库或内部决策使用，且不向客户、公众或关联方提供产品、报告、接口或服务。\nprohibited_use:\n- summary: circumventing technical protections\n  text: 不得绕过或协助绕过限流、缓存、安全措施、来源授权门禁、访问控制或其他技术保护措施。\n- summary: removing source or attribution information\n  text: 不得删除、隐藏或伪造响应中的来源、canonical、署名、权利或规则信息，也不得暗示获得\
  \ AIHOT 官方背书、合作或独家授权。\n- summary: evading limits via identity rotation or proxies\n  text: 也请不要通过拆分请求、轮换身份、伪造 User-Agent、代理池、多账户或多域名等方式规避限制\ncaching:\n  stance: conditional\n  max_duration: null\n  text: 为了实现允许的用途，可以进行必要的缓存和同步。\nredistribution:\n  stance: conditional\n  text: 向第三方提供或转售 AIHOT 数据、API、RSS、MCP、Webhook、SDK、代理接口、批量导出、检索服务或其他机器可读能力。\nattribution:\n  required: false\n  text: 公开规则允许的个人非商业、公益非商业和组织内部使用，不强制界面署名；保留机器响应中已有的来源和 canonical 信息。\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: 因免费公开服务的中断、延迟、数据错误、第三方内容、兼容变化或使用方自己的判断产生的损失，原则上由使用方自行承担\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: 如果因为法律、服务能力、第三方权利或安全风险需要调整规则，我们会在本页更新版本和生效信息。\nrate_or_usage_limits_referenced:\n  text: 请遵守公开的限流、缓存、条件请求、重试和安全要求\n"
source_yaml_url: https://artifacts.apis.io/aihot-news/terms/aihot-news-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from AIHOT's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
