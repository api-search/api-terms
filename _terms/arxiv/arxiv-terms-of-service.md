---
api_specs:
- filename: arxiv-oai-pmh-api-openapi.yml
  format: yaml
  label: arXiv OAI-PMH API
  slug: arxiv-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arxiv/openapi/arxiv-oai-pmh-api-openapi.yml
- filename: arxiv-query-api-openapi.yml
  format: yaml
  label: arXiv Query API
  slug: arxiv-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arxiv/openapi/arxiv-query-api-openapi.yml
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
    text: null
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: null
  permitted_use:
  - summary: Use and share descriptive metadata
    text: Retrieve, store, transform, and share descriptive metadata about arXiv e-prints.
  - summary: Personal or research use of e-print content
    text: Retrieve, store, and use the content of arXiv e-prints for your own personal use, or for research purposes.
  prohibited_use:
  - summary: Serving e-prints from own servers
    text: Store and serve arXiv e-prints (PDFs, source files, or other content) from your servers, unless you have the permission of the copyright holder or are permitted to do so by the license with which the e-print was submitted.
  - summary: Implying arXiv endorsement
    text: Represent your project as endorsed or supported by arXiv.org without our permission.
  - summary: Circumventing rate limits
    text: Attempt to circumvent rate limits.
  - summary: Using others' credentials
    text: Use someone else’s credentials to access arXiv APIs.
  rate_or_usage_limits_referenced:
    text: When using the legacy APIs (including OAI-PMH, RSS, and the arXiv API), make no more than one request every three seconds, and limit requests to a single connection at a time.
  redistribution:
    stance: conditional
    text: The redistribution of e-prints requires permission from the copyright holder, which may be the author(s) or publisher.
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: arXiv
provenance_date: '2026-11-09'
provider_name: arXiv
provider_slug: arxiv
slug: arxiv-terms-of-service
source_date: '2026-11-09'
source_filename: arxiv-terms-of-service.yml
source_heading: Terms of Service
source_page: https://info.arxiv.org/help/api/tou.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: arXiv\naid: arxiv\nurl: https://info.arxiv.org/help/api/tou.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Use and share descriptive metadata\n  text: Retrieve, store, transform, and share descriptive metadata about arXiv e-prints.\n- summary: Personal or research use of e-print content\n  text: Retrieve, store, and use the content of arXiv e-prints for your own personal use, or for research purposes.\nprohibited_use:\n- summary: Serving e-prints from own servers\n  text: Store and serve arXiv e-prints (PDFs, source files, or other content) from your servers, unless you\
  \ have\n    the permission of the copyright holder or are permitted to do so by the license with which the e-print was submitted.\n- summary: Implying arXiv endorsement\n  text: Represent your project as endorsed or supported by arXiv.org without our permission.\n- summary: Circumventing rate limits\n  text: Attempt to circumvent rate limits.\n- summary: Using others' credentials\n  text: Use someone else’s credentials to access arXiv APIs.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: The redistribution of e-prints requires permission from the copyright holder, which may be the author(s)\n    or publisher.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: When using the legacy APIs (including OAI-PMH, RSS,\
  \ and the arXiv API), make no more than one request every\n    three seconds, and limit requests to a single connection at a time.\n"
source_yaml_url: https://artifacts.apis.io/arxiv/terms/arxiv-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- rate_or_usage_limits_referenced
summary_line: 8 quoted statements, read from arXiv's own page on 2026-11-09.
synthetic: false
tags:
- Scholarly Publishing
- Preprints
- Open Access
- Research
- Open Source
- Public APIs
- Research Data
- OAI-PMH
- Research Repository
- Science
---
