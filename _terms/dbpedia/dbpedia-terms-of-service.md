---
claim_count: 2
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
  - summary: Query DBpedia via SPARQL endpoint
    text: You can query the DBpedia data set online via a SPARQL endpoint (described on this page) and as Linked Data .
  rate_or_usage_limits_referenced:
    text: 'A Fair Use Policy is in place in order to provide a stable and responsive endpoint for the community. The number of connections-per-second you can make is limited, as are result set sizes and query times, conforming to the following settings: ResultSetMaxRows = 10000 MaxQueryExecutionTime = 120 (seconds) MaxQueryCostEstimationTime = 1500 (seconds) Connection limit = 50 (parallel connections per IP address) maximum request rate = 100 (requests per second per IP address, with an initial burst of 120 requests )'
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
name: DBpedia
provenance_date: '2026-11-09'
provider_name: DBpedia
provider_slug: dbpedia
slug: dbpedia-terms-of-service
source_date: '2026-11-09'
source_filename: dbpedia-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.dbpedia.org/resources/sparql/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: DBpedia\naid: dbpedia\nurl: https://www.dbpedia.org/resources/sparql/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Query DBpedia via SPARQL endpoint\n  text: You can query the DBpedia data set online via a SPARQL endpoint (described on this page) and as Linked Data\n    .\nprohibited_use: []\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text:\
  \ null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: 'A Fair Use Policy is in place in order to provide a stable and responsive endpoint for the community. The\n    number of connections-per-second you can make is limited, as are result set sizes and query times, conforming\n    to the following settings: ResultSetMaxRows = 10000 MaxQueryExecutionTime = 120 (seconds) MaxQueryCostEstimationTime\n    = 1500 (seconds) Connection limit = 50 (parallel connections per IP address) maximum request rate = 100 (requests\n    per second per IP address, with an initial burst of 120 requests )'\n"
source_yaml_url: https://artifacts.apis.io/dbpedia/terms/dbpedia-terms-of-service.yml
stated_fields:
- permitted_use
- rate_or_usage_limits_referenced
summary_line: 2 quoted statements, read from DBpedia's own page on 2026-11-09.
synthetic: false
tags:
- Linked Data
- Knowledge Graph
- SPARQL
- Semantic Web
- Wikipedia
- Open Data
- Entity Linking
- RDF
- Ontology
---
