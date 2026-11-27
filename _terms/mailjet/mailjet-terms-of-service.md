---
api_specs:
- filename: mailjet-campaigns-api-openapi.yml
  format: yaml
  label: Mailjet Campaigns API
  slug: mailjet-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailjet/openapi/mailjet-campaigns-api-openapi.yml
- filename: mailjet-contact-lists-api-openapi.yml
  format: yaml
  label: Mailjet Contact Lists API
  slug: mailjet-contact-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailjet/openapi/mailjet-contact-lists-api-openapi.yml
- filename: mailjet-contacts-api-openapi.yml
  format: yaml
  label: Mailjet Contacts API
  slug: mailjet-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailjet/openapi/mailjet-contacts-api-openapi.yml
- filename: mailjet-event-api-openapi.yml
  format: yaml
  label: Mailjet Event API
  slug: mailjet-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailjet/openapi/mailjet-event-api-openapi.yml
- filename: mailjet-send-api-openapi.yml
  format: yaml
  label: Mailjet Send API
  slug: mailjet-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailjet/openapi/mailjet-send-api-openapi.yml
- filename: mailjet-senders-api-openapi.yml
  format: yaml
  label: Mailjet Senders API
  slug: mailjet-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailjet/openapi/mailjet-senders-api-openapi.yml
- filename: mailjet-statistics-api-openapi.yml
  format: yaml
  label: Mailjet Statistics API
  slug: mailjet-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailjet/openapi/mailjet-statistics-api-openapi.yml
- filename: mailjet-templates-api-openapi.yml
  format: yaml
  label: Mailjet Templates API
  slug: mailjet-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailjet/openapi/mailjet-templates-api-openapi.yml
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
    period: thirty (30) days
    text: on thirty (30) days’ advance written notice (for either self-service or contract Customers)
  effective_date: Last revised 01/15/2025.
  governing_law:
    jurisdiction: varies by contracting entity (Texas, France, England and Wales, or Spain)
    text: If the Agreement is entered into with Mailjet SAS or Mailjet GmbH, the Agreement will be governed by and construed in accordance with the laws of France
  liability_cap:
    text: shall not exceed the total amount paid for the Services that are the subject of the claim in the twelve months immediately preceding the event(s) that gave rise to the claim.
  permitted_use:
  - summary: Commercial and professional use
    text: You may use the Services for commercial and professional purposes only
  prohibited_use:
  - summary: Life-critical use
    text: may not use the Services in any situation where failure or fault of the Services or the Customer Configuration could lead to death or serious bodily injury of any person or physical or environmental damage
  - summary: Probing or penetration testing
    text: You may not attempt to probe, scan, penetrate or test the vulnerability of a Sinch Email system or network
  rate_or_usage_limits_referenced:
    text: an individual email message not exceeding the per-message size limit (including attachments) of 25MB or it may be permanently lost
  redistribution:
    stance: prohibited
    text: you may not (i) assign, grant or transfer any interest in the Third Party Software to another individual or entity
  termination_notice:
    period: forty-five (45) days
    text: does not remedy the breach within forty-five (45) days of the non-breaching party’s written notice describing the breach
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Mailjet
provenance_date: '2026-11-10'
provider_name: Mailjet
provider_slug: mailjet
slug: mailjet-terms-of-service
source_date: '2026-11-10'
source_filename: mailjet-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.mailjet.com/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Mailjet\naid: mailjet\nurl: https://www.mailjet.com/legal/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Last revised 01/15/2025.\npermitted_use:\n- summary: Commercial and professional use\n  text: You may use the Services for commercial and professional purposes only\nprohibited_use:\n- summary: Life-critical use\n  text: may not use the Services in any situation where failure or fault of the Services or the Customer Configuration\n    could lead to death or serious bodily injury of any person or physical or environmental damage\n- summary: Probing or penetration testing\n  text: You may not attempt\
  \ to probe, scan, penetrate or test the vulnerability of a Sinch Email system or network\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: you may not (i) assign, grant or transfer any interest in the Third Party Software to another individual\n    or entity\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: varies by contracting entity (Texas, France, England and Wales, or Spain)\n  text: If the Agreement is entered into with Mailjet SAS or Mailjet GmbH, the Agreement will be governed by and\n    construed in accordance with the laws of France\nliability_cap:\n  text: shall not exceed the total amount paid for the Services that are the subject of the claim in the twelve\n    months immediately preceding the event(s) that gave rise to the claim.\ntermination_notice:\n  period: forty-five (45) days\n  text: does not remedy the breach within forty-five (45) days of the non-breaching party’s written\
  \ notice describing\n    the breach\nchange_notice:\n  period: thirty (30) days\n  text: on thirty (30) days’ advance written notice (for either self-service or contract Customers)\nrate_or_usage_limits_referenced:\n  text: an individual email message not exceeding the per-message size limit (including attachments) of 25MB or\n    it may be permanently lost\n"
source_yaml_url: https://artifacts.apis.io/mailjet/terms/mailjet-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from Mailjet's own page on 2026-11-10.
synthetic: false
tags:
- Email
- Email Delivery
- Marketing Email
- SMTP
- Transactional Email
---
