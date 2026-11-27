---
api_specs:
- filename: drchrono-administrative-api-openapi.yml
  format: yaml
  label: drchrono Administrative API
  slug: drchrono-administrative-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drchrono/openapi/drchrono-administrative-api-openapi.yml
- filename: drchrono-audit-api-openapi.yml
  format: yaml
  label: drchrono Audit API
  slug: drchrono-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drchrono/openapi/drchrono-audit-api-openapi.yml
- filename: drchrono-availability-api-openapi.yml
  format: yaml
  label: drchrono Availability API
  slug: drchrono-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drchrono/openapi/drchrono-availability-api-openapi.yml
- filename: drchrono-billing-api-openapi.yml
  format: yaml
  label: drchrono Billing API
  slug: drchrono-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drchrono/openapi/drchrono-billing-api-openapi.yml
- filename: drchrono-clinical-api-openapi.yml
  format: yaml
  label: drchrono Clinical API
  slug: drchrono-clinical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drchrono/openapi/drchrono-clinical-api-openapi.yml
- filename: drchrono-practice-management-api-openapi.yml
  format: yaml
  label: drchrono Practice Management API
  slug: drchrono-practice-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drchrono/openapi/drchrono-practice-management-api-openapi.yml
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
    text: Company may update this Agreement from time to time and Developer will have 30 days to reject the updated terms by providing written notice to Company.
  effective_date: 'Last Modified: 10.22.2026'
  governing_law:
    jurisdiction: State of Delaware
    text: This Agreement will be governed by and construed in all respects in accordance with the laws of the State of Delaware, without regard to its conflicts of laws principles.
  liability_cap:
    text: COMPANY’S MAXIMUM LIABILITY ARISING OUT OF OR RELATED TO THE SERVICES OR THIS AGREEMENT WILL BE LIMITED TO ONE HUNDRED U.S. DOLLARS ($100).
  permitted_use:
  - summary: Integrate, test, read/write and deploy via API
    text: integrate Developer’s technology (“Technology”) with the Electronic Health Record (“EHR”), test, read/write data, and deploy the API and the data
  - summary: Make API and data available to Developer's customers
    text: make available and use the API and data through the Technology on behalf of Developer’s customers (“Customers”)
  - source: https://app.drchrono.com/api-terms/
    summary: Integrate Technology with EHR and use API on behalf of customers
    text: (A) integrate the Developer’s technology (“Technology”) with the Electronic Health Record (“EHR”), test, read/write data, and deploy the API and the data; (B) access and use a dedicated test environment of the EHR
  - source: https://app.drchrono.com/api-terms/
    summary: Limited license to access and use API
    text: Company hereby grants to Developer a limited, non-exclusive, non-transferrable, non-sublicensable, revocable license to access and use the API
  prohibited_use:
  - summary: Web/data scraping
    text: apply systems to extract or modify information in the Services using technology or method such as those commonly referred to as “web scraping,” “data scraping,” or “screen scraping”
  - summary: Reverse engineering and derivative works
    text: devise specifications from, reverse engineer, reverse compile, disassemble, or create derivative works based on the Services
  - summary: Load/penetration testing without consent
    text: conduct load testing, stress testing, penetration testing, or vulnerability scanning of the Services, or otherwise use the Services in a manner that places an unreasonable burden on Company’s systems, without Company’s prior written consent
  - summary: Storing PCI DSS regulated data
    text: transmit through or store data on the Services that is regulated by the PCI DSS
  - summary: Resale or sublicensing
    text: resell, lease, encumber, sublicense, distribute, publish, transmit, transfer, assign or provide such access or use to any third party in any medium whatsoever, except for as described in the License Grant section above
  - source: https://app.drchrono.com/api-terms/
    summary: Web/data scraping
    text: (c) apply systems to extract or modify information in the Services using technology or method such as those commonly referred to as “web scraping,” “data scraping,” or “screen scraping”
  - source: https://app.drchrono.com/api-terms/
    summary: Reverse engineering and derivative works
    text: (b) devise specifications from, reverse engineer, reverse compile, disassemble, or create derivative works based on the Services
  - source: https://app.drchrono.com/api-terms/
    summary: Resale or sublicensing to third parties
    text: (a) resell, lease, encumber, sublicense, distribute, publish, transmit, transfer, assign or provide such access or use to any third party in any medium whatsoever
  - source: https://app.drchrono.com/api-terms/
    summary: Benchmarking or competitive use
    text: (g) use or access the Services for purposes of monitoring the availability, performance or functionality of the Services or for any other benchmarking or competitive purposes
  rate_or_usage_limits_referenced:
    text: Company may also impose reasonable and non-discriminatory limits on certain features or restrict Developer’s access to parts or all of the API or the Services
  redistribution:
    stance: prohibited
    text: resell, lease, encumber, sublicense, distribute, publish, transmit, transfer, assign or provide such access or use to any third party in any medium whatsoever
  termination_notice:
    period: 90 days
    text: Developer may terminate this Agreement for any reason by providing at least 90 days’ prior written notice.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: drchrono
