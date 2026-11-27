---
api_specs:
- filename: sendhq-account-and-billing-api-openapi.yml
  format: yaml
  label: SendHQ Account and billing API
  slug: sendhq-account-and-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhq/openapi/sendhq-account-and-billing-api-openapi.yml
- filename: sendhq-deliverability-api-openapi.yml
  format: yaml
  label: SendHQ Deliverability API
  slug: sendhq-deliverability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhq/openapi/sendhq-deliverability-api-openapi.yml
- filename: sendhq-domains-api-openapi.yml
  format: yaml
  label: SendHQ Domains API
  slug: sendhq-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhq/openapi/sendhq-domains-api-openapi.yml
- filename: sendhq-drafts-and-attachments-api-openapi.yml
  format: yaml
  label: SendHQ Drafts and attachments API
  slug: sendhq-drafts-and-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhq/openapi/sendhq-drafts-and-attachments-api-openapi.yml
- filename: sendhq-emails-and-threads-api-openapi.yml
  format: yaml
  label: SendHQ Emails and threads API
  slug: sendhq-emails-and-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhq/openapi/sendhq-emails-and-threads-api-openapi.yml
- filename: sendhq-hosted-templates-api-openapi.yml
  format: yaml
  label: SendHQ Hosted templates API
  slug: sendhq-hosted-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhq/openapi/sendhq-hosted-templates-api-openapi.yml
- filename: sendhq-inbound-email-api-openapi.yml
  format: yaml
  label: SendHQ Inbound email API
  slug: sendhq-inbound-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendhq/openapi/sendhq-inbound-email-api-openapi.yml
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
    text: Material changes will be communicated through the Service or by email.
  effective_date: '2026'
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: our aggregate liability arising out of the Service is limited to the amounts you paid us in the twelve (12) months preceding the claim.
  permitted_use:
  - summary: Use of platform and API for transactional email
    text: SendHQ provides a platform and API for sending and receiving transactional email, managing sending domains, and monitoring deliverability.
  prohibited_use:
  - summary: Spam and unsolicited bulk email
    text: Send spam, unsolicited bulk email, or email that violates applicable anti-spam laws (including CAN-SPAM and GDPR where relevant).
  - summary: Fraudulent or deceptive email
    text: Send email that is fraudulent, deceptive, or that misrepresents its sender.
  - summary: Illegal or infringing content
    text: Transmit content that infringes the rights of others or that is illegal.
  - summary: Interfering with the Service
    text: Interfere with or disrupt the integrity or performance of the Service.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: We will provide notice where practicable.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: SendHQ
provenance_date: '2026-11-10'
provider_name: SendHQ
provider_slug: sendhq
slug: sendhq-terms-of-service
source_date: '2026-11-10'
source_filename: sendhq-terms-of-service.yml
source_heading: Terms of Service
source_page: https://sendhq.cc/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: SendHQ\naid: sendhq\nurl: https://sendhq.cc/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: '2026'\npermitted_use:\n- summary: Use of platform and API for transactional email\n  text: SendHQ provides a platform and API for sending and receiving transactional email, managing sending domains,\n    and monitoring deliverability.\nprohibited_use:\n- summary: Spam and unsolicited bulk email\n  text: Send spam, unsolicited bulk email, or email that violates applicable anti-spam laws (including CAN-SPAM\n    and GDPR where relevant).\n- summary: Fraudulent or deceptive email\n  text: Send email that is fraudulent,\
  \ deceptive, or that misrepresents its sender.\n- summary: Illegal or infringing content\n  text: Transmit content that infringes the rights of others or that is illegal.\n- summary: Interfering with the Service\n  text: Interfere with or disrupt the integrity or performance of the Service.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: our aggregate liability arising out of the Service is limited to the amounts you paid us in the twelve (12)\n    months preceding the claim.\ntermination_notice:\n  period: null\n  text: We will provide notice where practicable.\nchange_notice:\n  period: null\n  text: Material changes will be communicated through the Service or by email.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/sendhq/terms/sendhq-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- liability_cap
- termination_notice
- change_notice
summary_line: 8 quoted statements, read from SendHQ's own page on 2026-11-10.
synthetic: false
tags:
- Email API
- Transactional Email
- Inbound Email
- Deliverability
---
