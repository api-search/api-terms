---
api_specs:
- filename: crimescore-io-geocode-api-openapi.yml
  format: yaml
  label: crimescore-io Geocode API
  slug: crimescore-io-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crimescore-io/openapi/crimescore-io-geocode-api-openapi.yml
- filename: crimescore-io-incidents-api-openapi.yml
  format: yaml
  label: crimescore-io Incidents API
  slug: crimescore-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crimescore-io/openapi/crimescore-io-incidents-api-openapi.yml
- filename: crimescore-io-score-api-openapi.yml
  format: yaml
  label: crimescore-io Score API
  slug: crimescore-io-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crimescore-io/openapi/crimescore-io-score-api-openapi.yml
claim_count: 16
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: conditional
    text: Bulk harvest, scrape, cache, resell, or redistribute recent-incident responses as a standalone incident feed or competing data product.
  change_notice:
    period: 30 days
    text: For material changes, we will notify account holders by email at least 30 days in advance.
  effective_date: 'Last updated: October 2026'
  governing_law:
    jurisdiction: New York
    text: These Terms are governed by the laws of the State of New York, without regard to conflict-of-law principles.
  liability_cap:
    text: our total liability arising out of or related to these Terms or the Service is limited to the amounts paid by Customer to us in the twelve (12) months preceding the event giving rise to liability.
  permitted_use:
  - summary: Intended as one input in location-risk workflows
    text: The Service is intended as one input among many in legitimate location-risk-intelligence workflows (real-estate listing context, insurance underwriting modeling, geographic analytics).
  prohibited_use:
  - summary: Fair-housing and lending individual decisions
    text: Make individual-level decisions in fair-housing-protected contexts (rental approval, mortgage approval, lending decisions).
  - summary: Predictive policing or law-enforcement targeting
    text: Conduct predictive policing or any operational law-enforcement targeting.
  - summary: Adverse action based on address
    text: Take any legally adverse action against a specifically identified person on the basis of their address.
  - summary: Reverse engineering and scraping
    text: Reverse-engineer, decompile, scrape, or attempt to derive the underlying model, training data, or feature engineering of the Service.
  - summary: Reselling raw responses as competing product
    text: Resell, sublicense, or redistribute raw API responses as a competing risk-scoring product.
  - summary: Incident feed or bulk harvesting
    text: Bulk harvest, scrape, cache, resell, or redistribute recent-incident responses as a standalone incident feed or competing data product.
  - summary: Emergency or public-safety use of incident outputs
    text: Use recent-incident outputs for emergency response, law-enforcement dispatch, surveillance of individuals, harassment, stalking, or any operational public-safety decision.
  - summary: Rate limit and key circumvention
    text: Exceed rate limits, share API keys across organizations, or otherwise circumvent quota enforcement.
  rate_or_usage_limits_referenced:
    text: The exact API surface, response shape, and rate limits applicable to your account are described in your dashboard.
  redistribution:
    stance: conditional
    text: You may not redistribute raw responses as a competing safety-scoring or incident-data product, use them to train a competing model, or use recent-incident responses as a bulk export feed.
  termination_notice:
    period: null
    text: You can cancel at any time from the Stripe billing portal.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: crimescore-io
provenance_date: '2026-11-09'
provider_name: crimescore-io
provider_slug: crimescore-io
slug: crimescore-io-terms-of-service
source_date: '2026-11-09'
source_filename: crimescore-io-terms-of-service.yml
source_heading: Terms of Service
source_page: https://crimescore.io/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: crimescore-io\naid: crimescore-io\nurl: https://crimescore.io/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: October 2026'\npermitted_use:\n- summary: Intended as one input in location-risk workflows\n  text: The Service is intended as one input among many in legitimate location-risk-intelligence workflows (real-estate\n    listing context, insurance underwriting modeling, geographic analytics).\nprohibited_use:\n- summary: Fair-housing and lending individual decisions\n  text: Make individual-level decisions in fair-housing-protected contexts (rental approval, mortgage approval,\n\
  \    lending decisions).\n- summary: Predictive policing or law-enforcement targeting\n  text: Conduct predictive policing or any operational law-enforcement targeting.\n- summary: Adverse action based on address\n  text: Take any legally adverse action against a specifically identified person on the basis of their address.\n- summary: Reverse engineering and scraping\n  text: Reverse-engineer, decompile, scrape, or attempt to derive the underlying model, training data, or feature\n    engineering of the Service.\n- summary: Reselling raw responses as competing product\n  text: Resell, sublicense, or redistribute raw API responses as a competing risk-scoring product.\n- summary: Incident feed or bulk harvesting\n  text: Bulk harvest, scrape, cache, resell, or redistribute recent-incident responses as a standalone incident\n    feed or competing data product.\n- summary: Emergency or public-safety use of incident outputs\n  text: Use recent-incident outputs for emergency response, law-enforcement\
  \ dispatch, surveillance of individuals,\n    harassment, stalking, or any operational public-safety decision.\n- summary: Rate limit and key circumvention\n  text: Exceed rate limits, share API keys across organizations, or otherwise circumvent quota enforcement.\ncaching:\n  stance: conditional\n  max_duration: null\n  text: Bulk harvest, scrape, cache, resell, or redistribute recent-incident responses as a standalone incident\n    feed or competing data product.\nredistribution:\n  stance: conditional\n  text: You may not redistribute raw responses as a competing safety-scoring or incident-data product, use them\n    to train a competing model, or use recent-incident responses as a bulk export feed.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: New York\n  text: These Terms are governed by the laws of the State of New York, without regard to conflict-of-law principles.\nliability_cap:\n  text: our total liability arising out of or related to these Terms\
  \ or the Service is limited to the amounts paid\n    by Customer to us in the twelve (12) months preceding the event giving rise to liability.\ntermination_notice:\n  period: null\n  text: You can cancel at any time from the Stripe billing portal.\nchange_notice:\n  period: 30 days\n  text: For material changes, we will notify account holders by email at least 30 days in advance.\nrate_or_usage_limits_referenced:\n  text: The exact API surface, response shape, and rate limits applicable to your account are described in your\n    dashboard.\n"
source_yaml_url: https://artifacts.apis.io/crimescore-io/terms/crimescore-io-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 16 quoted statements, read from crimescore-io's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Safety
- Real Estate
- Data
- Mapping
---
