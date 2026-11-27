---
api_specs:
- filename: fullenrich-account-api-openapi.yml
  format: yaml
  label: FullEnrich Account API
  slug: fullenrich-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullenrich/openapi/fullenrich-account-api-openapi.yml
- filename: fullenrich-company-api-openapi.yml
  format: yaml
  label: FullEnrich Company API
  slug: fullenrich-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullenrich/openapi/fullenrich-company-api-openapi.yml
- filename: fullenrich-contact-api-openapi.yml
  format: yaml
  label: FullEnrich Contact API
  slug: fullenrich-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullenrich/openapi/fullenrich-contact-api-openapi.yml
- filename: fullenrich-people-api-openapi.yml
  format: yaml
  label: FullEnrich People API
  slug: fullenrich-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullenrich/openapi/fullenrich-people-api-openapi.yml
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
    period: fifteen (15) calendar days
    text: Any substantial modifications to the Contract are communicated to the Client by email or by information via the website or Software, within a period of fifteen (15) calendar days before their effective date.
  effective_date: 'Last updated: 20 Aug 2026'
  governing_law:
    jurisdiction: Delaware, United States
    text: The Contract is subject to Delaware law.
  liability_cap:
    text: FullEnrich's aggregate liability arising out of or related to this Contract under any legal or equitable theory, including breach of contract, tort (including negligence), strict liability, and otherwise shall not exceed the total amounts paid to FullEnrich under this agreement in the twelve (12) months immediately preceding the claim.
  permitted_use:
  - summary: Internal business use via Users
    text: Such use is limited to Client's internal business purposes and the features and functionalities specified in the Quote.
  prohibited_use:
  - summary: Copying or deriving from FullEnrich IP
    text: copy, modify, or create derivative works of any FullEnrich IP, whether in whole or in part
  - summary: Competitive analysis or building a competing service
    text: access or use any FullEnrich IP for purposes of competitive analysis of FullEnrich, the Service or the Software, the development, provision, or use of a competing software service or product
  - summary: Reselling the Software or Service
    text: sell, resell, assign, transfer, distribute, license, sublicence or make available in any way the Software and Service to a third party
  - summary: Reselling Enriched Data
    text: sell, resell, assign, transfer, distribute, license, sublicence or make available, in any way, the Enriched Data to third parties;
  - summary: Sharing account credentials
    text: Users may not share their Account credentials with one another or any third party.
  rate_or_usage_limits_referenced:
    text: Subject to and conditioned on the Client's compliance with these Terms and Conditions, including without limitation any usage limitations set out in the Quote
  redistribution:
    stance: prohibited
    text: sell, resell, assign, transfer, distribute, license, sublicence or make available, in any way, the Enriched Data to third parties;
  termination_notice:
    period: null
    text: For a Monthly Subscription, the opposition is effective on the last day of the current month. For an Annual Subscription, the opposition is effective on the last day of the current engagement year.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: FullEnrich
provenance_date: '2026-11-09'
provider_name: FullEnrich
provider_slug: fullenrich
slug: fullenrich-terms-of-service
source_date: '2026-11-09'
source_filename: fullenrich-terms-of-service.yml
source_heading: Terms of Service
source_page: https://fullenrich.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: FullEnrich\naid: fullenrich\nurl: https://fullenrich.com/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: 'Last updated: 20 Aug 2026'\npermitted_use:\n- summary: Internal business use via Users\n  text: Such use is limited to Client's internal business purposes and the features and functionalities specified\n    in the Quote.\nprohibited_use:\n- summary: Copying or deriving from FullEnrich IP\n  text: copy, modify, or create derivative works of any FullEnrich IP, whether in whole or in part\n- summary: Competitive analysis or building a competing service\n  text: access or use any FullEnrich\
  \ IP for purposes of competitive analysis of FullEnrich, the Service or the Software,\n    the development, provision, or use of a competing software service or product\n- summary: Reselling the Software or Service\n  text: sell, resell, assign, transfer, distribute, license, sublicence or make available in any way the Software\n    and Service to a third party\n- summary: Reselling Enriched Data\n  text: sell, resell, assign, transfer, distribute, license, sublicence or make available, in any way, the Enriched\n    Data to third parties;\n- summary: Sharing account credentials\n  text: Users may not share their Account credentials with one another or any third party.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: sell, resell, assign, transfer, distribute, license, sublicence or make available, in any way, the Enriched\n    Data to third parties;\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction:\
  \ Delaware, United States\n  text: The Contract is subject to Delaware law.\nliability_cap:\n  text: FullEnrich's aggregate liability arising out of or related to this Contract under any legal or equitable\n    theory, including breach of contract, tort (including negligence), strict liability, and otherwise shall not\n    exceed the total amounts paid to FullEnrich under this agreement in the twelve (12) months immediately preceding\n    the claim.\ntermination_notice:\n  period: null\n  text: For a Monthly Subscription, the opposition is effective on the last day of the current month. For an Annual\n    Subscription, the opposition is effective on the last day of the current engagement year.\nchange_notice:\n  period: fifteen (15) calendar days\n  text: Any substantial modifications to the Contract are communicated to the Client by email or by information\n    via the website or Software, within a period of fifteen (15) calendar days before their effective date.\nrate_or_usage_limits_referenced:\n\
  \  text: Subject to and conditioned on the Client's compliance with these Terms and Conditions, including without\n    limitation any usage limitations set out in the Quote\n"
source_yaml_url: https://artifacts.apis.io/fullenrich/terms/fullenrich-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from FullEnrich's own page on 2026-11-09.
synthetic: false
tags:
- B2B Data
- Contact Enrichment
- Email Finder
- Phone Finder
- Waterfall Enrichment
- Sales Intelligence
- People Search
- Company Search
- Reverse Email Lookup
- A2A
- Data Enrichment
---
