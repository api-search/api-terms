---
api_specs:
- filename: beliefstate-ai-access-api-openapi.yml
  format: yaml
  label: BeliefState Access API
  slug: beliefstate-ai-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beliefstate-ai/openapi/beliefstate-ai-access-api-openapi.yml
- filename: beliefstate-ai-beliefs-api-openapi.yml
  format: yaml
  label: BeliefState Beliefs API
  slug: beliefstate-ai-beliefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beliefstate-ai/openapi/beliefstate-ai-beliefs-api-openapi.yml
- filename: beliefstate-ai-brief-api-openapi.yml
  format: yaml
  label: BeliefState Brief API
  slug: beliefstate-ai-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beliefstate-ai/openapi/beliefstate-ai-brief-api-openapi.yml
- filename: beliefstate-ai-research-api-openapi.yml
  format: yaml
  label: BeliefState Research API
  slug: beliefstate-ai-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beliefstate-ai/openapi/beliefstate-ai-research-api-openapi.yml
- filename: beliefstate-ai-research-payments-api-openapi.yml
  format: yaml
  label: BeliefState Research payments API
  slug: beliefstate-ai-research-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beliefstate-ai/openapi/beliefstate-ai-research-payments-api-openapi.yml
- filename: beliefstate-ai-sources-api-openapi.yml
  format: yaml
  label: BeliefState Sources API
  slug: beliefstate-ai-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beliefstate-ai/openapi/beliefstate-ai-sources-api-openapi.yml
- filename: beliefstate-ai-tickers-api-openapi.yml
  format: yaml
  label: BeliefState Tickers API
  slug: beliefstate-ai-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beliefstate-ai/openapi/beliefstate-ai-tickers-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: conditional
    text: Cache and retain data only as reasonably needed for the authorized use and any limits shown in the applicable plan or agreement.
  change_notice:
    period: null
    text: Material changes will be communicated through the service or by another reasonable method before taking effect.
  effective_date: '2026-10-16'
  governing_law:
    jurisdiction: Maryland, USA
    text: These Terms and disputes arising from them are governed by the laws of the State of Maryland, without regard to conflict of law rules.
  liability_cap:
    text: Any aggregate liability will not exceed the amount you paid for BeliefState during the 12 months before the event giving rise to the claim.
  permitted_use:
  - summary: Limited right to use service
    text: we grant you a limited, revocable, nonexclusive, nontransferable right to use the service for its intended purpose.
  - summary: Internal use for API and data access
    text: API, MCP, export, and bulk data access is licensed only for your authorized internal use.
  prohibited_use:
  - summary: Market manipulation or unlawful trading
    text: Use outputs to manipulate markets, deceive others, or enable unlawful trading or financial activity.
  - summary: Scraping, probing or misuse
    text: Probe, disrupt, overload, scrape, reverse engineer, or misuse the service except where law expressly permits.
  - summary: Competing dataset or ML training
    text: Use the service or its outputs to reconstruct a database, create a competing or substitute dataset or service, or train, fine tune, or evaluate a machine learning model without written permission.
  rate_or_usage_limits_referenced:
    text: Failed, rejected, rate limited, and duplicate retry requests use zero additional units.
  redistribution:
    stance: prohibited
    text: You may not publish, redistribute, sublicense, sell, expose, or make the data available to another person or service.
  termination_notice:
    period: null
    text: You may stop using BeliefState at any time.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: BeliefState
provenance_date: '2026-11-09'
provider_name: BeliefState
provider_slug: beliefstate-ai
slug: beliefstate-ai-terms-of-service
source_date: '2026-11-09'
source_filename: beliefstate-ai-terms-of-service.yml
source_heading: Terms of Service
source_page: https://beliefstate.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: BeliefState\naid: beliefstate-ai\nurl: https://beliefstate.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: '2026-10-16'\npermitted_use:\n- summary: Limited right to use service\n  text: we grant you a limited, revocable, nonexclusive, nontransferable right to use the service for its intended\n    purpose.\n- summary: Internal use for API and data access\n  text: API, MCP, export, and bulk data access is licensed only for your authorized internal use.\nprohibited_use:\n- summary: Market manipulation or unlawful trading\n  text: Use outputs to manipulate markets, deceive others, or enable unlawful trading\
  \ or financial activity.\n- summary: Scraping, probing or misuse\n  text: Probe, disrupt, overload, scrape, reverse engineer, or misuse the service except where law expressly permits.\n- summary: Competing dataset or ML training\n  text: Use the service or its outputs to reconstruct a database, create a competing or substitute dataset or service,\n    or train, fine tune, or evaluate a machine learning model without written permission.\ncaching:\n  stance: conditional\n  max_duration: null\n  text: Cache and retain data only as reasonably needed for the authorized use and any limits shown in the applicable\n    plan or agreement.\nredistribution:\n  stance: prohibited\n  text: You may not publish, redistribute, sublicense, sell, expose, or make the data available to another person\n    or service.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Maryland, USA\n  text: These Terms and disputes arising from them are governed by the laws of the State of Maryland,\
  \ without regard\n    to conflict of law rules.\nliability_cap:\n  text: Any aggregate liability will not exceed the amount you paid for BeliefState during the 12 months before\n    the event giving rise to the claim.\ntermination_notice:\n  period: null\n  text: You may stop using BeliefState at any time.\nchange_notice:\n  period: null\n  text: Material changes will be communicated through the service or by another reasonable method before taking\n    effect.\nrate_or_usage_limits_referenced:\n  text: Failed, rejected, rate limited, and duplicate retry requests use zero additional units.\n"
source_yaml_url: https://artifacts.apis.io/beliefstate-ai/terms/beliefstate-ai-terms-of-service.yml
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
summary_line: 12 quoted statements, read from BeliefState's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Finance
- Research
- Analytics
- Platform
---