provenance_date: '2026-11-09'
provider_name: drchrono
provider_slug: drchrono
slug: drchrono-terms-of-service
source_date: '2026-11-09'
source_filename: drchrono-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.drchrono.com/api-development-terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: drchrono\naid: drchrono\nurl: https://www.drchrono.com/api-development-terms-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://app.drchrono.com/api-terms/\n  - https://www.drchrono.com/api-development-terms-conditions/\neffective_date: 'Last Modified: 10.22.2026'\npermitted_use:\n- summary: Integrate, test, read/write and deploy via API\n  text: integrate Developer’s technology (“Technology”) with the Electronic Health Record (“EHR”), test, read/write\n    data, and deploy the API and the data\n- summary: Make API and data available to Developer's customers\n  text: make available and use the\
  \ API and data through the Technology on behalf of Developer’s customers (“Customers”)\n- summary: Integrate Technology with EHR and use API on behalf of customers\n  text: (A) integrate the Developer’s technology (“Technology”) with the Electronic Health Record (“EHR”), test,\n    read/write data, and deploy the API and the data; (B) access and use a dedicated test environment of the EHR\n  source: https://app.drchrono.com/api-terms/\n- summary: Limited license to access and use API\n  text: Company hereby grants to Developer a limited, non-exclusive, non-transferrable, non-sublicensable, revocable\n    license to access and use the API\n  source: https://app.drchrono.com/api-terms/\nprohibited_use:\n- summary: Web/data scraping\n  text: apply systems to extract or modify information in the Services using technology or method such as those\n    commonly referred to as “web scraping,” “data scraping,” or “screen scraping”\n- summary: Reverse engineering and derivative works\n  text: devise\
  \ specifications from, reverse engineer, reverse compile, disassemble, or create derivative works based\n    on the Services\n- summary: Load/penetration testing without consent\n  text: conduct load testing, stress testing, penetration testing, or vulnerability scanning of the Services, or\n    otherwise use the Services in a manner that places an unreasonable burden on Company’s systems, without Company’s\n    prior written consent\n- summary: Storing PCI DSS regulated data\n  text: transmit through or store data on the Services that is regulated by the PCI DSS\n- summary: Resale or sublicensing\n  text: resell, lease, encumber, sublicense, distribute, publish, transmit, transfer, assign or provide such access\n    or use to any third party in any medium whatsoever, except for as described in the License Grant section above\n- summary: Web/data scraping\n  text: (c) apply systems to extract or modify information in the Services using technology or method such as those\n    commonly referred\
  \ to as “web scraping,” “data scraping,” or “screen scraping”\n  source: https://app.drchrono.com/api-terms/\n- summary: Reverse engineering and derivative works\n  text: (b) devise specifications from, reverse engineer, reverse compile, disassemble, or create derivative works\n    based on the Services\n  source: https://app.drchrono.com/api-terms/\n- summary: Resale or sublicensing to third parties\n  text: (a) resell, lease, encumber, sublicense, distribute, publish, transmit, transfer, assign or provide such\n    access or use to any third party in any medium whatsoever\n  source: https://app.drchrono.com/api-terms/\n- summary: Benchmarking or competitive use\n  text: (g) use or access the Services for purposes of monitoring the availability, performance or functionality\n    of the Services or for any other benchmarking or competitive purposes\n  source: https://app.drchrono.com/api-terms/\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance:\
  \ prohibited\n  text: resell, lease, encumber, sublicense, distribute, publish, transmit, transfer, assign or provide such access\n    or use to any third party in any medium whatsoever\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: State of Delaware\n  text: This Agreement will be governed by and construed in all respects in accordance with the laws of the State\n    of Delaware, without regard to its conflicts of laws principles.\nliability_cap:\n  text: COMPANY’S MAXIMUM LIABILITY ARISING OUT OF OR RELATED TO THE SERVICES OR THIS AGREEMENT WILL BE LIMITED\n    TO ONE HUNDRED U.S. DOLLARS ($100).\ntermination_notice:\n  period: 90 days\n  text: Developer may terminate this Agreement for any reason by providing at least 90 days’ prior written notice.\nchange_notice:\n  period: 30 days\n  text: Company may update this Agreement from time to time and Developer will have 30 days to reject the updated\n    terms by providing written notice to Company.\nrate_or_usage_limits_referenced:\n\
  \  text: Company may also impose reasonable and non-discriminatory limits on certain features or restrict Developer’s\n    access to parts or all of the API or the Services\n"
source_yaml_url: https://artifacts.apis.io/drchrono/terms/drchrono-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 19 quoted statements, read from drchrono's own page on 2026-11-09.
synthetic: false
tags:
- Electronic Health Records
- Healthcare
- Medical Records
- Practice Management
- HIPAA
- Appointments
- Billing
- Prescriptions
- Lab Integration
- FHIR
- SMART on FHIR
- USCDI
- Interoperability
- Webhook
- Authentication
- ONC Certified
- Telehealth
- Revenue Cycle Management
---
