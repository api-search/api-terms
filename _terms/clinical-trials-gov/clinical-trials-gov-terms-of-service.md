---
api_specs:
- filename: clinical-trials-gov-stats-api-openapi.yml
  format: yaml
  label: ClinicalTrials.gov Stats API
  slug: clinical-trials-gov-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clinical-trials-gov/openapi/clinical-trials-gov-stats-api-openapi.yml
- filename: clinical-trials-gov-studies-api-openapi.yml
  format: yaml
  label: ClinicalTrials.gov Studies API
  slug: clinical-trials-gov-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clinical-trials-gov/openapi/clinical-trials-gov-studies-api-openapi.yml
- filename: clinical-trials-gov-version-api-openapi.yml
  format: yaml
  label: ClinicalTrials.gov Version API
  slug: clinical-trials-gov-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clinical-trials-gov/openapi/clinical-trials-gov-version-api-openapi.yml
claim_count: 7
description: ''
doc:
  attribution:
    required: true
    text: Attribute the source of the data as ClinicalTrials.gov
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: null
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    text: assume no liability for any party's use, or the results of such use, of any part of the database.
  permitted_use:
  - summary: Free access to data
    text: ClinicalTrials.gov data are available to all requesters, both within and outside the United States, at no charge.
  prohibited_use:
  - summary: No proprietary claims over database
    text: You shall not assert any proprietary rights to any portion of the database, or represent the database or any part thereof to anyone as other than a United States Government database.
  - summary: No marketing use of extracted emails
    text: You shall not use any email addresses extracted from our database for marketing or other promotional purposes.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: conditional
    text: 'In any publication or distribution of these data, you should:'
  termination_notice:
    period: null
    text: These terms and conditions are in effect as long as the user retains any of the data obtained from ClinicalTrials.gov.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: ClinicalTrials.gov
provenance_date: '2026-11-09'
provider_name: ClinicalTrials.gov
provider_slug: clinical-trials-gov
slug: clinical-trials-gov-terms-of-service
source_date: '2026-11-09'
source_filename: clinical-trials-gov-terms-of-service.yml
source_heading: Terms of Service
source_page: https://clinicaltrials.gov/about-site/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: ClinicalTrials.gov\naid: clinical-trials-gov\nurl: https://clinicaltrials.gov/about-site/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Free access to data\n  text: ClinicalTrials.gov data are available to all requesters, both within and outside the United States, at no\n    charge.\nprohibited_use:\n- summary: No proprietary claims over database\n  text: You shall not assert any proprietary rights to any portion of the database, or represent the database or\n    any part thereof to anyone as other than a United States Government database.\n- summary: No marketing\
  \ use of extracted emails\n  text: You shall not use any email addresses extracted from our database for marketing or other promotional purposes.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: 'In any publication or distribution of these data, you should:'\nattribution:\n  required: true\n  text: Attribute the source of the data as ClinicalTrials.gov\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: assume no liability for any party's use, or the results of such use, of any part of the database.\ntermination_notice:\n  period: null\n  text: These terms and conditions are in effect as long as the user retains any of the data obtained from ClinicalTrials.gov.\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/clinical-trials-gov/terms/clinical-trials-gov-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- liability_cap
- termination_notice
summary_line: 7 quoted statements, read from ClinicalTrials.gov's own page on 2026-11-09.
synthetic: false
tags:
- Clinical Trials
- Government
- Health
- NIH
- Open Data
- Public Health
- Research
---
