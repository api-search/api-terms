---
api_specs:
- filename: string-db-annotation-api-openapi.yml
  format: yaml
  label: STRING Annotation API
  slug: string-db-annotation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-annotation-api-openapi.yml
- filename: string-db-enrichment-api-openapi.yml
  format: yaml
  label: STRING Enrichment API
  slug: string-db-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-enrichment-api-openapi.yml
- filename: string-db-homology-api-openapi.yml
  format: yaml
  label: STRING Homology API
  slug: string-db-homology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-homology-api-openapi.yml
- filename: string-db-identifiers-api-openapi.yml
  format: yaml
  label: STRING Identifiers API
  slug: string-db-identifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-identifiers-api-openapi.yml
- filename: string-db-network-api-openapi.yml
  format: yaml
  label: STRING Network API
  slug: string-db-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-network-api-openapi.yml
- filename: string-db-utility-api-openapi.yml
  format: yaml
  label: STRING Utility API
  slug: string-db-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-utility-api-openapi.yml
- filename: string-db-valuesranks-api-openapi.yml
  format: yaml
  label: STRING Valuesranks API
  slug: string-db-valuesranks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-valuesranks-api-openapi.yml
claim_count: 7
description: ''
doc:
  attribution:
    required: true
    text: Please name STRING and its version as the source in the metadata that accompanies the data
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
  - summary: AI applications and training
    text: STRING outputs may be used in AI applications, such as MCP servers, retrieval-augmented generation (RAG), knowledge graphs and agent tools, and for training or evaluating machine learning models.
  - summary: Publication use
    text: No separate permission is needed to publish the STRING outputs listed above.
  prohibited_use:
  - summary: Screen scraping of HTML
    text: Please do not scrape the HTML page content.
  - summary: Overloading via API
    text: Please bear in mind that this mechanism should only be used for limited or occasional database access, in order to avoid overloading the server.
  rate_or_usage_limits_referenced:
    text: Please bear in mind that this mechanism should only be used for limited or occasional database access, in order to avoid overloading the server.
  redistribution:
    stance: conditional
    text: Derived files, such as indexes, may also be redistributed given clear attribution to STRING.
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: STRING
provenance_date: '2026-11-10'
provider_name: STRING
provider_slug: string-db
slug: string-db-terms-of-service
source_date: '2026-11-10'
source_filename: string-db-terms-of-service.yml
source_heading: Terms of Service
source_page: https://string-db.org/cgi/access?footer_active_subpage=licensing
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: STRING\naid: string-db\nurl: https://string-db.org/cgi/access?footer_active_subpage=licensing\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://string-db.org/cgi/access?footer_active_subpage=licensing\n  - https://string-db.org/cgi/info?footer_active_subpage=cookies\neffective_date: null\npermitted_use:\n- summary: AI applications and training\n  text: STRING outputs may be used in AI applications, such as MCP servers, retrieval-augmented generation (RAG),\n    knowledge graphs and agent tools, and for training or evaluating machine learning models.\n- summary: Publication use\n  text: No separate permission\
  \ is needed to publish the STRING outputs listed above.\nprohibited_use:\n- summary: Screen scraping of HTML\n  text: Please do not scrape the HTML page content.\n- summary: Overloading via API\n  text: Please bear in mind that this mechanism should only be used for limited or occasional database access, in\n    order to avoid overloading the server.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: Derived files, such as indexes, may also be redistributed given clear attribution to STRING.\nattribution:\n  required: true\n  text: Please name STRING and its version as the source in the metadata that accompanies the data\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: Please bear in mind that this mechanism should only be used for limited or occasional\
  \ database access, in\n    order to avoid overloading the server.\n"
source_yaml_url: https://artifacts.apis.io/string-db/terms/string-db-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- rate_or_usage_limits_referenced
summary_line: 7 quoted statements, read from STRING's own page on 2026-11-10.
synthetic: false
tags:
- Bioinformatics
- Proteins
- Genomics
- Life Sciences
- Research
- Open Data
---
