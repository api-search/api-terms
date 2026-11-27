---
api_specs:
- filename: paga-business-api-openapi.yml
  format: yaml
  label: Paga Business API
  slug: paga-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-business-api-openapi.yml
- filename: paga-collect-api-openapi.yml
  format: yaml
  label: Paga Collect API
  slug: paga-collect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-collect-api-openapi.yml
- filename: paga-direct-debit-api-openapi.yml
  format: yaml
  label: Paga Direct Debit API
  slug: paga-direct-debit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-direct-debit-api-openapi.yml
- filename: paga-reference-api-openapi.yml
  format: yaml
  label: Paga Reference API
  slug: paga-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paga/openapi/paga-reference-api-openapi.yml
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
    text: We may at any time amend these terms and conditions by notice published on the Paga website, in at least 2 national newspapers and at Paga field offices.
  governing_law:
    jurisdiction: Nigeria
    text: You acknowledge and agree that these Terms and Conditions are governed by Nigerian law
  liability_cap:
    text: We will not be responsible to you for any direct, indirect, consequential or special damages arising from any act or omission by us or any third party for whom we are responsible, whether arising in contract, delict or statute, if we close or suspend your account in accordance with this Clause 10.
  permitted_use:
  - summary: Sign up and use Paga for payments and transfers
    text: 'Paga is a service offered by Pagatech and designed to allow you to: 2.1.1. Sign up as a customer'
  - summary: Pay or transfer money for personal reasons or goods/services
    text: Pay or transfer money to another party for personal reasons or as payment for physical or virtual goods or services already received or to be received in the future.
  prohibited_use:
  - summary: Fraudulent, negligent or illegal use
    text: if in any way we know or suspect your account is being used fraudulently, negligently or for illegal activities or if we must do so to comply with the law, we may close your account
  - summary: Compromising systems or interfering with services
    text: if we believe that you are in breach of these terms and conditions, are trying to compromise our systems, are unreasonably interfering with any services provided by us
  rate_or_usage_limits_referenced:
    text: To manage your money safely there are daily limits on your account.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: 30 days' notice
    text: Pagatech may close the account after giving 30 days' notice via SMS or email.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Paga
provenance_date: '2026-11-10'
provider_name: Paga
provider_slug: paga
slug: paga-terms-of-service
source_date: '2026-11-10'
source_filename: paga-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.mypaga.com/paga-web/terms.paga
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Paga\naid: paga\nurl: https://www.mypaga.com/paga-web/terms.paga\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Sign up and use Paga for payments and transfers\n  text: 'Paga is a service offered by Pagatech and designed to allow you to: 2.1.1. Sign up as a customer'\n- summary: Pay or transfer money for personal reasons or goods/services\n  text: Pay or transfer money to another party for personal reasons or as payment for physical or virtual goods\n    or services already received or to be received in the future.\nprohibited_use:\n- summary: Fraudulent, negligent or illegal\
  \ use\n  text: if in any way we know or suspect your account is being used fraudulently, negligently or for illegal activities\n    or if we must do so to comply with the law, we may close your account\n- summary: Compromising systems or interfering with services\n  text: if we believe that you are in breach of these terms and conditions, are trying to compromise our systems,\n    are unreasonably interfering with any services provided by us\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Nigeria\n  text: You acknowledge and agree that these Terms and Conditions are governed by Nigerian law\nliability_cap:\n  text: We will not be responsible to you for any direct, indirect, consequential or special damages arising from\n    any act or omission by us or any third party for whom we are responsible, whether arising in contract, delict\n    or\
  \ statute, if we close or suspend your account in accordance with this Clause 10.\ntermination_notice:\n  period: 30 days' notice\n  text: Pagatech may close the account after giving 30 days' notice via SMS or email.\nchange_notice:\n  period: null\n  text: We may at any time amend these terms and conditions by notice published on the Paga website, in at least\n    2 national newspapers and at Paga field offices.\nrate_or_usage_limits_referenced:\n  text: To manage your money safely there are daily limits on your account.\n"
source_yaml_url: https://artifacts.apis.io/paga/terms/paga-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from Paga's own page on 2026-11-10.
synthetic: false
tags:
- Payments
- Mobile Money
- Fintech
- Collection
- Nigeria
---
