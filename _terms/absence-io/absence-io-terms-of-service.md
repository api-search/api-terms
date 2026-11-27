---
api_specs:
- filename: absence-io-absences-api-openapi.yml
  format: yaml
  label: Absence.io Absences API
  slug: absence-io-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absence-io/openapi/absence-io-absences-api-openapi.yml
- filename: absence-io-allowances-api-openapi.yml
  format: yaml
  label: Absence.io Allowances API
  slug: absence-io-allowances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absence-io/openapi/absence-io-allowances-api-openapi.yml
- filename: absence-io-departments-api-openapi.yml
  format: yaml
  label: Absence.io Departments API
  slug: absence-io-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absence-io/openapi/absence-io-departments-api-openapi.yml
- filename: absence-io-locations-api-openapi.yml
  format: yaml
  label: Absence.io Locations API
  slug: absence-io-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absence-io/openapi/absence-io-locations-api-openapi.yml
- filename: absence-io-reason-types-api-openapi.yml
  format: yaml
  label: Absence.io Reason Types API
  slug: absence-io-reason-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absence-io/openapi/absence-io-reason-types-api-openapi.yml
- filename: absence-io-timespans-api-openapi.yml
  format: yaml
  label: Absence.io Timespans API
  slug: absence-io-timespans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absence-io/openapi/absence-io-timespans-api-openapi.yml
- filename: absence-io-users-api-openapi.yml
  format: yaml
  label: Absence.io Users API
  slug: absence-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absence-io/openapi/absence-io-users-api-openapi.yml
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
    period: four weeks
    text: Changes or supplements to the Terms and Conditions shall be communicated to the Customer by email to the email address specified by the Customer no later than four weeks before said changes or supplements are due to come into force.
  governing_law:
    jurisdiction: Germany
    text: This Contract shall be governed exclusively by German law under exclusion of the UN Convention on Contracts for the International Sale of Goods.
  liability_cap:
    text: null
  permitted_use:
  - summary: Limited right of use of the Software
    text: absence.io shall grant the Customer a simple, non-sublicensable and non-transferable right of use which is subject to the following provisions and limited in time to the term of the Contract.
  prohibited_use:
  - summary: No surrendering use or access by third parties
    text: Surrendering use of or making the services available to third parties, as well as their use by third parties, including affiliated companies in the sense of Section 15 et seq. of the German Stock Corporation Act (AktG), is prohibited.
  - summary: Misuse of the service
    text: The Customer may not misuse absence.io, in particular by publishing or disseminating illegal, defamatory or clearly pornographic or otherwise offensive content, or by using technical tools or methods which adversely affect or could adversely affect the operability of absence.io.
  rate_or_usage_limits_referenced:
    text: The calculation basis shall be the number of users.
  redistribution:
    stance: prohibited
    text: Surrendering use of or making the services available to third parties, as well as their use by third parties, including affiliated companies in the sense of Section 15 et seq. of the German Stock Corporation Act (AktG), is prohibited.
  termination_notice:
    period: four weeks
    text: Termination must be effected in due time in writing or online at least four weeks before the end of the contract term.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Absence.io
provenance_date: '2026-11-09'
provider_name: Absence.io
provider_slug: absence-io
slug: absence-io-terms-of-service
source_date: '2026-11-09'
source_filename: absence-io-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.absence.io/en/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Absence.io\naid: absence-io\nurl: https://www.absence.io/en/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Limited right of use of the Software\n  text: absence.io shall grant the Customer a simple, non-sublicensable and non-transferable right of use which\n    is subject to the following provisions and limited in time to the term of the Contract.\nprohibited_use:\n- summary: No surrendering use or access by third parties\n  text: Surrendering use of or making the services available to third parties, as well as their use by third parties,\n    including\
  \ affiliated companies in the sense of Section 15 et seq. of the German Stock Corporation Act (AktG),\n    is prohibited.\n- summary: Misuse of the service\n  text: The Customer may not misuse absence.io, in particular by publishing or disseminating illegal, defamatory\n    or clearly pornographic or otherwise offensive content, or by using technical tools or methods which adversely\n    affect or could adversely affect the operability of absence.io.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: Surrendering use of or making the services available to third parties, as well as their use by third parties,\n    including affiliated companies in the sense of Section 15 et seq. of the German Stock Corporation Act (AktG),\n    is prohibited.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Germany\n  text: This Contract shall be governed exclusively by German law under exclusion of the UN Convention\
  \ on Contracts\n    for the International Sale of Goods.\nliability_cap:\n  text: null\ntermination_notice:\n  period: four weeks\n  text: Termination must be effected in due time in writing or online at least four weeks before the end of the\n    contract term.\nchange_notice:\n  period: four weeks\n  text: Changes or supplements to the Terms and Conditions shall be communicated to the Customer by email to the\n    email address specified by the Customer no later than four weeks before said changes or supplements are due\n    to come into force.\nrate_or_usage_limits_referenced:\n  text: The calculation basis shall be the number of users.\n"
source_yaml_url: https://artifacts.apis.io/absence-io/terms/absence-io-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 8 quoted statements, read from Absence.io's own page on 2026-11-09.
synthetic: false
tags:
- Absences
- Employees
- Leave Management
- Human Resources
---
