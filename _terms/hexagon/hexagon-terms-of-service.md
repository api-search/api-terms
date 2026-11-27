---
api_specs:
- filename: developerportal
  format: yaml
  label: Hexagon Nexus API
  slug: nexus-api
  spec_type: OpenAPI
  url: https://nexus.hexagon.com/developerportal
- filename: hexagon-eam-ion-api-openapi.yml
  format: yaml
  label: HxGN EAM REST API
  slug: hxgn-eam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hexagon/openapi/hexagon-eam-ion-api-openapi.yml
claim_count: 13
description: ''
doc:
  attribution:
    required: true
    text: the Customer shall give notice that the Hexagon Content is “Copyright 2020 Hexagon” or as adjusted to the then current year or such other notice as Hexagon may instruct
  caching:
    max_duration: null
    stance: prohibited
    text: export, copy or save any Hexagon Content, Hexagon Verified Content and Third Party Content to another system, platform or service.
  change_notice:
    period: 30 days
    text: Hexagon shall notify the Customer of the changes and shall make a new copy of the Terms of Use available to the Customer at least 30 days in advance.
  governing_law:
    jurisdiction: Switzerland
    text: These Terms of Use and the Agreement shall be governed by and construed in accordance with the substantive laws of Switzerland.
  liability_cap:
    text: Hexagon’s and its Subsidiaries’ and Affiliates’ and their employees’ and other auxiliary persons’ liability for any direct damage caused to the Customer and its Users shall be limited to the price of the Customer’s Subscription Plan for one year.
  permitted_use:
  - summary: Customer use of HxDR under subscription
    text: Hexagon grants the Customer the non-exclusive, personal, non-transferable, non-assignable, non-sublicensable, revocable right to use and to permit its Users to use HxDR in the manner and to the extent specified in the Agreement.
  prohibited_use:
  - summary: Distribution or making HxDR available to third parties
    text: distribute, sell, or otherwise make any part of HxDR, including the user interface and any HxDR Content, available to third parties except as permitted by the Agreement.
  - summary: Building competing product
    text: access all or any part of HxDR in order to build a product or service which competes with HxDR.
  - summary: Export of Hexagon content outside HxDR
    text: export, copy or save any Hexagon Content, Hexagon Verified Content and Third Party Content to another system, platform or service.
  - summary: Reverse engineering
    text: reverse engineer or attempt to extract the source code from HxDR or any related software, except to the extent that this is expressly allowed by applicable law.
  rate_or_usage_limits_referenced:
    text: The Customer’s use of HxDR shall conform with the restrictions set forth in the Order Form and the Subscription Plan for the level of subscription purchased by the Customer.
  redistribution:
    stance: prohibited
    text: disclose or otherwise make available to third parties any Hexagon Content, Hexagon Verified Content and Third Party Content or copies thereof for any purpose whatsoever or by any means whatsoever
  termination_notice:
    period: 30 days
    text: Either party may terminate the Agreement by providing a prior notice of termination to the other party at least 30 days prior to the end of the then-current term.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Hexagon
provenance_date: '2026-11-09'
provider_name: Hexagon
provider_slug: hexagon
slug: hexagon-terms-of-service
source_date: '2026-11-09'
source_filename: hexagon-terms-of-service.yml
source_heading: Terms of Service
source_page: https://geocloud.hexagon.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Hexagon\naid: hexagon\nurl: https://geocloud.hexagon.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: null\npermitted_use:\n- summary: Customer use of HxDR under subscription\n  text: Hexagon grants the Customer the non-exclusive, personal, non-transferable, non-assignable, non-sublicensable,\n    revocable right to use and to permit its Users to use HxDR in the manner and to the extent specified in the\n    Agreement.\nprohibited_use:\n- summary: Distribution or making HxDR available to third parties\n  text: distribute, sell, or otherwise make any part of HxDR, including\
  \ the user interface and any HxDR Content,\n    available to third parties except as permitted by the Agreement.\n- summary: Building competing product\n  text: access all or any part of HxDR in order to build a product or service which competes with HxDR.\n- summary: Export of Hexagon content outside HxDR\n  text: export, copy or save any Hexagon Content, Hexagon Verified Content and Third Party Content to another system,\n    platform or service.\n- summary: Reverse engineering\n  text: reverse engineer or attempt to extract the source code from HxDR or any related software, except to the\n    extent that this is expressly allowed by applicable law.\ncaching:\n  stance: prohibited\n  max_duration: null\n  text: export, copy or save any Hexagon Content, Hexagon Verified Content and Third Party Content to another system,\n    platform or service.\nredistribution:\n  stance: prohibited\n  text: disclose or otherwise make available to third parties any Hexagon Content, Hexagon Verified Content\
  \ and\n    Third Party Content or copies thereof for any purpose whatsoever or by any means whatsoever\nattribution:\n  required: true\n  text: the Customer shall give notice that the Hexagon Content is “Copyright 2020 Hexagon” or as adjusted to the\n    then current year or such other notice as Hexagon may instruct\ngoverning_law:\n  jurisdiction: Switzerland\n  text: These Terms of Use and the Agreement shall be governed by and construed in accordance with the substantive\n    laws of Switzerland.\nliability_cap:\n  text: Hexagon’s and its Subsidiaries’ and Affiliates’ and their employees’ and other auxiliary persons’ liability\n    for any direct damage caused to the Customer and its Users shall be limited to the price of the Customer’s Subscription\n    Plan for one year.\ntermination_notice:\n  period: 30 days\n  text: Either party may terminate the Agreement by providing a prior notice of termination to the other party at\n    least 30 days prior to the end of the then-current term.\n\
  change_notice:\n  period: 30 days\n  text: Hexagon shall notify the Customer of the changes and shall make a new copy of the Terms of Use available\n    to the Customer at least 30 days in advance.\nrate_or_usage_limits_referenced:\n  text: The Customer’s use of HxDR shall conform with the restrictions set forth in the Order Form and the Subscription\n    Plan for the level of subscription purchased by the Customer.\n"
source_yaml_url: https://artifacts.apis.io/hexagon/terms/hexagon-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 13 quoted statements, read from Hexagon's own page on 2026-11-09.
synthetic: false
tags:
- Manufacturing
- Metrology
- Quality Inspection
- Digital Factory
- Production Monitoring
- Industrial IoT
- Smart Manufacturing
- Geospatial
---
