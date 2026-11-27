---
claim_count: 13
description: ''
doc:
  attribution:
    required: true
    text: Each Application will clearly and conspicuously attribute Airspace Link as the source of any data that is based on or derived from data provided by Airspace Link
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: AIRSPACE LINK MAY REVISE THESE TERMS FROM TIME TO TIME AND WILL ALWAYS POST THE MOST CURRENT VERSION AT WWW.AIRSPACELINK.COM.
  effective_date: Updated November 2026
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: THE TOTAL AGGREGATE LIABILITY OF AIRSPACE LINK AND ITS AFFILIATES TO LICENSEE, ITS AFFILIATES, END USERS OR ANY THIRD PARTY FOR ALL DAMAGES, LOSSES, AND CAUSES OF ACTION ARISING UNDER THESE TERMS, WHETHER IN CONTRACT, TORT (INCLUDING NEGLIGENCE) OR OTHERWISE, WILL NOT, UNDER ANY CIRCUMSTANCES, EXCEED ONE THOUSAND DOLLARS ($1,000.00).
  permitted_use:
  - summary: Internal development and testing of an Application accessing the Service
    text: to internally develop and test an Application for the purpose of enabling such Application to access the Service
  - summary: Access to Service via API within an Application
    text: a personal, limited, term, non-exclusive, non-transferable, and non-sublicensable worldwide right to access and use, and to enable End Users to access and use pursuant to a EULA, the Service via the API as incorporated into an Application
  prohibited_use:
  - summary: Competing products or services
    text: Licensee provides or develops a product or service that is competitive with, a substitute for, or substantially similar to the Service at any time during the term of these Terms
  - summary: Use in air traffic control, life support, or safety-critical activities
    text: use the APIs for any activities where the use or failure of the APIs could lead to death, personal injury, or environmental damage (such as the operation of nuclear facilities, air traffic control, or life support systems)
  - summary: Reverse engineering and modification
    text: (c) decompile, disassemble or reverse-engineer the API or the Service
  - summary: Benchmarking
    text: (e) perform, or release the results of, benchmark tests or other comparisons of the API or the Service with any other product or service
  - summary: Circumventing API limits
    text: Licensee agrees to, and will not attempt to circumvent, such limitations documented with each API.
  rate_or_usage_limits_referenced:
    text: Airspace Link sets and enforces limits on use of APIs (e.g. limiting the number of API requests that Licensee may make or the number of End Users Licensee may serve), in its sole discretion.
  redistribution:
    stance: conditional
    text: (b) copy and distribute the API, Documentation and Sample Code (and derivative works based on the Sample Code) in object code form as incorporated into an Application (and not on a standalone basis) to End Users
  termination_notice:
    period: null
    text: Airspace Link may terminate or suspend your use of the API or Service at any time and without prior notice, for any or no reason
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Airspace Link
provenance_date: '2026-11-09'
provider_name: Airspace Link
provider_slug: airspace-link
slug: airspace-link-terms-of-service
source_date: '2026-11-09'
source_filename: airspace-link-terms-of-service.yml
source_heading: Terms of Service
source_page: https://airspacelink.com/terms-conditions-api
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Airspace Link\naid: airspace-link\nurl: https://airspacelink.com/terms-conditions-api\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Updated November 2026\npermitted_use:\n- summary: Internal development and testing of an Application accessing the Service\n  text: to internally develop and test an Application for the purpose of enabling such Application to access the\n    Service\n- summary: Access to Service via API within an Application\n  text: a personal, limited, term, non-exclusive, non-transferable, and non-sublicensable worldwide right to access\n    and use, and to enable End Users to access and use\
  \ pursuant to a EULA, the Service via the API as incorporated\n    into an Application\nprohibited_use:\n- summary: Competing products or services\n  text: Licensee provides or develops a product or service that is competitive with, a substitute for, or substantially\n    similar to the Service at any time during the term of these Terms\n- summary: Use in air traffic control, life support, or safety-critical activities\n  text: use the APIs for any activities where the use or failure of the APIs could lead to death, personal injury,\n    or environmental damage (such as the operation of nuclear facilities, air traffic control, or life support systems)\n- summary: Reverse engineering and modification\n  text: (c) decompile, disassemble or reverse-engineer the API or the Service\n- summary: Benchmarking\n  text: (e) perform, or release the results of, benchmark tests or other comparisons of the API or the Service with\n    any other product or service\n- summary: Circumventing API limits\n\
  \  text: Licensee agrees to, and will not attempt to circumvent, such limitations documented with each API.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: (b) copy and distribute the API, Documentation and Sample Code (and derivative works based on the Sample\n    Code) in object code form as incorporated into an Application (and not on a standalone basis) to End Users\nattribution:\n  required: true\n  text: Each Application will clearly and conspicuously attribute Airspace Link as the source of any data that is\n    based on or derived from data provided by Airspace Link\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: THE TOTAL AGGREGATE LIABILITY OF AIRSPACE LINK AND ITS AFFILIATES TO LICENSEE, ITS AFFILIATES, END USERS\n    OR ANY THIRD PARTY FOR ALL DAMAGES, LOSSES, AND CAUSES OF ACTION ARISING UNDER THESE TERMS, WHETHER IN CONTRACT,\n    TORT (INCLUDING NEGLIGENCE) OR OTHERWISE, WILL\
  \ NOT, UNDER ANY CIRCUMSTANCES, EXCEED ONE THOUSAND DOLLARS ($1,000.00).\ntermination_notice:\n  period: null\n  text: Airspace Link may terminate or suspend your use of the API or Service at any time and without prior notice,\n    for any or no reason\nchange_notice:\n  period: null\n  text: AIRSPACE LINK MAY REVISE THESE TERMS FROM TIME TO TIME AND WILL ALWAYS POST THE MOST CURRENT VERSION AT\n    WWW.AIRSPACELINK.COM.\nrate_or_usage_limits_referenced:\n  text: Airspace Link sets and enforces limits on use of APIs (e.g. limiting the number of API requests that Licensee\n    may make or the number of End Users Licensee may serve), in its sole discretion.\n"
source_yaml_url: https://artifacts.apis.io/airspace-link/terms/airspace-link-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 13 quoted statements, read from Airspace Link's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Drones
- UAS
- Airspace
- Aviation
- LAANC
- UTM
- Geospatial
- Public Safety
- Logistics
---
