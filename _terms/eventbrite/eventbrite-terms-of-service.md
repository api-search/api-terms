---
api_specs:
- filename: eventbrite-attendees-api-openapi.yml
  format: yaml
  label: Eventbrite Attendees API
  slug: eventbrite-attendees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventbrite/openapi/eventbrite-attendees-api-openapi.yml
- filename: eventbrite-categories-api-openapi.yml
  format: yaml
  label: Eventbrite Categories API
  slug: eventbrite-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventbrite/openapi/eventbrite-categories-api-openapi.yml
- filename: eventbrite-events-api-openapi.yml
  format: yaml
  label: Eventbrite Events API
  slug: eventbrite-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventbrite/openapi/eventbrite-events-api-openapi.yml
- filename: eventbrite-orders-api-openapi.yml
  format: yaml
  label: Eventbrite Orders API
  slug: eventbrite-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventbrite/openapi/eventbrite-orders-api-openapi.yml
- filename: eventbrite-organizations-api-openapi.yml
  format: yaml
  label: Eventbrite Organizations API
  slug: eventbrite-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventbrite/openapi/eventbrite-organizations-api-openapi.yml
- filename: eventbrite-ticket-classes-api-openapi.yml
  format: yaml
  label: Eventbrite Ticket Classes API
  slug: eventbrite-ticket-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventbrite/openapi/eventbrite-ticket-classes-api-openapi.yml
- filename: eventbrite-users-api-openapi.yml
  format: yaml
  label: Eventbrite Users API
  slug: eventbrite-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventbrite/openapi/eventbrite-users-api-openapi.yml
- filename: eventbrite-venues-api-openapi.yml
  format: yaml
  label: Eventbrite Venues API
  slug: eventbrite-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventbrite/openapi/eventbrite-venues-api-openapi.yml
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
    text: We may also provide notices of changes to these Terms or other matters by displaying notices or links to notices on the Services.
  effective_date: 'Last updated: August 20, 2025'
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: the Eventbrite Released Parties’ maximum aggregate liability is limited to the following
  permitted_use:
  - summary: Limited license to browse, register and buy tickets
    text: browse the Services and search for, view, register for, or purchase tickets or registrations to an event listed on the Services
  - summary: Limited license for Organizers to create event pages
    text: create event registration, Organizer profile and other webpages to promote, market, manage, track, and collect sales proceeds for an event
  prohibited_use:
  - summary: No commercial use of Site Content
    text: You have no right to use, and you agree not to use, any Site Content for your own commercial purposes.
  - summary: No scraping or automated data extraction
    text: You have no right to, and you agree not to, scrape, crawl, or employ any automated means to extract data from the Sites.
  - summary: No copying, reselling or reverse engineering
    text: You can’t copy, sell, or use our Services in a way that is damaging to Eventbrite.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: rent, lease, resell, distribute, use the Services for other commercial purposes not contemplated or otherwise exploit the Services in any unauthorized manner
  termination_notice:
    period: null
    text: We will use reasonable efforts to provide you with notice of our termination of your access to the Services, if we believe that failure to do so would materially prejudice you.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Eventbrite
provenance_date: '2026-11-09'
provider_name: Eventbrite
provider_slug: eventbrite
slug: eventbrite-terms-of-service
source_date: '2026-11-09'
source_filename: eventbrite-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.eventbrite.com/help/en-us/articles/251210/eventbrite-terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Eventbrite\naid: eventbrite\nurl: https://www.eventbrite.com/help/en-us/articles/251210/eventbrite-terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: 'Last updated: August 20, 2025'\npermitted_use:\n- summary: Limited license to browse, register and buy tickets\n  text: browse the Services and search for, view, register for, or purchase tickets or registrations to an event\n    listed on the Services\n- summary: Limited license for Organizers to create event pages\n  text: create event registration, Organizer profile and other webpages to promote, market, manage, track, and\
  \ collect\n    sales proceeds for an event\nprohibited_use:\n- summary: No commercial use of Site Content\n  text: You have no right to use, and you agree not to use, any Site Content for your own commercial purposes.\n- summary: No scraping or automated data extraction\n  text: You have no right to, and you agree not to, scrape, crawl, or employ any automated means to extract data\n    from the Sites.\n- summary: No copying, reselling or reverse engineering\n  text: You can’t copy, sell, or use our Services in a way that is damaging to Eventbrite.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: rent, lease, resell, distribute, use the Services for other commercial purposes not contemplated or otherwise\n    exploit the Services in any unauthorized manner\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: the Eventbrite Released Parties’ maximum aggregate\
  \ liability is limited to the following\ntermination_notice:\n  period: null\n  text: We will use reasonable efforts to provide you with notice of our termination of your access to the Services,\n    if we believe that failure to do so would materially prejudice you.\nchange_notice:\n  period: null\n  text: We may also provide notices of changes to these Terms or other matters by displaying notices or links to\n    notices on the Services.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/eventbrite/terms/eventbrite-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- liability_cap
- termination_notice
- change_notice
summary_line: 9 quoted statements, read from Eventbrite's own page on 2026-11-09.
synthetic: false
tags:
- Event
- Event Technology
- Ticketing
- Marketplace
---
