---
api_specs:
- filename: nhs-digital-booking-api-openapi.yml
  format: yaml
  label: NHS Digital Booking API
  slug: nhs-digital-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-digital/openapi/nhs-digital-booking-api-openapi.yml
- filename: nhs-digital-communication-api-openapi.yml
  format: yaml
  label: NHS Digital Communication API
  slug: nhs-digital-communication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-digital/openapi/nhs-digital-communication-api-openapi.yml
- filename: nhs-digital-message-api-openapi.yml
  format: yaml
  label: NHS Digital Message API
  slug: nhs-digital-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-digital/openapi/nhs-digital-message-api-openapi.yml
- filename: nhs-digital-metadata-api-openapi.yml
  format: yaml
  label: NHS Digital Metadata API
  slug: nhs-digital-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-digital/openapi/nhs-digital-metadata-api-openapi.yml
- filename: nhs-digital-r4-api-openapi.yml
  format: yaml
  label: NHS Digital R4 API
  slug: nhs-digital-r4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-digital/openapi/nhs-digital-r4-api-openapi.yml
- filename: nhs-digital-referral-api-openapi.yml
  format: yaml
  label: NHS Digital Referral API
  slug: nhs-digital-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-digital/openapi/nhs-digital-referral-api-openapi.yml
- filename: nhs-digital-slots-api-openapi.yml
  format: yaml
  label: NHS Digital Slots API
  slug: nhs-digital-slots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-digital/openapi/nhs-digital-slots-api-openapi.yml
- filename: nhs-digital-stu3-api-openapi.yml
  format: yaml
  label: NHS Digital STU3 API
  slug: nhs-digital-stu3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nhs-digital/openapi/nhs-digital-stu3-api-openapi.yml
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
    text: We will inform you via the API Service and request your continued agreement if we make any significant changes to these terms of use.
  governing_law:
    jurisdiction: England
    text: The laws of England apply exclusively to these terms and conditions and to all matters relating to use of the API Service.
  liability_cap:
    text: we will not be responsible for any injury, loss, damage, costs or expenses (whether direct or indirect)
  permitted_use:
  - summary: Free access for registered users
    text: The API Service is free and available to anyone.
  prohibited_use:
  - summary: No data collection from systems
    text: collect any data from our systems or attempt to decipher any transmissions to or from our servers
  - summary: No damaging or overburdening systems
    text: use it in a way that could damage, disable, overburden, impair or compromise our systems or security or interfere with other users
  - summary: No unlawful or malicious use
    text: act fraudulently or maliciously, for example, by hacking into or inserting malicious code, such as viruses or harmful data
  rate_or_usage_limits_referenced:
    text: There is no limit to how many accounts an organisation may have.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: If we terminate (or suspend) your access to the API Service, we will notify you.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: NHS Digital
provenance_date: '2026-11-10'
provider_name: NHS Digital
provider_slug: nhs-digital
slug: nhs-digital-terms-of-service
source_date: '2026-11-10'
source_filename: nhs-digital-terms-of-service.yml
source_heading: Terms of Service
source_page: https://onboarding.prod.api.platform.nhs.uk/PolicyPages/TermsOfUsePolicy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: NHS Digital\naid: nhs-digital\nurl: https://onboarding.prod.api.platform.nhs.uk/PolicyPages/TermsOfUsePolicy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Free access for registered users\n  text: The API Service is free and available to anyone.\nprohibited_use:\n- summary: No data collection from systems\n  text: collect any data from our systems or attempt to decipher any transmissions to or from our servers\n- summary: No damaging or overburdening systems\n  text: use it in a way that could damage, disable, overburden, impair or compromise our systems or security or\n  \
  \  interfere with other users\n- summary: No unlawful or malicious use\n  text: act fraudulently or maliciously, for example, by hacking into or inserting malicious code, such as viruses\n    or harmful data\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: England\n  text: The laws of England apply exclusively to these terms and conditions and to all matters relating to use of\n    the API Service.\nliability_cap:\n  text: we will not be responsible for any injury, loss, damage, costs or expenses (whether direct or indirect)\ntermination_notice:\n  period: null\n  text: If we terminate (or suspend) your access to the API Service, we will notify you.\nchange_notice:\n  period: null\n  text: We will inform you via the API Service and request your continued agreement if we make any significant changes\n    to these terms of use.\nrate_or_usage_limits_referenced:\n\
  \  text: There is no limit to how many accounts an organisation may have.\n"
source_yaml_url: https://artifacts.apis.io/nhs-digital/terms/nhs-digital-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 9 quoted statements, read from NHS Digital's own page on 2026-11-10.
synthetic: false
tags:
- NHS
- Health
- FHIR
- United Kingdom
- Patient Demographics
- Prescriptions
- Referrals
- Clinical Data
- Digital Health
- Government
---
