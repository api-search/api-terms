---
api_specs:
- filename: aetna-endpoint-api-openapi.yml
  format: yaml
  label: Aetna Endpoint API
  slug: aetna-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aetna/openapi/aetna-endpoint-api-openapi.yml
- filename: aetna-location-api-openapi.yml
  format: yaml
  label: Aetna Location API
  slug: aetna-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aetna/openapi/aetna-location-api-openapi.yml
- filename: aetna-organization-api-openapi.yml
  format: yaml
  label: Aetna Organization API
  slug: aetna-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aetna/openapi/aetna-organization-api-openapi.yml
- filename: aetna-organizationaffiliation-api-openapi.yml
  format: yaml
  label: Aetna Organization Affiliation API
  slug: aetna-organizationaffiliation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aetna/openapi/aetna-organizationaffiliation-api-openapi.yml
- filename: aetna-practitioner-api-openapi.yml
  format: yaml
  label: Aetna Practitioner API
  slug: aetna-practitioner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aetna/openapi/aetna-practitioner-api-openapi.yml
- filename: aetna-providerdirectorydata-api-openapi.yml
  format: yaml
  label: Aetna Providerdirectorydata API
  slug: aetna-providerdirectorydata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aetna/openapi/aetna-providerdirectorydata-api-openapi.yml
- filename: aetna-patient-access-api-openapi.yml
  format: yaml
  label: Aetna Patient Access API
  slug: aetna-patient-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aetna/openapi/aetna-patient-access-api-openapi.yml
- filename: aetna-provider-directory-api-openapi.yml
  format: yaml
  label: Aetna Provider Directory API
  slug: aetna-provider-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aetna/openapi/aetna-provider-directory-api-openapi.yml
- filename: aetna-healthcare-service-api-openapi.yml
  format: yaml
  label: Aetna Healthcare Service API
  slug: aetna-healthcare-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aetna/openapi/aetna-healthcare-service-api-openapi.yml
- filename: aetna-insurance-plan-api-openapi.yml
  format: yaml
  label: Aetna Insurance Plan API
  slug: aetna-insurance-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aetna/openapi/aetna-insurance-plan-api-openapi.yml
- filename: aetna-practitioner-role-api-openapi.yml
  format: yaml
  label: Aetna Practitioner Role API
  slug: aetna-practitioner-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aetna/openapi/aetna-practitioner-role-api-openapi.yml
claim_count: 13
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: conditional
    text: access, query, scrape, harvest, or retain data from the Service in excess of what is necessary for the authorized purpose or permitted by applicable law
  change_notice:
    period: null
    text: We may update this Agreement by notifying you of such updates by any reasonable means, including by posting the updated Agreement to the Site.
  effective_date: October 6, 2026
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: IN NO EVENT SHALL AETNA OR ITS SUPPLIERS OR VENDORS, OR ITS OR THEIR RESPECTIVE EMPLOYEES, OFFICERS, DIRECTORS, AGENTS, AFFILIATES, SUPPLIERS, VENDORS, LICENSORS, CO-BRANDERS OR PARTNERS (COLLECTIVELY, THE "AETNA PARTIES") BE LIABLE FOR ANY DIRECT, INDIRECT, SPECIAL, PUNITIVE, INCIDENTAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
  permitted_use:
  - summary: Retrieve data via APIs at enrollee or provider direction
    text: 'you may only use: (a) the Patient Access API to retrieve, with the approval and at the direction of an applicable Aetna enrollee or the enrollee’s personal representative'
  - summary: Use information only for authorized purpose
    text: You and Your Company may use information obtained through the Service only for the purpose for which access was authorized or otherwise as permitted by applicable law.
  - summary: Developer sandbox testing
    text: (g) the developer sandbox services to test your application’s connection to the APIs.
  prohibited_use:
  - summary: Unauthorized marketing, sale, resale or profiling
    text: You may not use or disclose information obtained through the Service for unauthorized marketing, advertising, sale, resale, profiling, or other unrelated secondary purposes.
  - summary: Scraping, harvesting or over-retention of data
    text: access, query, scrape, harvest, or retain data from the Service in excess of what is necessary for the authorized purpose or permitted by applicable law
  - summary: Reverse engineering
    text: decompile, disassemble, reverse engineer, or otherwise attempt to derive, reconstruct, identify, or discover any source code, underlying ideas, or algorithms of the Service by any means
  - summary: Interrupting or harming the Service
    text: You must not transmit or otherwise make available through or in connection with the Service any virus, worm, Trojan horse, Easter egg, time bomb, spyware
  rate_or_usage_limits_referenced:
    text: Your use of the APIs will be subject to certain limitations on access, calls, queries, submissions, retrievals, or use as set forth within this Agreement, the API documentation, or otherwise provided by Aetna.
  redistribution:
    stance: prohibited
    text: You may not use or disclose information obtained through the Service for unauthorized marketing, advertising, sale, resale, profiling, or other unrelated secondary purposes.
  termination_notice:
    period: null
    text: This Agreement is effective until terminated by either party.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Aetna
