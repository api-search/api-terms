---
api_specs:
- filename: citestamp-com-openapi.yml
  format: yaml
  label: CiteStamp Ask API
  slug: citestamp-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citestamp-com/openapi/citestamp-com-openapi.yml
- filename: citestamp-com-openapi.yml
  format: yaml
  label: CiteStamp reference-check API
  slug: citestamp-com-check
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citestamp-com/openapi/citestamp-com-openapi.yml
claim_count: 10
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
    text: When a change matters it appears here with a new date at the top.
  effective_date: 'Last updated: 2026-11-09'
  governing_law:
    jurisdiction: Indiana, USA
    text: This agreement is governed by the laws of the State of Indiana.
  liability_cap:
    text: the most 3Rivers Enterprises LLC can owe you for anything connected to the service is the total of the fees you paid us in the 12 months before the claim.
  permitted_use:
  - summary: Free checker and graph use
    text: The citation-health checker at /check is free.
  - summary: Free keys and Pro tokens for own research
    text: Free keys and Pro tokens are for your own research and the tools you use yourself, AI agents included.
  prohibited_use:
  - summary: Hammering rate-limited endpoints to rebuild graph
    text: Do not hammer the rate-limited endpoints to rebuild the graph.
  - summary: Harassing or defaming researchers
    text: Do not use CiteStamp to harass or defame a researcher.
  rate_or_usage_limits_referenced:
    text: Anonymous requests run at 10 a minute per IP address. A free key, issued by email, raises that to 60 a minute, up to 10,000 a day. A Pro token raises it to 600 a minute.
  redistribution:
    stance: allowed
    text: The signed op-log is dedicated to the public domain under CC0.
  termination_notice:
    period: null
    text: You cancel it yourself in the Stripe billing portal, reachable from your account ; cancelling stops the next renewal.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: CiteStamp
provenance_date: '2026-11-09'
provider_name: CiteStamp
provider_slug: citestamp-com
slug: citestamp-com-terms-of-service
source_date: '2026-11-09'
source_filename: citestamp-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://citestamp.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: CiteStamp\naid: citestamp-com\nurl: https://citestamp.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: 2026-11-09'\npermitted_use:\n- summary: Free checker and graph use\n  text: The citation-health checker at /check is free.\n- summary: Free keys and Pro tokens for own research\n  text: Free keys and Pro tokens are for your own research and the tools you use yourself, AI agents included.\nprohibited_use:\n- summary: Hammering rate-limited endpoints to rebuild graph\n  text: Do not hammer the rate-limited endpoints to rebuild the graph.\n- summary: Harassing or defaming researchers\n\
  \  text: Do not use CiteStamp to harass or defame a researcher.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: allowed\n  text: The signed op-log is dedicated to the public domain under CC0.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Indiana, USA\n  text: This agreement is governed by the laws of the State of Indiana.\nliability_cap:\n  text: the most 3Rivers Enterprises LLC can owe you for anything connected to the service is the total of the fees\n    you paid us in the 12 months before the claim.\ntermination_notice:\n  period: null\n  text: You cancel it yourself in the Stripe billing portal, reachable from your account ; cancelling stops the\n    next renewal.\nchange_notice:\n  period: null\n  text: When a change matters it appears here with a new date at the top.\nrate_or_usage_limits_referenced:\n  text: Anonymous requests run at 10 a minute per IP address. A free key, issued by email, raises that\
  \ to 60 a minute,\n    up to 10,000 a day. A Pro token raises it to 600 a minute.\n"
source_yaml_url: https://artifacts.apis.io/citestamp-com/terms/citestamp-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 10 quoted statements, read from CiteStamp's own page on 2026-11-09.
synthetic: false
tags:
- Citation Graph
- Scholarly Metadata
- Bibliography Checking
- AI Integration
- Publishers
- Research Integrity
- DOI
- Open Data
- MCP
---
