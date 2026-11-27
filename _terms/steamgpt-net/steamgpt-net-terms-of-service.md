---
api_specs:
- filename: steamgpt-net-bans-api-openapi.yml
  format: yaml
  label: steamgpt-net Bans API
  slug: steamgpt-net-bans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steamgpt-net/openapi/steamgpt-net-bans-api-openapi.yml
- filename: steamgpt-net-batch-api-openapi.yml
  format: yaml
  label: steamgpt-net Batch API
  slug: steamgpt-net-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steamgpt-net/openapi/steamgpt-net-batch-api-openapi.yml
- filename: steamgpt-net-compare-api-openapi.yml
  format: yaml
  label: steamgpt-net Compare API
  slug: steamgpt-net-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steamgpt-net/openapi/steamgpt-net-compare-api-openapi.yml
- filename: steamgpt-net-converter-api-openapi.yml
  format: yaml
  label: steamgpt-net Converter API
  slug: steamgpt-net-converter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steamgpt-net/openapi/steamgpt-net-converter-api-openapi.yml
- filename: steamgpt-net-faceit-api-openapi.yml
  format: yaml
  label: steamgpt-net Faceit API
  slug: steamgpt-net-faceit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steamgpt-net/openapi/steamgpt-net-faceit-api-openapi.yml
- filename: steamgpt-net-friends-api-openapi.yml
  format: yaml
  label: steamgpt-net Friends API
  slug: steamgpt-net-friends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steamgpt-net/openapi/steamgpt-net-friends-api-openapi.yml
- filename: steamgpt-net-identity-api-openapi.yml
  format: yaml
  label: steamgpt-net Identity API
  slug: steamgpt-net-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steamgpt-net/openapi/steamgpt-net-identity-api-openapi.yml
- filename: steamgpt-net-profile-api-openapi.yml
  format: yaml
  label: steamgpt-net Profile API
  slug: steamgpt-net-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steamgpt-net/openapi/steamgpt-net-profile-api-openapi.yml
- filename: steamgpt-net-ready-api-openapi.yml
  format: yaml
  label: steamgpt-net Ready API
  slug: steamgpt-net-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steamgpt-net/openapi/steamgpt-net-ready-api-openapi.yml
- filename: steamgpt-net-summary-api-openapi.yml
  format: yaml
  label: steamgpt-net Summary API
  slug: steamgpt-net-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steamgpt-net/openapi/steamgpt-net-summary-api-openapi.yml
claim_count: 9
description: ''
doc:
  attribution:
    required: true
    text: 'Attribution when you publish data obtained here: SteamGPT (steamgpt.net).'
  caching:
    max_duration: null
    stance: allowed
    text: Caching responses in your application is fine.
  change_notice:
    period: null
    text: Changes to these terms are published on this page with a new effective date.
  effective_date: Effective 2026-10-31.
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: To the maximum extent permitted by law, SteamGPT is not liable for any damages arising from use of the service or of its data, including decisions made on stale or incorrect data.
  permitted_use:
  - summary: Lawful lookup and analysis of Steam players
    text: 'Use the data only for lawful purposes: looking up, vetting and comparing Steam players, moderation, tournament administration, research and tooling.'
  prohibited_use:
  - summary: Harassment, automated legal decisions, cheating tools
    text: Do not use it to harass, stalk, dox or discriminate against anyone, to make automated decisions with legal effect on a person, to build cheating tools, or in violation of the Steam Subscriber Agreement or the FACEIT terms.
  - summary: Circumventing limits, scraping, reselling
    text: Do not circumvent the limits, scrape the site or resell the service as your own.
  rate_or_usage_limits_referenced:
    text: 'Soft limit: 120 requests per minute per IP address, 600 with the optional free token'
  redistribution:
    stance: conditional
    text: 'Attribution when you publish data obtained here: SteamGPT (steamgpt.net).'
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: steamgpt-net
provenance_date: '2026-11-10'
provider_name: steamgpt-net
provider_slug: steamgpt-net
slug: steamgpt-net-terms-of-service
source_date: '2026-11-10'
source_filename: steamgpt-net-terms-of-service.yml
source_heading: Terms of Service
source_page: https://steamgpt.net/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: steamgpt-net\naid: steamgpt-net\nurl: https://steamgpt.net/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Effective 2026-10-31.\npermitted_use:\n- summary: Lawful lookup and analysis of Steam players\n  text: 'Use the data only for lawful purposes: looking up, vetting and comparing Steam players, moderation, tournament\n    administration, research and tooling.'\nprohibited_use:\n- summary: Harassment, automated legal decisions, cheating tools\n  text: Do not use it to harass, stalk, dox or discriminate against anyone, to make automated decisions with legal\n    effect on a person, to build cheating tools,\
  \ or in violation of the Steam Subscriber Agreement or the FACEIT\n    terms.\n- summary: Circumventing limits, scraping, reselling\n  text: Do not circumvent the limits, scrape the site or resell the service as your own.\ncaching:\n  stance: allowed\n  max_duration: null\n  text: Caching responses in your application is fine.\nredistribution:\n  stance: conditional\n  text: 'Attribution when you publish data obtained here: SteamGPT (steamgpt.net).'\nattribution:\n  required: true\n  text: 'Attribution when you publish data obtained here: SteamGPT (steamgpt.net).'\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: To the maximum extent permitted by law, SteamGPT is not liable for any damages arising from use of the service\n    or of its data, including decisions made on stale or incorrect data.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: Changes to these terms are published on this page with a new effective date.\n\
  rate_or_usage_limits_referenced:\n  text: 'Soft limit: 120 requests per minute per IP address, 600 with the optional free token'\n"
source_yaml_url: https://artifacts.apis.io/steamgpt-net/terms/steamgpt-net-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- liability_cap
- change_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from steamgpt-net's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Gaming
- Steam
---