provenance_date: '2026-11-09'
provider_name: Aetna
provider_slug: aetna
slug: aetna-terms-of-service
source_date: '2026-11-09'
source_filename: aetna-terms-of-service.yml
source_heading: Terms of Service
source_page: https://developerportal.aetna.com/termsofuse
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Aetna\naid: aetna\nurl: https://developerportal.aetna.com/termsofuse\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: October 6, 2026\npermitted_use:\n- summary: Retrieve data via APIs at enrollee or provider direction\n  text: 'you may only use: (a) the Patient Access API to retrieve, with the approval and at the direction of an\n    applicable Aetna enrollee or the enrollee’s personal representative'\n- summary: Use information only for authorized purpose\n  text: You and Your Company may use information obtained through the Service only for the purpose for which access\n    was authorized or otherwise as permitted\
  \ by applicable law.\n- summary: Developer sandbox testing\n  text: (g) the developer sandbox services to test your application’s connection to the APIs.\nprohibited_use:\n- summary: Unauthorized marketing, sale, resale or profiling\n  text: You may not use or disclose information obtained through the Service for unauthorized marketing, advertising,\n    sale, resale, profiling, or other unrelated secondary purposes.\n- summary: Scraping, harvesting or over-retention of data\n  text: access, query, scrape, harvest, or retain data from the Service in excess of what is necessary for the authorized\n    purpose or permitted by applicable law\n- summary: Reverse engineering\n  text: decompile, disassemble, reverse engineer, or otherwise attempt to derive, reconstruct, identify, or discover\n    any source code, underlying ideas, or algorithms of the Service by any means\n- summary: Interrupting or harming the Service\n  text: You must not transmit or otherwise make available through or in\
  \ connection with the Service any virus, worm,\n    Trojan horse, Easter egg, time bomb, spyware\ncaching:\n  stance: conditional\n  max_duration: null\n  text: access, query, scrape, harvest, or retain data from the Service in excess of what is necessary for the authorized\n    purpose or permitted by applicable law\nredistribution:\n  stance: prohibited\n  text: You may not use or disclose information obtained through the Service for unauthorized marketing, advertising,\n    sale, resale, profiling, or other unrelated secondary purposes.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: IN NO EVENT SHALL AETNA OR ITS SUPPLIERS OR VENDORS, OR ITS OR THEIR RESPECTIVE EMPLOYEES, OFFICERS, DIRECTORS,\n    AGENTS, AFFILIATES, SUPPLIERS, VENDORS, LICENSORS, CO-BRANDERS OR PARTNERS (COLLECTIVELY, THE \"AETNA PARTIES\")\n    BE LIABLE FOR ANY DIRECT, INDIRECT, SPECIAL, PUNITIVE, INCIDENTAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES\n\
  termination_notice:\n  period: null\n  text: This Agreement is effective until terminated by either party.\nchange_notice:\n  period: null\n  text: We may update this Agreement by notifying you of such updates by any reasonable means, including by posting\n    the updated Agreement to the Site.\nrate_or_usage_limits_referenced:\n  text: Your use of the APIs will be subject to certain limitations on access, calls, queries, submissions, retrievals,\n    or use as set forth within this Agreement, the API documentation, or otherwise provided by Aetna.\n"
source_yaml_url: https://artifacts.apis.io/aetna/terms/aetna-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 13 quoted statements, read from Aetna's own page on 2026-11-09.
synthetic: false
tags:
- Health Insurance
- Healthcare
- FHIR
- Patient Access
- Provider Directory
- Drug Formulary
- Prior Authorization
- CMS Interoperability
- SMART on FHIR
- CARIN Blue Button
- Da Vinci
- Payers
- Fortune 100
- CVS Health
---
