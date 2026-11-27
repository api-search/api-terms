---
api_specs:
- filename: xing-openapi-generated.yml
  format: yaml
  label: XING API
  slug: xing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xing/openapi/_ae-authored/xing-openapi-generated.yml
claim_count: 14
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: 24 hours
    stance: conditional
    text: However, storage of data is only permitted within 24 hours of the initial retrieval of the data. The Consumer is prohibited from all other forms of data storage, including storage of personal data.
  change_notice:
    period: six (6) weeks
    text: XING will notify the Consumer regarding any modifications to the Terms and Conditions in good time. If the Consumer does not revoke the new Terms and Conditions within six (6) weeks of notification, the modified Terms and Conditions shall be deemed to have been accepted by the Consumer.
  governing_law:
    jurisdiction: Federal Republic of Germany
    text: The law of the Federal Republic of Germany applies to the exclusion of the UN Convention on the International Sale of Goods.
  liability_cap:
    text: If essential contractual obligations (cardinal obligations) are violated, the parties’ liability is limited, according to the scale of the violation, to damages that are reasonably foreseeable at the time the contract is drawn up.
  permitted_use:
  - summary: Limited right to use the API for developing and operating Applications
    text: XING SE & Co. KG grants the Consumer a limited, non-exclusive, non-transferrable, global right to use the XING API for developing, testing, supporting and operating its Application(s)
  prohibited_use:
  - summary: Use beyond the granted rights
    text: The Consumer is expressly prohibited from using the XING API or any data or content retrieved via the XING API for any purpose other than the rights of use set out and granted in these Terms and Conditions.
  - summary: Mass download and bulk data
    text: The XING API may not be used for mass download purposes.
  - summary: Reverse engineering
    text: The Consumer is prohibited from attempting to perform reverse engineering, decompiling or any other methods to acquire the XING API source code unless there are any legal regulations in place that expressly permit or require such attempts.
  - summary: Third-party hosted services
    text: The Consumer is prohibited from using third-party hosted services to access the data, content and services provided by the XING API.
  - summary: User profile databases
    text: The Consumer is prohibited from seting up or saving a database consisting of user profiles and/or so-called XING user social graphs.
  - summary: Marketing use of personal data
    text: The Consumer may not use the personal data (especially email addresses) collated by means of the XING API for its own marketing or advertising purposes
  rate_or_usage_limits_referenced:
    text: There are certain traffic limits for each Application (e.g. number of calls per day). These limits are described in the XING API documentation, which forms an integral part of this agreement.
  redistribution:
    stance: prohibited
    text: The Consumer is prohibited from providing third parties with bulk data, also known as feed.
  termination_notice:
    period: one month
    text: Each contractual party can cancel it at any time with a notice period of one month prior to the end of a month.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: XING
provenance_date: '2026-11-10'
provider_name: XING
provider_slug: xing
slug: xing-terms-of-service
source_date: '2026-11-10'
source_filename: xing-terms-of-service.yml
source_heading: Terms of Service
source_page: https://dev.xing.com/api/terms_and_conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: XING\naid: xing\nurl: https://dev.xing.com/api/terms_and_conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: null\npermitted_use:\n- summary: Limited right to use the API for developing and operating Applications\n  text: XING SE & Co. KG grants the Consumer a limited, non-exclusive, non-transferrable, global right to use the\n    XING API for developing, testing, supporting and operating its Application(s)\nprohibited_use:\n- summary: Use beyond the granted rights\n  text: The Consumer is expressly prohibited from using the XING API or any data or content retrieved via the XING\n \
  \   API for any purpose other than the rights of use set out and granted in these Terms and Conditions.\n- summary: Mass download and bulk data\n  text: The XING API may not be used for mass download purposes.\n- summary: Reverse engineering\n  text: The Consumer is prohibited from attempting to perform reverse engineering, decompiling or any other methods\n    to acquire the XING API source code unless there are any legal regulations in place that expressly permit or\n    require such attempts.\n- summary: Third-party hosted services\n  text: The Consumer is prohibited from using third-party hosted services to access the data, content and services\n    provided by the XING API.\n- summary: User profile databases\n  text: The Consumer is prohibited from seting up or saving a database consisting of user profiles and/or so-called\n    XING user social graphs.\n- summary: Marketing use of personal data\n  text: The Consumer may not use the personal data (especially email addresses) collated\
  \ by means of the XING API\n    for its own marketing or advertising purposes\ncaching:\n  stance: conditional\n  max_duration: 24 hours\n  text: However, storage of data is only permitted within 24 hours of the initial retrieval of the data. The Consumer\n    is prohibited from all other forms of data storage, including storage of personal data.\nredistribution:\n  stance: prohibited\n  text: The Consumer is prohibited from providing third parties with bulk data, also known as feed.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Federal Republic of Germany\n  text: The law of the Federal Republic of Germany applies to the exclusion of the UN Convention on the International\n    Sale of Goods.\nliability_cap:\n  text: If essential contractual obligations (cardinal obligations) are violated, the parties’ liability is limited,\n    according to the scale of the violation, to damages that are reasonably foreseeable at the time the contract\n    is drawn up.\n\
  termination_notice:\n  period: one month\n  text: Each contractual party can cancel it at any time with a notice period of one month prior to the end of a\n    month.\nchange_notice:\n  period: six (6) weeks\n  text: XING will notify the Consumer regarding any modifications to the Terms and Conditions in good time. If the\n    Consumer does not revoke the new Terms and Conditions within six (6) weeks of notification, the modified Terms\n    and Conditions shall be deemed to have been accepted by the Consumer.\nrate_or_usage_limits_referenced:\n  text: There are certain traffic limits for each Application (e.g. number of calls per day). These limits are described\n    in the XING API documentation, which forms an integral part of this agreement.\n"
source_yaml_url: https://artifacts.apis.io/xing/terms/xing-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 14 quoted statements, read from XING's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Networking
- Job
- Recruiters
- Europe
---
