---
api_specs:
- filename: findlocal-events-api-openapi.yml
  format: yaml
  label: FindLocal Events API
  slug: findlocal-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findlocal/openapi/findlocal-events-api-openapi.yml
- filename: findlocal-venues-api-openapi.yml
  format: yaml
  label: FindLocal Venues API
  slug: findlocal-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findlocal/openapi/findlocal-venues-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: true
    text: Wherever data obtained with a Free-plan key is shown to end users, display a visible text link reading "Event data by FindLocal" (or equivalent wording) pointing to https://findlocal.community . Paid plans are exempt from this requirement.
  caching:
    max_duration: 24 hours
    stance: allowed
    text: You may cache responses for up to 24 hours.
  change_notice:
    period: 30 days
    text: We may change plan prices, quotas or limits with at least 30 days' notice by email to account holders.
  effective_date: 'Last updated: November 4, 2026'
  governing_law:
    jurisdiction: Massachusetts, United States
    text: These Terms are governed by the laws of the Commonwealth of Massachusetts and the United States, without regard to conflict-of-law provisions.
  liability_cap:
    text: To the fullest extent permitted by law, EH Solutions LLC is not liable for any loss or damage resulting from your use of the Service or from inaccurate, incomplete or outdated event information, including travel costs or missed events.
  permitted_use:
  - summary: Display, filter and combine data in own products
    text: You may display, filter and combine the data in your own apps, sites and agents.
  prohibited_use:
  - summary: Redistributing or reselling the dataset
    text: You may not resell, sublicense or redistribute the dataset, or a substantial part of it, as a dataset, nor mirror it to build a competing event database.
  - summary: Unauthorized scraping or bots
    text: Use automated means (bots, scrapers, crawlers) to collect data from the Service beyond what our robots.txt permits, without our written permission.
  - summary: Misrepresenting Find Local data
    text: Misrepresent Find Local, or present our data as your own or as an official venue listing.
  rate_or_usage_limits_referenced:
    text: All of an account's keys share its plan's monthly quota and per-minute limit; creating more keys does not add quota.
  redistribution:
    stance: prohibited
    text: You may not resell, sublicense or redistribute the dataset, or a substantial part of it, as a dataset, nor mirror it to build a competing event database.
  termination_notice:
    period: null
    text: You may cancel at any time; the plan stays active until the end of the period you have paid for and is not renewed.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: FindLocal
provenance_date: '2026-11-09'
provider_name: FindLocal
provider_slug: findlocal
slug: findlocal-terms-of-service
source_date: '2026-11-09'
source_filename: findlocal-terms-of-service.yml
source_heading: Terms of Service
source_page: https://findlocal.community/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: FindLocal\naid: findlocal\nurl: https://findlocal.community/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: November 4, 2026'\npermitted_use:\n- summary: Display, filter and combine data in own products\n  text: You may display, filter and combine the data in your own apps, sites and agents.\nprohibited_use:\n- summary: Redistributing or reselling the dataset\n  text: You may not resell, sublicense or redistribute the dataset, or a substantial part of it, as a dataset, nor\n    mirror it to build a competing event database.\n- summary: Unauthorized scraping or bots\n  text: Use automated\
  \ means (bots, scrapers, crawlers) to collect data from the Service beyond what our robots.txt\n    permits, without our written permission.\n- summary: Misrepresenting Find Local data\n  text: Misrepresent Find Local, or present our data as your own or as an official venue listing.\ncaching:\n  stance: allowed\n  max_duration: 24 hours\n  text: You may cache responses for up to 24 hours.\nredistribution:\n  stance: prohibited\n  text: You may not resell, sublicense or redistribute the dataset, or a substantial part of it, as a dataset, nor\n    mirror it to build a competing event database.\nattribution:\n  required: true\n  text: Wherever data obtained with a Free-plan key is shown to end users, display a visible text link reading \"Event\n    data by FindLocal\" (or equivalent wording) pointing to https://findlocal.community . Paid plans are exempt from\n    this requirement.\ngoverning_law:\n  jurisdiction: Massachusetts, United States\n  text: These Terms are governed by the laws\
  \ of the Commonwealth of Massachusetts and the United States, without\n    regard to conflict-of-law provisions.\nliability_cap:\n  text: To the fullest extent permitted by law, EH Solutions LLC is not liable for any loss or damage resulting\n    from your use of the Service or from inaccurate, incomplete or outdated event information, including travel\n    costs or missed events.\ntermination_notice:\n  period: null\n  text: You may cancel at any time; the plan stays active until the end of the period you have paid for and is not\n    renewed.\nchange_notice:\n  period: 30 days\n  text: We may change plan prices, quotas or limits with at least 30 days' notice by email to account holders.\nrate_or_usage_limits_referenced:\n  text: All of an account's keys share its plan's monthly quota and per-minute limit; creating more keys does not\n    add quota.\n"
source_yaml_url: https://artifacts.apis.io/findlocal/terms/findlocal-terms-of-service.yml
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
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from FindLocal's own page on 2026-11-09.
synthetic: false
tags:
- Event
- Hyperlocal
- Community
- Data
- Open Data
---
