---
api_specs:
- filename: vesselfinder-containers-api-openapi.yml
  format: yaml
  label: VesselFinder Containers API
  slug: vesselfinder-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vesselfinder/openapi/vesselfinder-containers-api-openapi.yml
- filename: vesselfinder-distance-api-openapi.yml
  format: yaml
  label: VesselFinder Distance API
  slug: vesselfinder-distance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vesselfinder/openapi/vesselfinder-distance-api-openapi.yml
- filename: vesselfinder-expected-arrivals-api-openapi.yml
  format: yaml
  label: VesselFinder Expected Arrivals API
  slug: vesselfinder-expected-arrivals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vesselfinder/openapi/vesselfinder-expected-arrivals-api-openapi.yml
- filename: vesselfinder-list-manager-api-openapi.yml
  format: yaml
  label: VesselFinder List Manager API
  slug: vesselfinder-list-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vesselfinder/openapi/vesselfinder-list-manager-api-openapi.yml
- filename: vesselfinder-live-data-api-openapi.yml
  format: yaml
  label: VesselFinder Live Data API
  slug: vesselfinder-live-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vesselfinder/openapi/vesselfinder-live-data-api-openapi.yml
- filename: vesselfinder-master-data-api-openapi.yml
  format: yaml
  label: VesselFinder Master Data API
  slug: vesselfinder-master-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vesselfinder/openapi/vesselfinder-master-data-api-openapi.yml
- filename: vesselfinder-port-calls-api-openapi.yml
  format: yaml
  label: VesselFinder Port Calls API
  slug: vesselfinder-port-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vesselfinder/openapi/vesselfinder-port-calls-api-openapi.yml
- filename: vesselfinder-status-api-openapi.yml
  format: yaml
  label: VesselFinder Status API
  slug: vesselfinder-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vesselfinder/openapi/vesselfinder-status-api-openapi.yml
- filename: vesselfinder-vessels-api-openapi.yml
  format: yaml
  label: VesselFinder Vessels API
  slug: vesselfinder-vessels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vesselfinder/openapi/vesselfinder-vessels-api-openapi.yml
- filename: vesselfinder-vessels-list-api-openapi.yml
  format: yaml
  label: VesselFinder Vessels List API
  slug: vesselfinder-vessels-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vesselfinder/openapi/vesselfinder-vessels-list-api-openapi.yml
claim_count: 15
description: ''
doc:
  attribution:
    required: true
    text: If your plan permits external display of Content (e.g., on your website/app), you must follow the attribution/branding rules in your Order.
  caching:
    max_duration: null
    stance: conditional
    text: mirror, cache beyond agreed retention, or build a substitute dataset for ongoing use outside your plan
  change_notice:
    period: null
    text: If changes materially reduce your rights for an active Paid Services term, we will use commercially reasonable efforts to provide notice
  effective_date: 'Last updated : 15th of January 2026'
  governing_law:
    jurisdiction: Bulgaria
    text: These Terms are governed by the laws of Bulgaria, excluding conflict-of-law rules.
  liability_cap:
    text: null
  permitted_use:
  - summary: Free web access for permitted purpose
    text: Subject to these Terms, VesselFinder grants you a limited, non-exclusive, non-transferable, revocable license to access and use the Service via the web interface for the Permitted Purpose.
  - summary: API use within plan and Permitted Purpose
    text: You may use API/data feed Content solely for the Permitted Purpose and strictly within the plan purchased under your Order.
  - summary: Limited internal copies
    text: You may print or save reasonable excerpts of Content for internal, non-redistributable use consistent with the Permitted Purpose.
  prohibited_use:
  - summary: Automated scraping outside APIs
    text: access or extract Content using automated means (bots, scrapers, crawlers) except through authorized APIs
  - summary: Resale or redistribution to third parties
    text: resell, redistribute, publish, or sublicense Content to any third party
  - summary: Systematic collection or dataset building (web)
    text: You may not systematically collect, archive, or build datasets from the Service.
  - summary: Building a competing service
    text: use Content to build or support a competing vessel-tracking, AIS, maritime intelligence, compliance, or analogous service
  - summary: Circumventing paywalls and limits
    text: circumvent paywalls, authentication, usage metering, rate limits, or technical measures
  rate_or_usage_limits_referenced:
    text: API use is subject to plan-based limits (e.g., calls, throughput, concurrency, endpoints, fields, geographic scope, retention).
  redistribution:
    stance: prohibited
    text: Free Web Access does not grant any right to use the Content for commercial resale, redistribution, or third-party benefit.
  termination_notice:
    period: null
    text: We may suspend or terminate access to the Service immediately if we reasonably believe you breached these Terms
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: VesselFinder
provenance_date: '2026-11-10'
provider_name: VesselFinder
provider_slug: vesselfinder
slug: vesselfinder-terms-of-service
source_date: '2026-11-10'
source_filename: vesselfinder-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.vesselfinder.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: VesselFinder\naid: vesselfinder\nurl: https://www.vesselfinder.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated : 15th of January 2026'\npermitted_use:\n- summary: Free web access for permitted purpose\n  text: Subject to these Terms, VesselFinder grants you a limited, non-exclusive, non-transferable, revocable license\n    to access and use the Service via the web interface for the Permitted Purpose.\n- summary: API use within plan and Permitted Purpose\n  text: You may use API/data feed Content solely for the Permitted Purpose and strictly within the plan purchased\n    under your Order.\n\
  - summary: Limited internal copies\n  text: You may print or save reasonable excerpts of Content for internal, non-redistributable use consistent with\n    the Permitted Purpose.\nprohibited_use:\n- summary: Automated scraping outside APIs\n  text: access or extract Content using automated means (bots, scrapers, crawlers) except through authorized APIs\n- summary: Resale or redistribution to third parties\n  text: resell, redistribute, publish, or sublicense Content to any third party\n- summary: Systematic collection or dataset building (web)\n  text: You may not systematically collect, archive, or build datasets from the Service.\n- summary: Building a competing service\n  text: use Content to build or support a competing vessel-tracking, AIS, maritime intelligence, compliance, or\n    analogous service\n- summary: Circumventing paywalls and limits\n  text: circumvent paywalls, authentication, usage metering, rate limits, or technical measures\ncaching:\n  stance: conditional\n  max_duration:\
  \ null\n  text: mirror, cache beyond agreed retention, or build a substitute dataset for ongoing use outside your plan\nredistribution:\n  stance: prohibited\n  text: Free Web Access does not grant any right to use the Content for commercial resale, redistribution, or third-party\n    benefit.\nattribution:\n  required: true\n  text: If your plan permits external display of Content (e.g., on your website/app), you must follow the attribution/branding\n    rules in your Order.\ngoverning_law:\n  jurisdiction: Bulgaria\n  text: These Terms are governed by the laws of Bulgaria, excluding conflict-of-law rules.\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: We may suspend or terminate access to the Service immediately if we reasonably believe you breached these\n    Terms\nchange_notice:\n  period: null\n  text: If changes materially reduce your rights for an active Paid Services term, we will use commercially reasonable\n    efforts to provide notice\nrate_or_usage_limits_referenced:\n\
  \  text: API use is subject to plan-based limits (e.g., calls, throughput, concurrency, endpoints, fields, geographic\n    scope, retention).\n"
source_yaml_url: https://artifacts.apis.io/vesselfinder/terms/vesselfinder-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- governing_law
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 15 quoted statements, read from VesselFinder's own page on 2026-11-10.
synthetic: false
tags:
- AIS
- Maritime
- Vessel Tracking
- Container Tracking
- Geospatial
- Logistics
- Ports
- Supply Chain
---
