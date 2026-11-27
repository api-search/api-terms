---
api_specs:
- filename: athelas-auth-api-openapi.yml
  format: yaml
  label: Athelas Auth API
  slug: athelas-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athelas/openapi/athelas-auth-api-openapi.yml
- filename: athelas-patients-api-openapi.yml
  format: yaml
  label: Athelas Patients API
  slug: athelas-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athelas/openapi/athelas-patients-api-openapi.yml
- filename: athelas-prescribers-api-openapi.yml
  format: yaml
  label: Athelas Prescribers API
  slug: athelas-prescribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athelas/openapi/athelas-prescribers-api-openapi.yml
- filename: athelas-sites-api-openapi.yml
  format: yaml
  label: Athelas Sites API
  slug: athelas-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athelas/openapi/athelas-sites-api-openapi.yml
- filename: athelas-test-types-api-openapi.yml
  format: yaml
  label: Athelas Test Types API
  slug: athelas-test-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athelas/openapi/athelas-test-types-api-openapi.yml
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
    text: If we make changes to these Terms, we will provide notice of such changes, such as by sending an email notification, providing notice through the Services or updating the “Effective Date” date at the beginning of these Terms.
  effective_date: November 18, 2025
  governing_law:
    jurisdiction: Delaware
    text: These Terms shall be governed by the laws of the Delaware without reference to its conflict of laws provisions.
  liability_cap:
    text: IN SUCH STATES, COMMURE’S LIABILITY IS LIMITED AND WARRANTIES ARE EXCLUDED TO THE GREATEST EXTENT PERMITTED BY LAW, BUT SHALL, IN NO EVENT, EXCEED THE LESSER OF $5,000 or TWELVE (12) MONTHS OF FEES PAID TO COMMURE.
  permitted_use:
  - summary: Use Services per Terms and law
    text: You may access and use the Services only in accordance with these Terms, and You agree to comply with all applicable laws, rules, and regulations
  - summary: Limited license to use Services
    text: Commure grants You a non-exclusive, non-sublicensable, revocable, non-transferable license to use the Services
  prohibited_use:
  - summary: Scraping or harvesting Platform data by automated means
    text: use or attempt to use any manual process, engine, software, tool, agent, or other device or mechanism (including without limitation browsers, spiders, robots, avatars, or intelligent agents) to harvest, monitor, or otherwise collect information from the Platform
  - summary: Commercial use
    text: use the Services for any commercial purpose or the benefit of any third party or in any manner not permitted by these Terms
  - summary: Reverse engineering source code
    text: attempt to modify, reverse-engineer, decompile, disassemble or otherwise reduce or attempt to reduce to a human-perceivable form any of the source code used by Us in providing the Services
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: We may suspend or disable Your account or terminate Your access to the Services without prior notice to You.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Athelas
provenance_date: '2026-11-09'
provider_name: Athelas
provider_slug: athelas
slug: athelas-terms-of-service
source_date: '2026-11-09'
source_filename: athelas-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.athelas.com/legal/general-terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Athelas\naid: athelas\nurl: https://www.athelas.com/legal/general-terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: November 18, 2025\npermitted_use:\n- summary: Use Services per Terms and law\n  text: You may access and use the Services only in accordance with these Terms, and You agree to comply with all\n    applicable laws, rules, and regulations\n- summary: Limited license to use Services\n  text: Commure grants You a non-exclusive, non-sublicensable, revocable, non-transferable license to use the Services\nprohibited_use:\n- summary: Scraping or harvesting Platform data by automated means\n\
  \  text: use or attempt to use any manual process, engine, software, tool, agent, or other device or mechanism (including\n    without limitation browsers, spiders, robots, avatars, or intelligent agents) to harvest, monitor, or otherwise\n    collect information from the Platform\n- summary: Commercial use\n  text: use the Services for any commercial purpose or the benefit of any third party or in any manner not permitted\n    by these Terms\n- summary: Reverse engineering source code\n  text: attempt to modify, reverse-engineer, decompile, disassemble or otherwise reduce or attempt to reduce to\n    a human-perceivable form any of the source code used by Us in providing the Services\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Delaware\n  text: These Terms shall be governed by the laws of the Delaware without reference to its conflict\
  \ of laws provisions.\nliability_cap:\n  text: IN SUCH STATES, COMMURE’S LIABILITY IS LIMITED AND WARRANTIES ARE EXCLUDED TO THE GREATEST EXTENT PERMITTED\n    BY LAW, BUT SHALL, IN NO EVENT, EXCEED THE LESSER OF $5,000 or TWELVE (12) MONTHS OF FEES PAID TO COMMURE.\ntermination_notice:\n  period: null\n  text: We may suspend or disable Your account or terminate Your access to the Services without prior notice to\n    You.\nchange_notice:\n  period: null\n  text: If we make changes to these Terms, we will provide notice of such changes, such as by sending an email notification,\n    providing notice through the Services or updating the “Effective Date” date at the beginning of these Terms.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/athelas/terms/athelas-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
summary_line: 9 quoted statements, read from Athelas's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Remote Patient Monitoring
- Electronic Health Records
- FHIR
- Revenue Cycle Management
- Medical Devices
- SMART on FHIR
- Interoperability
- Artificial Intelligence
---
