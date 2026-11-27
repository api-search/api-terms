---
api_specs:
- filename: fred-categories-api-openapi.yml
  format: yaml
  label: FRED Categories API
  slug: fred-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-categories-api-openapi.yml
- filename: fred-observations-api-openapi.yml
  format: yaml
  label: FRED Observations API
  slug: fred-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-observations-api-openapi.yml
- filename: fred-regional-data-api-openapi.yml
  format: yaml
  label: FRED Regional Data API
  slug: fred-regional-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-regional-data-api-openapi.yml
- filename: fred-releases-api-openapi.yml
  format: yaml
  label: FRED Releases API
  slug: fred-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-releases-api-openapi.yml
- filename: fred-series-api-openapi.yml
  format: yaml
  label: FRED Series API
  slug: fred-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-series-api-openapi.yml
- filename: fred-series-data-api-openapi.yml
  format: yaml
  label: FRED Series Data API
  slug: fred-series-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-series-data-api-openapi.yml
- filename: fred-series-group-api-openapi.yml
  format: yaml
  label: FRED Series Group API
  slug: fred-series-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-series-group-api-openapi.yml
- filename: fred-shapes-api-openapi.yml
  format: yaml
  label: FRED Shapes API
  slug: fred-shapes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-shapes-api-openapi.yml
- filename: fred-sources-api-openapi.yml
  format: yaml
  label: FRED Sources API
  slug: fred-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-sources-api-openapi.yml
- filename: fred-tags-api-openapi.yml
  format: yaml
  label: FRED Tags API
  slug: fred-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-tags-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: true
    text: You must include proper attribution with the use of any FRED® Content.
  caching:
    max_duration: null
    stance: prohibited
    text: Store, cache, or archive any portion of the FRED® Services or FRED® Content
  change_notice:
    period: null
    text: The Bank reserves the right to update, modify or change the Terms of Use from time to time without notice.
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: The Federal Reserve Bank of St. Louis makes no warranties with respect to the data and you agree the Bank shall not be liable to you in connection with your use of the data.
  permitted_use:
  - summary: Personal, non-commercial, educational use
    text: you are free to use FRED for your own non-commercial, educational, and personal uses.
  - summary: Personal FRED graphs/maps use
    text: Include FRED graphs and maps in a private presentation
  prohibited_use:
  - summary: No data mining or scraping
    text: Don’t do any data mining, scraping or extraction of FRED data.
  - summary: No AI development or training
    text: Use the FRED® Services or FRED® Content in connection with the development or training of any software program or system or machine learning, including, but not limited to, large language models, deep learning, generative artificial intelligence
  - summary: No passing off or replicating the service
    text: Take all the data on FRED or related services and claim it is a unique product or service or otherwise provide the essential experience of the FRED website, data, or service.
  rate_or_usage_limits_referenced:
    text: the Bank may impose or adjust the limit on the amount of bandwidth you may use or the number of transactions you may send or receive through the FRED® API
  redistribution:
    stance: conditional
    text: FRED® Content may not be modified, duplicated, copied, distributed, framed, reproduced, rebranded, republished, uploaded, downloaded, scraped, displayed, posted
  termination_notice:
    period: null
    text: The licenses will terminate automatically without notice from the Bank if you fail to comply with any term of the licenses.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: FRED
provenance_date: '2026-11-09'
provider_name: FRED
provider_slug: fred
slug: fred-terms-of-service
source_date: '2026-11-09'
source_filename: fred-terms-of-service.yml
source_heading: Terms of Service
source_page: https://fred.stlouisfed.org/legal/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: FRED\naid: fred\nurl: https://fred.stlouisfed.org/legal/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: null\npermitted_use:\n- summary: Personal, non-commercial, educational use\n  text: you are free to use FRED for your own non-commercial, educational, and personal uses.\n- summary: Personal FRED graphs/maps use\n  text: Include FRED graphs and maps in a private presentation\nprohibited_use:\n- summary: No data mining or scraping\n  text: Don’t do any data mining, scraping or extraction of FRED data.\n- summary: No AI development or training\n  text: Use the FRED® Services or FRED® Content\
  \ in connection with the development or training of any software program\n    or system or machine learning, including, but not limited to, large language models, deep learning, generative\n    artificial intelligence\n- summary: No passing off or replicating the service\n  text: Take all the data on FRED or related services and claim it is a unique product or service or otherwise provide\n    the essential experience of the FRED website, data, or service.\ncaching:\n  stance: prohibited\n  max_duration: null\n  text: Store, cache, or archive any portion of the FRED® Services or FRED® Content\nredistribution:\n  stance: conditional\n  text: FRED® Content may not be modified, duplicated, copied, distributed, framed, reproduced, rebranded, republished,\n    uploaded, downloaded, scraped, displayed, posted\nattribution:\n  required: true\n  text: You must include proper attribution with the use of any FRED® Content.\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text:\
  \ The Federal Reserve Bank of St. Louis makes no warranties with respect to the data and you agree the Bank\n    shall not be liable to you in connection with your use of the data.\ntermination_notice:\n  period: null\n  text: The licenses will terminate automatically without notice from the Bank if you fail to comply with any term\n    of the licenses.\nchange_notice:\n  period: null\n  text: The Bank reserves the right to update, modify or change the Terms of Use from time to time without notice.\nrate_or_usage_limits_referenced:\n  text: the Bank may impose or adjust the limit on the amount of bandwidth you may use or the number of transactions\n    you may send or receive through the FRED® API\n"
source_yaml_url: https://artifacts.apis.io/fred/terms/fred-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from FRED's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Government
- Economic Data
- Federal Reserve
- Time Series
- Open Data
- Public APIs
- Government Data
---
