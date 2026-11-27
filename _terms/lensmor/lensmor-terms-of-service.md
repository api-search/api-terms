---
api_specs:
- filename: lensmor-actions-api-openapi.yml
  format: yaml
  label: Lensmor Actions API
  slug: lensmor-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lensmor/openapi/lensmor-actions-api-openapi.yml
- filename: lensmor-contacts-api-openapi.yml
  format: yaml
  label: Lensmor Contacts API
  slug: lensmor-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lensmor/openapi/lensmor-contacts-api-openapi.yml
- filename: lensmor-credits-api-openapi.yml
  format: yaml
  label: Lensmor Credits API
  slug: lensmor-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lensmor/openapi/lensmor-credits-api-openapi.yml
- filename: lensmor-events-api-openapi.yml
  format: yaml
  label: Lensmor Events API
  slug: lensmor-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lensmor/openapi/lensmor-events-api-openapi.yml
- filename: lensmor-exhibitors-api-openapi.yml
  format: yaml
  label: Lensmor Exhibitors API
  slug: lensmor-exhibitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lensmor/openapi/lensmor-exhibitors-api-openapi.yml
- filename: lensmor-personnel-api-openapi.yml
  format: yaml
  label: Lensmor Personnel API
  slug: lensmor-personnel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lensmor/openapi/lensmor-personnel-api-openapi.yml
- filename: lensmor-profile-matching-api-openapi.yml
  format: yaml
  label: Lensmor Profile Matching API
  slug: lensmor-profile-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lensmor/openapi/lensmor-profile-matching-api-openapi.yml
claim_count: 12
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
    text: null
  effective_date: August 14, 2026
  governing_law:
    jurisdiction: Singapore
    text: These Terms are governed by the laws of the Republic of Singapore.
  liability_cap:
    text: OUR TOTAL CUMULATIVE LIABILITY FOR ANY CLAIMS ARISING OUT OF THESE TERMS SHALL BE LIMITED TO THE AMOUNT YOU ACTUALLY PAID TO US IN THE TWELVE (12) MONTHS PRECEDING THE CLAIM.
  permitted_use:
  - summary: Internal CRM and AI agent integration via API
    text: You may use our live API to integrate Lensmor data into your internal CRMs (e.g., Salesforce and HubSpot) or internal AI agents.
  - summary: Internal business use of enrichment results
    text: Subject to applicable law and any provider restrictions, you may use Enrichment Results for your internal business purposes.
  prohibited_use:
  - summary: Competing products, reselling raw data, public exposure
    text: You may not use the API to build a competing data product, resell the raw data, or expose our data publicly without our written consent.
  - summary: Reselling data
    text: Sell, rent, or lease the data obtained from Lensmor to third parties.
  - summary: Scraping dashboard
    text: Use bots to scrape data from our dashboard.
  - summary: Spam
    text: Use retrieved email addresses to send unsolicited spam in violation of CAN-SPAM, GDPR, or other anti-spam laws.
  - summary: Circumventing rate limits
    text: Attempts to circumvent these limits (e.g., via IP rotation) constitutes a material breach of these Terms.
  rate_or_usage_limits_referenced:
    text: We strictly enforce API rate limits.
  redistribution:
    stance: prohibited
    text: You may not use the API to build a competing data product, resell the raw data, or expose our data publicly without our written consent.
  termination_notice:
    period: null
    text: 'We may suspend or terminate your access immediately, without notice, if we suspect: Violation of these Terms (especially Section 6).'
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Lensmor
provenance_date: '2026-11-09'
provider_name: Lensmor
provider_slug: lensmor
slug: lensmor-terms-of-service
source_date: '2026-11-09'
source_filename: lensmor-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.lensmor.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Lensmor\naid: lensmor\nurl: https://www.lensmor.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: August 14, 2026\npermitted_use:\n- summary: Internal CRM and AI agent integration via API\n  text: You may use our live API to integrate Lensmor data into your internal CRMs (e.g., Salesforce and HubSpot)\n    or internal AI agents.\n- summary: Internal business use of enrichment results\n  text: Subject to applicable law and any provider restrictions, you may use Enrichment Results for your internal\n    business purposes.\nprohibited_use:\n- summary: Competing products, reselling raw data, public exposure\n\
  \  text: You may not use the API to build a competing data product, resell the raw data, or expose our data publicly\n    without our written consent.\n- summary: Reselling data\n  text: Sell, rent, or lease the data obtained from Lensmor to third parties.\n- summary: Scraping dashboard\n  text: Use bots to scrape data from our dashboard.\n- summary: Spam\n  text: Use retrieved email addresses to send unsolicited spam in violation of CAN-SPAM, GDPR, or other anti-spam\n    laws.\n- summary: Circumventing rate limits\n  text: Attempts to circumvent these limits (e.g., via IP rotation) constitutes a material breach of these Terms.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: You may not use the API to build a competing data product, resell the raw data, or expose our data publicly\n    without our written consent.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Singapore\n  text: These Terms\
  \ are governed by the laws of the Republic of Singapore.\nliability_cap:\n  text: OUR TOTAL CUMULATIVE LIABILITY FOR ANY CLAIMS ARISING OUT OF THESE TERMS SHALL BE LIMITED TO THE AMOUNT\n    YOU ACTUALLY PAID TO US IN THE TWELVE (12) MONTHS PRECEDING THE CLAIM.\ntermination_notice:\n  period: null\n  text: 'We may suspend or terminate your access immediately, without notice, if we suspect: Violation of these\n    Terms (especially Section 6).'\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: We strictly enforce API rate limits.\n"
source_yaml_url: https://artifacts.apis.io/lensmor/terms/lensmor-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from Lensmor's own page on 2026-11-09.
synthetic: false
tags:
- Event Intelligence
- B2B
- Software-as-a-Service
- Lead Generation
- Trade Shows
---
