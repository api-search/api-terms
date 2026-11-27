---
api_specs:
- filename: cms-blue-button-coverage-api-openapi.yml
  format: yaml
  label: CMS Blue Button 2.0 Coverage API
  slug: cms-blue-button-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-blue-button/openapi/cms-blue-button-coverage-api-openapi.yml
- filename: cms-blue-button-explanationofbenefit-api-openapi.yml
  format: yaml
  label: CMS Blue Button 2.0 ExplanationOfBenefit API
  slug: cms-blue-button-explanationofbenefit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-blue-button/openapi/cms-blue-button-explanationofbenefit-api-openapi.yml
- filename: cms-blue-button-metadata-api-openapi.yml
  format: yaml
  label: CMS Blue Button 2.0 Metadata API
  slug: cms-blue-button-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-blue-button/openapi/cms-blue-button-metadata-api-openapi.yml
- filename: cms-blue-button-patient-api-openapi.yml
  format: yaml
  label: CMS Blue Button 2.0 Patient API
  slug: cms-blue-button-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-blue-button/openapi/cms-blue-button-patient-api-openapi.yml
- filename: cms-blue-button-user-info-api-openapi.yml
  format: yaml
  label: CMS Blue Button 2.0 User Info API
  slug: cms-blue-button-user-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-blue-button/openapi/cms-blue-button-user-info-api-openapi.yml
claim_count: 11
description: ''
doc:
  attribution:
    required: true
    text: must display the following notice prominently within the application
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: these limitations may be adjusted without notice, as deemed necessary by CMS
  effective_date: published 11/1/2022
  governing_law:
    jurisdiction: United States
    text: shall be governed by the laws and common law of the United States of America
  liability_cap:
    text: In no event will CMS or the U.S. Department of Health and Human Services (HHS) be liable with respect to any subject matter of this Agreement
  permitted_use:
  - summary: Develop services using beneficiary claims data
    text: You may use the Blue Button APIs to develop a service to search, display, analyze, retrieve, view and otherwise obtain certain information or data about Medicare beneficiaries from CMS, specifically, Medicare Parts A, B and D claims data.
  prohibited_use:
  - summary: No use of Medicare.gov login credentials
    text: You may not request, access, use, or share a Medicare beneficiary’s Medicare.gov login credentials.
  - summary: Credentials not embedded in open source
    text: Developer credentials may not be embedded in open source projects.
  - summary: No implied endorsement by CMS
    text: You may not use the CMS name, logo, or the like to imply endorsement of any product, service, or entity
  rate_or_usage_limits_referenced:
    text: Your use of the Blue Button APIs will be subject to certain limitations on access, calls, or use as set forth within these Terms
  redistribution:
    stance: conditional
    text: you may not disclose any information or data regarding the individual to any other individuals or third parties without specific, explicit consent from the individual or his or her authorized representative
  termination_notice:
    period: null
    text: terminate or deny you access to and use of all or part of the Blue Button APIs at any time for any other reason
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: CMS Blue Button 2.0
provenance_date: '2026-11-09'
provider_name: CMS Blue Button 2.0
provider_slug: cms-blue-button
slug: cms-blue-button-terms-of-service
source_date: '2026-11-09'
source_filename: cms-blue-button-terms-of-service.yml
source_heading: Terms of Service
source_page: https://bluebutton.cms.gov/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: CMS Blue Button 2.0\naid: cms-blue-button\nurl: https://bluebutton.cms.gov/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: published 11/1/2022\npermitted_use:\n- summary: Develop services using beneficiary claims data\n  text: You may use the Blue Button APIs to develop a service to search, display, analyze, retrieve, view and otherwise\n    obtain certain information or data about Medicare beneficiaries from CMS, specifically, Medicare Parts A, B\n    and D claims data.\nprohibited_use:\n- summary: No use of Medicare.gov login credentials\n  text: You may not request, access, use, or share a Medicare\
  \ beneficiary’s Medicare.gov login credentials.\n- summary: Credentials not embedded in open source\n  text: Developer credentials may not be embedded in open source projects.\n- summary: No implied endorsement by CMS\n  text: You may not use the CMS name, logo, or the like to imply endorsement of any product, service, or entity\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: you may not disclose any information or data regarding the individual to any other individuals or third\n    parties without specific, explicit consent from the individual or his or her authorized representative\nattribution:\n  required: true\n  text: must display the following notice prominently within the application\ngoverning_law:\n  jurisdiction: United States\n  text: shall be governed by the laws and common law of the United States of America\nliability_cap:\n  text: In no event will CMS or the U.S. Department of Health and Human Services (HHS)\
  \ be liable with respect to\n    any subject matter of this Agreement\ntermination_notice:\n  period: null\n  text: terminate or deny you access to and use of all or part of the Blue Button APIs at any time for any other\n    reason\nchange_notice:\n  period: null\n  text: these limitations may be adjusted without notice, as deemed necessary by CMS\nrate_or_usage_limits_referenced:\n  text: Your use of the Blue Button APIs will be subject to certain limitations on access, calls, or use as set\n    forth within these Terms\n"
source_yaml_url: https://artifacts.apis.io/cms-blue-button/terms/cms-blue-button-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from CMS Blue Button 2.0's own page on 2026-11-09.
synthetic: false
tags:
- Blue Button
- CARIN
- Medicare
- FHIR
- Claims Data
- Patient Access
- Healthcare
- Government
---
