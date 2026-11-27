---
api_specs:
- filename: conversica-conversica-integrations-api-api-openapi.yml
  format: yaml
  label: Conversica Integrations API
  slug: conversica-conversica-integrations-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversica/openapi/conversica-conversica-integrations-api-api-openapi.yml
- filename: conversica-leads-api-openapi.yml
  format: yaml
  label: Conversica Leads API
  slug: conversica-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversica/openapi/conversica-leads-api-openapi.yml
claim_count: 19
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
    period: 30 days
    text: To exercise this right, Customer must notify Conversica of its objections within 30 days after Conversica’s notice of the modified Agreement.
  effective_date: 'Last Updated: 06.10.2024'
  governing_law:
    jurisdiction: California, USA
    text: governed by and construed in accordance with the laws of the State of California without reference to its conflicts of law principles
  liability_cap:
    text: EACH PARTY’S AGGREGATE LIABILITY WILL BE LIMITED TO THE TOTAL AMOUNTS PAID OR PAYABLE BY CUSTOMER TO CONVERSICA IN THE TWELVE MONTHS PRECEDING THE FIRST INCIDENT OUT OF WHICH THE LIABILITY AROSE.
  permitted_use:
  - summary: Export own Customer Data
    text: Customer may access, retrieve, and export Customer Data from the Conversica platform during the Subscription Term, using the Subscription Services features and functionality, at no additional charge.
  - summary: Send and receive Customer Data via integrations
    text: Customer may use the Subscription Services to send Customer Data from its website(s), third party apps (such as a CRM app) or other data source to the Conversica platform
  - source: https://www.conversica.com/legal-info/conversica-api-terms-of-service
    summary: Limited license to access APIs to build integration code
    text: we grant you a non-exclusive, worldwide, non-transferable (subject to the section titled “Assignment”), limited license to access our APIs only as necessary to develop integration code
  - source: https://www.conversica.com/legal-info/conversica-api-terms-of-service
    summary: Application use tied to customer account
    text: Your Application only may be used for your benefit or the benefit of a mutual customer so long as you or the mutual customer has a current authorized customer account with us.
  prohibited_use:
  - summary: Resell or share Services with third parties
    text: sell, resell, sublicense, distribute, rent, lease or share the Services with or for the benefit of any third party (unless expressly authorized in the applicable Orders)
  - summary: Build a competing product
    text: (e) access the Services for the purpose of building a competitive product or service
  - summary: Unsolicited messages
    text: use a Service to send unsolicited messages
  - summary: Publish benchmarks
    text: (i) publish benchmarks or performance information about the Services
  - summary: Reverse engineering
    text: reverse engineer, decompile or attempt to derive the source code for the Services (except as permitted by law and then only with prior notice to Conversica)
  - source: https://www.conversica.com/legal-info/conversica-api-terms-of-service
    summary: No selling, sublicensing or redistributing API access
    text: You may not charge Conversica for your Application, and you may not sell, rent, lease, sublicense, redistribute, or syndicate access to any of our APIs.
  - source: https://www.conversica.com/legal-info/conversica-api-terms-of-service
    summary: No replicating or competing with Services
    text: (C) access our APIs in order to replicate or compete with the Services
  - source: https://www.conversica.com/legal-info/conversica-api-terms-of-service
    summary: No reverse engineering
    text: (D) attempt to reverse engineer or otherwise derive source code, trade secrets, or know-how of our APIs or Services
  - source: https://www.conversica.com/legal-info/conversica-api-terms-of-service
    summary: No abusive or over-limit usage
    text: (E) attempt to use our APIs in a manner that exceeds rate limits, or constitutes excessive or abusive usage.
  rate_or_usage_limits_referenced:
    text: Services are subject to usage limits specified in Orders and Documentation.
  redistribution:
    stance: conditional
    text: sell, resell, sublicense, distribute, rent, lease or share the Services with or for the benefit of any third party (unless expressly authorized in the applicable Orders)
  termination_notice:
    period: 30 days
    text: A party may terminate this Agreement for cause (a) upon 30 days written notice to the other party of a material breach if such breach remains uncured at the expiration of such period
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Conversica
provenance_date: '2026-11-09'
provider_name: Conversica
provider_slug: conversica
slug: conversica-terms-of-service
source_date: '2026-11-09'
source_filename: conversica-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.conversica.com/legal-info/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Conversica\naid: conversica\nurl: https://www.conversica.com/legal-info/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\n  sources:\n  - https://www.conversica.com/legal-info/conversica-api-terms-of-service\n  - https://www.conversica.com/legal-info/terms\neffective_date: 'Last Updated: 06.10.2024'\npermitted_use:\n- summary: Export own Customer Data\n  text: Customer may access, retrieve, and export Customer Data from the Conversica platform during the Subscription\n    Term, using the Subscription Services features and functionality, at no additional charge.\n- summary: Send and receive Customer Data\
  \ via integrations\n  text: Customer may use the Subscription Services to send Customer Data from its website(s), third party apps (such\n    as a CRM app) or other data source to the Conversica platform\n- summary: Limited license to access APIs to build integration code\n  text: we grant you a non-exclusive, worldwide, non-transferable (subject to the section titled “Assignment”),\n    limited license to access our APIs only as necessary to develop integration code\n  source: https://www.conversica.com/legal-info/conversica-api-terms-of-service\n- summary: Application use tied to customer account\n  text: Your Application only may be used for your benefit or the benefit of a mutual customer so long as you or\n    the mutual customer has a current authorized customer account with us.\n  source: https://www.conversica.com/legal-info/conversica-api-terms-of-service\nprohibited_use:\n- summary: Resell or share Services with third parties\n  text: sell, resell, sublicense, distribute, rent,\
  \ lease or share the Services with or for the benefit of any third\n    party (unless expressly authorized in the applicable Orders)\n- summary: Build a competing product\n  text: (e) access the Services for the purpose of building a competitive product or service\n- summary: Unsolicited messages\n  text: use a Service to send unsolicited messages\n- summary: Publish benchmarks\n  text: (i) publish benchmarks or performance information about the Services\n- summary: Reverse engineering\n  text: reverse engineer, decompile or attempt to derive the source code for the Services (except as permitted by\n    law and then only with prior notice to Conversica)\n- summary: No selling, sublicensing or redistributing API access\n  text: You may not charge Conversica for your Application, and you may not sell, rent, lease, sublicense, redistribute,\n    or syndicate access to any of our APIs.\n  source: https://www.conversica.com/legal-info/conversica-api-terms-of-service\n- summary: No replicating\
  \ or competing with Services\n  text: (C) access our APIs in order to replicate or compete with the Services\n  source: https://www.conversica.com/legal-info/conversica-api-terms-of-service\n- summary: No reverse engineering\n  text: (D) attempt to reverse engineer or otherwise derive source code, trade secrets, or know-how of our APIs\n    or Services\n  source: https://www.conversica.com/legal-info/conversica-api-terms-of-service\n- summary: No abusive or over-limit usage\n  text: (E) attempt to use our APIs in a manner that exceeds rate limits, or constitutes excessive or abusive usage.\n  source: https://www.conversica.com/legal-info/conversica-api-terms-of-service\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: sell, resell, sublicense, distribute, rent, lease or share the Services with or for the benefit of any third\n    party (unless expressly authorized in the applicable Orders)\nattribution:\n  required: null\n\
  \  text: null\ngoverning_law:\n  jurisdiction: California, USA\n  text: governed by and construed in accordance with the laws of the State of California without reference to its\n    conflicts of law principles\nliability_cap:\n  text: EACH PARTY’S AGGREGATE LIABILITY WILL BE LIMITED TO THE TOTAL AMOUNTS PAID OR PAYABLE BY CUSTOMER TO CONVERSICA\n    IN THE TWELVE MONTHS PRECEDING THE FIRST INCIDENT OUT OF WHICH THE LIABILITY AROSE.\ntermination_notice:\n  period: 30 days\n  text: A party may terminate this Agreement for cause (a) upon 30 days written notice to the other party of a material\n    breach if such breach remains uncured at the expiration of such period\nchange_notice:\n  period: 30 days\n  text: To exercise this right, Customer must notify Conversica of its objections within 30 days after Conversica’s\n    notice of the modified Agreement.\nrate_or_usage_limits_referenced:\n  text: Services are subject to usage limits specified in Orders and Documentation.\n"
source_yaml_url: https://artifacts.apis.io/conversica/terms/conversica-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 19 quoted statements, read from Conversica's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Conversational AI
- AI Agents
- Sales
- Marketing
- Lead Management
- CRM
- Marketing Automation
- Customer Engagement
- Messaging
- SMS
- Email
- Chat
- Automotive
- Higher Education
- Webhook
---
