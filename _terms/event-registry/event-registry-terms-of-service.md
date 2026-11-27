---
api_specs:
- filename: event-registry-articles-api-openapi.yml
  format: yaml
  label: Event Registry Articles API
  slug: event-registry-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/event-registry/openapi/event-registry-articles-api-openapi.yml
- filename: event-registry-events-api-openapi.yml
  format: yaml
  label: Event Registry Events API
  slug: event-registry-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/event-registry/openapi/event-registry-events-api-openapi.yml
- filename: event-registry-suggest-api-openapi.yml
  format: yaml
  label: Event Registry Suggest API
  slug: event-registry-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/event-registry/openapi/event-registry-suggest-api-openapi.yml
- filename: event-registry-topic-pages-api-openapi.yml
  format: yaml
  label: Event Registry Topic Pages API
  slug: event-registry-topic-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/event-registry/openapi/event-registry-topic-pages-api-openapi.yml
- filename: event-registry-usage-api-openapi.yml
  format: yaml
  label: Event Registry Usage API
  slug: event-registry-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/event-registry/openapi/event-registry-usage-api-openapi.yml
claim_count: 16
description: ''
doc:
  attribution:
    required: false
    text: Attribution to Event Registry is not required.
  caching:
    max_duration: null
    stance: conditional
    text: Store the data you retrieve in your own systems. These Terms set no retention period.
  change_notice:
    period: 30 days’ notice
    text: We reserve the right to change our pricing with 30 days’ notice.
  effective_date: October 7, 2026
  governing_law:
    jurisdiction: Republic of Slovenia
    text: These Terms shall be governed by and construed in accordance with the laws of the Republic of Slovenia
  liability_cap:
    text: Our total cumulative liability for any claim related to these Terms or your use of the Service will not exceed the fees you paid to Event Registry in the six (6) months prior to the event giving rise to the claim.
  permitted_use:
  - summary: Commercial internal and customer-facing use of data
    text: 'Use it commercially inside your own product or service: internal tools, research, analytics, monitoring, and reports or apps for your own customers.'
  - summary: Display headlines and excerpts with link
    text: Show your users headlines, short excerpts, the source name, the publication date, a thumbnail image and a link to the original article (follow fair-use principle).
  - summary: Process with own AI systems
    text: Process the content with your own software and AI/LLM systems, including third-party AI providers acting on your behalf, as long as they don’t keep it to train their models.
  - summary: Store downloaded content
    text: Store what you download in your own systems. We set no retention limit, and you may keep it for internal use after your subscription ends.
  - source: https://github.com/EventRegistry/newsapi-mcp/blob/main/LICENSE
    summary: Use, copy, modify, merge, publish, distribute, sublicense, sell
    text: to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software
  prohibited_use:
  - summary: No redistribution or resale of raw data
    text: 'Redistribute or resell the data itself: raw API responses, bulk datasets or article feeds.'
  - summary: No competing services
    text: Build a service that competes with ours, such as a news API or a media-monitoring platform built on reselling our data.
  - summary: No full-text republishing
    text: Republish full article text or full-size images, unless you have the rights from the publisher.
  - summary: No bypassing limits or multiple accounts
    text: Create multiple accounts to avoid limits Attempt to bypass rate limits, API restrictions, or authentication controls
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: Share, sell, sublicense, or redistribute the data provided by our Service as such, for example as raw API responses, bulk datasets, or article feeds
  termination_notice:
    period: null
    text: 'Event Registry may suspend or terminate your access to the Service at any time, with or without notice, if: You breach these Terms'
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Event Registry
provenance_date: '2026-11-09'
provider_name: Event Registry
provider_slug: event-registry
slug: event-registry-terms-of-service
source_date: '2026-11-09'
source_filename: event-registry-terms-of-service.yml
source_heading: Terms of Service
source_page: https://newsapi.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Event Registry\naid: event-registry\nurl: https://newsapi.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://github.com/EventRegistry/newsapi-mcp/blob/main/LICENSE\n  - https://newsapi.ai/terms\neffective_date: October 7, 2026\npermitted_use:\n- summary: Commercial internal and customer-facing use of data\n  text: 'Use it commercially inside your own product or service: internal tools, research, analytics, monitoring,\n    and reports or apps for your own customers.'\n- summary: Display headlines and excerpts with link\n  text: Show your users headlines, short excerpts, the source name, the publication\
  \ date, a thumbnail image and\n    a link to the original article (follow fair-use principle).\n- summary: Process with own AI systems\n  text: Process the content with your own software and AI/LLM systems, including third-party AI providers acting\n    on your behalf, as long as they don’t keep it to train their models.\n- summary: Store downloaded content\n  text: Store what you download in your own systems. We set no retention limit, and you may keep it for internal\n    use after your subscription ends.\n- summary: Use, copy, modify, merge, publish, distribute, sublicense, sell\n  text: to deal in the Software without restriction, including without limitation the rights to use, copy, modify,\n    merge, publish, distribute, sublicense, and/or sell copies of the Software\n  source: https://github.com/EventRegistry/newsapi-mcp/blob/main/LICENSE\nprohibited_use:\n- summary: No redistribution or resale of raw data\n  text: 'Redistribute or resell the data itself: raw API responses, bulk\
  \ datasets or article feeds.'\n- summary: No competing services\n  text: Build a service that competes with ours, such as a news API or a media-monitoring platform built on reselling\n    our data.\n- summary: No full-text republishing\n  text: Republish full article text or full-size images, unless you have the rights from the publisher.\n- summary: No bypassing limits or multiple accounts\n  text: Create multiple accounts to avoid limits Attempt to bypass rate limits, API restrictions, or authentication\n    controls\ncaching:\n  stance: conditional\n  max_duration: null\n  text: Store the data you retrieve in your own systems. These Terms set no retention period.\nredistribution:\n  stance: prohibited\n  text: Share, sell, sublicense, or redistribute the data provided by our Service as such, for example as raw API\n    responses, bulk datasets, or article feeds\nattribution:\n  required: false\n  text: Attribution to Event Registry is not required.\ngoverning_law:\n  jurisdiction: Republic\
  \ of Slovenia\n  text: These Terms shall be governed by and construed in accordance with the laws of the Republic of Slovenia\nliability_cap:\n  text: Our total cumulative liability for any claim related to these Terms or your use of the Service will not\n    exceed the fees you paid to Event Registry in the six (6) months prior to the event giving rise to the claim.\ntermination_notice:\n  period: null\n  text: 'Event Registry may suspend or terminate your access to the Service at any time, with or without notice,\n    if: You breach these Terms'\nchange_notice:\n  period: 30 days’ notice\n  text: We reserve the right to change our pricing with 30 days’ notice.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/event-registry/terms/event-registry-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
summary_line: 16 quoted statements, read from Event Registry's own page on 2026-11-09.
synthetic: false
tags:
- News
- Media Monitoring
- News Intelligence
- Event Detection
- Named Entity Recognition
- Sentiment Analysis
- Media Analytics
- News API
---
