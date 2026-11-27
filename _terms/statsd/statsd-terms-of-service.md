---
api_specs:
- filename: statsd-wire-protocol-asyncapi.yml
  format: yaml
  label: StatsD Wire Protocol
  slug: statsd-wire-protocol
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/statsd/asyncapi/statsd-wire-protocol-asyncapi.yml
- filename: dogstatsd-wire-protocol-asyncapi.yml
  format: yaml
  label: DogStatsD Wire Protocol
  slug: dogstatsd-wire-protocol
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/statsd/asyncapi/dogstatsd-wire-protocol-asyncapi.yml
- filename: statsd-configuration-api-openapi.yml
  format: yaml
  label: StatsD Configuration API
  slug: statsd-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsd/openapi/statsd-configuration-api-openapi.yml
- filename: statsd-counters-api-openapi.yml
  format: yaml
  label: StatsD Counters API
  slug: statsd-counters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsd/openapi/statsd-counters-api-openapi.yml
- filename: statsd-gauges-api-openapi.yml
  format: yaml
  label: StatsD Gauges API
  slug: statsd-gauges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsd/openapi/statsd-gauges-api-openapi.yml
- filename: statsd-health-api-openapi.yml
  format: yaml
  label: StatsD Health API
  slug: statsd-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsd/openapi/statsd-health-api-openapi.yml
- filename: statsd-stats-api-openapi.yml
  format: yaml
  label: StatsD Stats API
  slug: statsd-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsd/openapi/statsd-stats-api-openapi.yml
- filename: statsd-timers-api-openapi.yml
  format: yaml
  label: StatsD Timers API
  slug: statsd-timers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsd/openapi/statsd-timers-api-openapi.yml
claim_count: 4
description: ''
doc:
  attribution:
    required: true
    text: The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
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
    text: IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY
  permitted_use:
  - summary: use, copy, modify, merge, publish, distribute, sell
    text: to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: conditional
    text: subject to the following conditions
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: StatsD
provenance_date: '2026-11-10'
provider_name: StatsD
provider_slug: statsd
slug: statsd-terms-of-service
source_date: '2026-11-10'
source_filename: statsd-terms-of-service.yml
source_heading: Terms of Service
source_page: https://github.com/statsd/statsd/blob/master/LICENSE
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: StatsD\naid: statsd\nurl: https://github.com/statsd/statsd/blob/master/LICENSE\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: use, copy, modify, merge, publish, distribute, sell\n  text: to deal in the Software without restriction, including without limitation the rights to use, copy, modify,\n    merge, publish, distribute, sublicense, and/or sell copies of the Software\nprohibited_use: []\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: subject to the following conditions\nattribution:\n  required: true\n  text:\
  \ The above copyright notice and this permission notice shall be included in all copies or substantial portions\n    of the Software.\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/statsd/terms/statsd-terms-of-service.yml
stated_fields:
- permitted_use
- redistribution
- attribution
- liability_cap
summary_line: 4 quoted statements, read from StatsD's own page on 2026-11-10.
synthetic: false
tags:
- Aggregation
- Daemon
- DogStatsD
- Line Protocol
- Metrics
- Observability
- Open Source
- StatsD
- TCP
- UDP
- Wire Protocol
---
