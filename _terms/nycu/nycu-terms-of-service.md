---
api_specs:
- filename: nycu-profile-api-openapi.yml
  format: yaml
  label: National Yang Ming Chiao Tung University Profile API
  slug: nycu-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nycu/openapi/nycu-profile-api-openapi.yml
- filename: nycu-oauth-api-openapi.yml
  format: yaml
  label: National Yang Ming Chiao Tung University O Auth API
  slug: nycu-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nycu/openapi/nycu-oauth-api-openapi.yml
claim_count: 9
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
    text: 本校得依實際需要修訂本條款，修訂後將公告於本服務網站。
  effective_date: 2025 年 10 月 28 日
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: 本校盡力維持服務穩定，但不保證不間斷或無錯誤。 因維護、網路故障或不可抗力因素造成之中斷，本校不負賠償責任。
  permitted_use:
  - summary: Authorized campus systems use OAuth 2.0 service
    text: 本服務僅限經本校資訊技術服務中心核准之系統或單位使用，不得轉供他人或轉售。
  - summary: General developers may request profile scope
    text: 一般開發者僅可申請 profile 範圍，用於取得使用者基本身分資訊（學號、電子郵件）。
  prohibited_use:
  - summary: No transfer of credentials to third parties
    text: OAuth 憑證（client ID/secret）僅限登記單位使用，不得轉交第三方。
  - summary: Apps must not collect unauthorized data fields
    text: 應用系統不得： 蒐集未經授權的資料欄位。
  - summary: No bypassing authorization flow
    text: 不得以任何方式試圖繞過授權流程或存取未經授權之資料。
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: 本服務僅限經本校資訊技術服務中心核准之系統或單位使用，不得轉供他人或轉售。
  termination_notice:
    period: null
    text: 本校保留撤銷、暫停或終止使用資格之權利，特別是在發現安全疑慮或違規使用情況時。
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: National Yang Ming Chiao Tung University
provenance_date: '2026-11-10'
provider_name: National Yang Ming Chiao Tung University
provider_slug: nycu
slug: nycu-terms-of-service
source_date: '2026-11-10'
source_filename: nycu-terms-of-service.yml
source_heading: Terms of Service
source_page: https://id.nycu.edu.tw/policy/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: National Yang Ming Chiao Tung University\naid: nycu\nurl: https://id.nycu.edu.tw/policy/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 2025 年 10 月 28 日\npermitted_use:\n- summary: Authorized campus systems use OAuth 2.0 service\n  text: 本服務僅限經本校資訊技術服務中心核准之系統或單位使用，不得轉供他人或轉售。\n- summary: General developers may request profile scope\n  text: 一般開發者僅可申請 profile 範圍，用於取得使用者基本身分資訊（學號、電子郵件）。\nprohibited_use:\n- summary: No transfer of credentials to third parties\n  text: OAuth 憑證（client ID/secret）僅限登記單位使用，不得轉交第三方。\n- summary: Apps must not collect unauthorized data fields\n  text: 應用系統不得： 蒐集未經授權的資料欄位。\n- summary:\
  \ No bypassing authorization flow\n  text: 不得以任何方式試圖繞過授權流程或存取未經授權之資料。\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: 本服務僅限經本校資訊技術服務中心核准之系統或單位使用，不得轉供他人或轉售。\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: 本校盡力維持服務穩定，但不保證不間斷或無錯誤。 因維護、網路故障或不可抗力因素造成之中斷，本校不負賠償責任。\ntermination_notice:\n  period: null\n  text: 本校保留撤銷、暫停或終止使用資格之權利，特別是在發現安全疑慮或違規使用情況時。\nchange_notice:\n  period: null\n  text: 本校得依實際需要修訂本條款，修訂後將公告於本服務網站。\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/nycu/terms/nycu-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- liability_cap
- termination_notice
- change_notice
summary_line: 9 quoted statements, read from National Yang Ming Chiao Tung University's own page on 2026-11-10.
synthetic: false
tags:
- Education
- Higher Education
- University
- Taiwan
- Identity
- OAuth
- Authentication
- SSO
- Research Data
- Institutional Repository
- Library
- Metadata
- OAI-PMH
- Identity Federation
---
