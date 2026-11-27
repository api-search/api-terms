---
api_specs:
- filename: marubox-account-api-openapi.yml
  format: yaml
  label: Business Box Account API
  slug: marubox-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marubox/openapi/marubox-account-api-openapi.yml
- filename: marubox-bookings-api-openapi.yml
  format: yaml
  label: Business Box Bookings API
  slug: marubox-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marubox/openapi/marubox-bookings-api-openapi.yml
- filename: marubox-event-types-api-openapi.yml
  format: yaml
  label: Business Box Event types API
  slug: marubox-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marubox/openapi/marubox-event-types-api-openapi.yml
- filename: marubox-invites-api-openapi.yml
  format: yaml
  label: Business Box Invites API
  slug: marubox-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marubox/openapi/marubox-invites-api-openapi.yml
- filename: marubox-webhooks-api-openapi.yml
  format: yaml
  label: Business Box Webhooks API
  slug: marubox-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marubox/openapi/marubox-webhooks-api-openapi.yml
claim_count: 8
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
    text: We will change the date at the top and, where a change materially affects account holders, tell them by email beforehand.
  effective_date: September 21, 2026
  governing_law:
    jurisdiction: Japan
    text: These terms are governed by the laws of Japan, and the courts of Japan have exclusive jurisdiction, without affecting any right you have as a consumer to bring proceedings where you live.
  liability_cap:
    text: our total liability for any claim connected to the service is limited to the fees you paid us in the twelve months before it arose, and we are not liable for lost profits, lost bookings, lost data or indirect loss.
  permitted_use:
  - summary: Use of booking page and calendar sync for own appointments
    text: Business Box lets you publish a booking page, keep it in step with your Google or Microsoft calendar, take payment for appointments, and manage the bookings that result.
  prohibited_use:
  - summary: Unlawful use, unsolicited bulk email, misleading content, circumventing limits, probing or disrupting
    text: Do not use the service to break the law, to send unsolicited bulk email, to publish content you have no right to publish or that is misleading about who you are, to work around its limits, to probe or disrupt it, or to gather other people's calendar or personal data for any purpose other than running your own bookings.
  - summary: API key security
    text: keep it secret, do not put it in a browser, a mobile app or a public repository
  rate_or_usage_limits_referenced:
    text: we may apply rate limits, refuse a webhook address that points inside a private network, and suspend a key that is being used to damage the service.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: You may stop using the service and delete your account at any time from the Settings page.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Business Box
provenance_date: '2026-11-10'
provider_name: Business Box
provider_slug: marubox
slug: marubox-terms-of-service
source_date: '2026-11-10'
source_filename: marubox-terms-of-service.yml
source_heading: Terms of Service
source_page: https://marubox.jp/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Business Box\naid: marubox\nurl: https://marubox.jp/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: September 21, 2026\npermitted_use:\n- summary: Use of booking page and calendar sync for own appointments\n  text: Business Box lets you publish a booking page, keep it in step with your Google or Microsoft calendar, take\n    payment for appointments, and manage the bookings that result.\nprohibited_use:\n- summary: Unlawful use, unsolicited bulk email, misleading content, circumventing limits, probing or disrupting\n  text: Do not use the service to break the law, to send unsolicited bulk email, to publish\
  \ content you have no\n    right to publish or that is misleading about who you are, to work around its limits, to probe or disrupt it,\n    or to gather other people's calendar or personal data for any purpose other than running your own bookings.\n- summary: API key security\n  text: keep it secret, do not put it in a browser, a mobile app or a public repository\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Japan\n  text: These terms are governed by the laws of Japan, and the courts of Japan have exclusive jurisdiction, without\n    affecting any right you have as a consumer to bring proceedings where you live.\nliability_cap:\n  text: our total liability for any claim connected to the service is limited to the fees you paid us in the twelve\n    months before it arose, and we are not liable for lost profits, lost bookings, lost data or\
  \ indirect loss.\ntermination_notice:\n  period: null\n  text: You may stop using the service and delete your account at any time from the Settings page.\nchange_notice:\n  period: null\n  text: We will change the date at the top and, where a change materially affects account holders, tell them by\n    email beforehand.\nrate_or_usage_limits_referenced:\n  text: we may apply rate limits, refuse a webhook address that points inside a private network, and suspend a key\n    that is being used to damage the service.\n"
source_yaml_url: https://artifacts.apis.io/marubox/terms/marubox-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 8 quoted statements, read from Business Box's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Booking
- Payments
- Calendar
- Japan
---
