---
api_specs:
- filename: ctlogs-io-certs-api-openapi.yml
  format: yaml
  label: CTlogs.io Certs API
  slug: ctlogs-io-certs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctlogs-io/openapi/ctlogs-io-certs-api-openapi.yml
- filename: ctlogs-io-me-api-openapi.yml
  format: yaml
  label: CTlogs.io Me API
  slug: ctlogs-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctlogs-io/openapi/ctlogs-io-me-api-openapi.yml
- filename: ctlogs-io-search-api-openapi.yml
  format: yaml
  label: CTlogs.io Search API
  slug: ctlogs-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctlogs-io/openapi/ctlogs-io-search-api-openapi.yml
- filename: ctlogs-io-stats-api-openapi.yml
  format: yaml
  label: CTlogs.io Stats API
  slug: ctlogs-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctlogs-io/openapi/ctlogs-io-stats-api-openapi.yml
- filename: ctlogs-io-subdomains-api-openapi.yml
  format: yaml
  label: CTlogs.io Subdomains API
  slug: ctlogs-io-subdomains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctlogs-io/openapi/ctlogs-io-subdomains-api-openapi.yml
claim_count: 13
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
    period: 30 days
    text: Material changes are announced by email to the address on your account at least 30 days before they take effect.
  effective_date: 'Last updated: September 2026'
  governing_law:
    jurisdiction: Germany
    text: German law applies, excluding the UN Convention on Contracts for the International Sale of Goods.
  liability_cap:
    text: We are liable without limitation for damage caused intentionally or by gross negligence, and for injury to life, body or health. For slight negligence we are liable only for breach of a material contractual obligation, and only up to the damage typically foreseeable at the time of contracting.
  permitted_use:
  - summary: Security research, incident response, domain monitoring, brand protection
    text: 'You may use the service for: security research and incident response; monitoring the certificates issued for domains you own or are authorised to protect, including detecting mis-issued or unauthorised certificates; brand protection: finding look-alike and impersonating hostnames.'
  - summary: Retrieved records owned by user
    text: Records you retrieve are yours to keep and to use for these purposes.
  prohibited_use:
  - summary: No profiling or lead generation on natural persons
    text: use the service or its output to identify, locate, profile, market to or generate leads on natural persons, or to enrich data about them
  - summary: No circumventing quotas or authentication
    text: attempt to circumvent quotas, rate limits or authentication
  - summary: No bulk resale or redistribution
    text: resell, redistribute or republish bulk extracts of the service output
  - summary: No building competing products
    text: use the service or its output to build, train or operate a product or service that competes with ctlogs.io, such as a certificate or hostname search, monitoring or data feed offering
  - summary: No facilitating unlawful activity
    text: use the service to facilitate unlawful activity against the domains it surfaces
  rate_or_usage_limits_referenced:
    text: Your plan includes hourly request quotas per query category, a per-second rate limit, and a limit on how many requests may be in flight at the same time.
  redistribution:
    stance: prohibited
    text: resell, redistribute or republish bulk extracts of the service output
  termination_notice:
    period: null
    text: An account used in breach of these rules may be suspended, restricted or deleted without any prior warning, together with its data.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: CTlogs.io
provenance_date: '2026-11-09'
provider_name: CTlogs.io
provider_slug: ctlogs-io
slug: ctlogs-io-terms-of-service
source_date: '2026-11-09'
source_filename: ctlogs-io-terms-of-service.yml
source_heading: Terms of Service
source_page: https://ctlogs.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: CTlogs.io\naid: ctlogs-io\nurl: https://ctlogs.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: September 2026'\npermitted_use:\n- summary: Security research, incident response, domain monitoring, brand protection\n  text: 'You may use the service for: security research and incident response; monitoring the certificates issued\n    for domains you own or are authorised to protect, including detecting mis-issued or unauthorised certificates;\n    brand protection: finding look-alike and impersonating hostnames.'\n- summary: Retrieved records owned by user\n  text: Records you retrieve are\
  \ yours to keep and to use for these purposes.\nprohibited_use:\n- summary: No profiling or lead generation on natural persons\n  text: use the service or its output to identify, locate, profile, market to or generate leads on natural persons,\n    or to enrich data about them\n- summary: No circumventing quotas or authentication\n  text: attempt to circumvent quotas, rate limits or authentication\n- summary: No bulk resale or redistribution\n  text: resell, redistribute or republish bulk extracts of the service output\n- summary: No building competing products\n  text: use the service or its output to build, train or operate a product or service that competes with ctlogs.io,\n    such as a certificate or hostname search, monitoring or data feed offering\n- summary: No facilitating unlawful activity\n  text: use the service to facilitate unlawful activity against the domains it surfaces\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n\
  \  text: resell, redistribute or republish bulk extracts of the service output\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Germany\n  text: German law applies, excluding the UN Convention on Contracts for the International Sale of Goods.\nliability_cap:\n  text: We are liable without limitation for damage caused intentionally or by gross negligence, and for injury\n    to life, body or health. For slight negligence we are liable only for breach of a material contractual obligation,\n    and only up to the damage typically foreseeable at the time of contracting.\ntermination_notice:\n  period: null\n  text: An account used in breach of these rules may be suspended, restricted or deleted without any prior warning,\n    together with its data.\nchange_notice:\n  period: 30 days\n  text: Material changes are announced by email to the address on your account at least 30 days before they take\n    effect.\nrate_or_usage_limits_referenced:\n  text: Your plan\
  \ includes hourly request quotas per query category, a per-second rate limit, and a limit on how\n    many requests may be in flight at the same time.\n"
source_yaml_url: https://artifacts.apis.io/ctlogs-io/terms/ctlogs-io-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 13 quoted statements, read from CTlogs.io's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Certificate Transparency
- TLS Certificates
- SSL
- Security
- PKI
- Domains
- MCP
---
