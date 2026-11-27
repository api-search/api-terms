---
api_specs:
- filename: dnsdoctor-dev-domains-api-openapi.yml
  format: yaml
  label: DNS Doctor Domains API
  slug: dnsdoctor-dev-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnsdoctor-dev/openapi/dnsdoctor-dev-domains-api-openapi.yml
- filename: dnsdoctor-dev-monitoring-api-openapi.yml
  format: yaml
  label: DNS Doctor Monitoring API
  slug: dnsdoctor-dev-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnsdoctor-dev/openapi/dnsdoctor-dev-monitoring-api-openapi.yml
- filename: dnsdoctor-dev-scan-api-openapi.yml
  format: yaml
  label: DNS Doctor Scan API
  slug: dnsdoctor-dev-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnsdoctor-dev/openapi/dnsdoctor-dev-scan-api-openapi.yml
- filename: dnsdoctor-dev-tools-api-openapi.yml
  format: yaml
  label: DNS Doctor Tools API
  slug: dnsdoctor-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnsdoctor-dev/openapi/dnsdoctor-dev-tools-api-openapi.yml
- filename: dnsdoctor-dev-watch-api-openapi.yml
  format: yaml
  label: DNS Doctor Watch API
  slug: dnsdoctor-dev-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnsdoctor-dev/openapi/dnsdoctor-dev-watch-api-openapi.yml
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
    text: We may update these terms; the “last updated” date above tracks changes.
  effective_date: Last updated Nov 9, 2026
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: We aren't liable for indirect or consequential losses from using it.
  permitted_use:
  - summary: Scan owned or authorised domains
    text: Scan domains you own or are authorised to check.
  - summary: Free scanning without an account
    text: Anyone can scan a domain for free, with no account.
  - summary: Paid agent API burst lane
    text: 'Beyond the free rate limit, our public API offers agents a paid burst lane over the x402 protocol: $0.01 per call, settled in USDC on base directly between your wallet and ours.'
  prohibited_use:
  - summary: No attacks, overload or probing
    text: Don't use the service to attack, overload, or probe infrastructure you don't control, and don't attempt to defeat the rate limits.
  - summary: No secrets in watched URLs
    text: A watched URL must not carry a secret.
  rate_or_usage_limits_referenced:
    text: We rate-limit scans per IP to keep the service free for everyone.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: You can cancel any time from your billing portal; access continues to the end of the paid period.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: DNS Doctor
provenance_date: '2026-11-09'
provider_name: DNS Doctor
provider_slug: dnsdoctor-dev
slug: dnsdoctor-dev-terms-of-service
source_date: '2026-11-09'
source_filename: dnsdoctor-dev-terms-of-service.yml
source_heading: Terms of Service
source_page: https://dnsdoctor.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: DNS Doctor\naid: dnsdoctor-dev\nurl: https://dnsdoctor.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Last updated Nov 9, 2026\npermitted_use:\n- summary: Scan owned or authorised domains\n  text: Scan domains you own or are authorised to check.\n- summary: Free scanning without an account\n  text: Anyone can scan a domain for free, with no account.\n- summary: Paid agent API burst lane\n  text: 'Beyond the free rate limit, our public API offers agents a paid burst lane over the x402 protocol: $0.01\n    per call, settled in USDC on base directly between your wallet and ours.'\nprohibited_use:\n-\
  \ summary: No attacks, overload or probing\n  text: Don't use the service to attack, overload, or probe infrastructure you don't control, and don't attempt\n    to defeat the rate limits.\n- summary: No secrets in watched URLs\n  text: A watched URL must not carry a secret.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: We aren't liable for indirect or consequential losses from using it.\ntermination_notice:\n  period: null\n  text: You can cancel any time from your billing portal; access continues to the end of the paid period.\nchange_notice:\n  period: null\n  text: We may update these terms; the “last updated” date above tracks changes.\nrate_or_usage_limits_referenced:\n  text: We rate-limit scans per IP to keep the service free for everyone.\n"
source_yaml_url: https://artifacts.apis.io/dnsdoctor-dev/terms/dnsdoctor-dev-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from DNS Doctor's own page on 2026-11-09.
synthetic: false
tags:
- DNS
- DNS Tools
- Email Authentication
- Web Application
---
