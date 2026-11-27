---
claim_count: 15
description: ''
doc:
  attribution:
    required: true
    text: keep the attribution text of every Source the Data came from, of every Dataset you use, of the Port references where you use port names or positions, and of each sanctions list whose entries you use.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: 30 days
    text: We email you about material changes at least 30 days before they take effect
  effective_date: 'Effective date: 15 October 2026. Last updated 8 November 2026.'
  governing_law:
    jurisdiction: Republic of Türkiye
    text: These terms, and any dispute or claim arising out of or in connection with them, are governed by the laws of the Republic of Türkiye.
  liability_cap:
    text: is limited to the greater of USD 100 and the fees paid for your account, through Paddle or under a written agreement with us, in the 12 months before the event that gave rise to the claim.
  permitted_use:
  - summary: Business use of accounts and paid plans
    text: Accounts, API keys, paid plans and credit packs are for business use only.
  - summary: Licence to use Data and Datasets
    text: we grant you a non-exclusive, non-transferable licence to use the Data and the Datasets you receive through the Service, including in your own products and services and for commercial purposes.
  - summary: Use in own products and customer extracts
    text: Using the Data in your own products and services, including through service providers working for you under your responsibility, showing it to your customers and giving them reasonable extracts that are incidental to a product or service you provide to them, is allowed.
  prohibited_use:
  - summary: Resale or bulk redistribution without agreement
    text: without a separate written Redistribution Agreement with us, resell the Data, or make it available to others, in raw or bulk form
  - summary: Reselling access to the Service
    text: resell, rent or sublicense access to the Service;
  - summary: Automated account creation and scraping
    text: create accounts by automated means or scrape the dashboard, the live map or the coverage map;
  - summary: Identifying or tracking private persons
    text: use the Data to identify, profile, monitor or track private persons, for example by linking vessel identifiers with owner, crew or passenger information, unless you have a legal basis and comply with data protection law and the Source licences.
  - summary: Navigation or safety-of-life use
    text: use the Service or the Data for navigation or any other safety-of-life purpose (section 11);
  rate_or_usage_limits_referenced:
    text: The limits of each plan (credits per month, requests per second, history depth, area query size, rows per page and whether it includes live Data), how many credits each kind of response uses, and credit packs are published in the pricing section and the API reference
  redistribution:
    stance: conditional
    text: without a separate written Redistribution Agreement with us, resell the Data, or make it available to others, in raw or bulk form, provide it to third parties as a continuous feed
  termination_notice:
    period: 30 days
    text: We may end these terms for convenience with at least 30 days' notice by email
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: AIS Trail
provenance_date: '2026-11-09'
provider_name: AIS Trail
provider_slug: aistrail-com
slug: aistrail-com-terms-of-service
source_date: '2026-11-09'
source_filename: aistrail-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://aistrail.com/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: AIS Trail\naid: aistrail-com\nurl: https://aistrail.com/legal/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Effective date: 15 October 2026. Last updated 8 November 2026.'\npermitted_use:\n- summary: Business use of accounts and paid plans\n  text: Accounts, API keys, paid plans and credit packs are for business use only.\n- summary: Licence to use Data and Datasets\n  text: we grant you a non-exclusive, non-transferable licence to use the Data and the Datasets you receive through\n    the Service, including in your own products and services and for commercial purposes.\n- summary: Use in own products\
  \ and customer extracts\n  text: Using the Data in your own products and services, including through service providers working for you under\n    your responsibility, showing it to your customers and giving them reasonable extracts that are incidental to\n    a product or service you provide to them, is allowed.\nprohibited_use:\n- summary: Resale or bulk redistribution without agreement\n  text: without a separate written Redistribution Agreement with us, resell the Data, or make it available to others,\n    in raw or bulk form\n- summary: Reselling access to the Service\n  text: resell, rent or sublicense access to the Service;\n- summary: Automated account creation and scraping\n  text: create accounts by automated means or scrape the dashboard, the live map or the coverage map;\n- summary: Identifying or tracking private persons\n  text: use the Data to identify, profile, monitor or track private persons, for example by linking vessel identifiers\n    with owner, crew or passenger\
  \ information, unless you have a legal basis and comply with data protection law\n    and the Source licences.\n- summary: Navigation or safety-of-life use\n  text: use the Service or the Data for navigation or any other safety-of-life purpose (section 11);\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: without a separate written Redistribution Agreement with us, resell the Data, or make it available to others,\n    in raw or bulk form, provide it to third parties as a continuous feed\nattribution:\n  required: true\n  text: keep the attribution text of every Source the Data came from, of every Dataset you use, of the Port references\n    where you use port names or positions, and of each sanctions list whose entries you use.\ngoverning_law:\n  jurisdiction: Republic of Türkiye\n  text: These terms, and any dispute or claim arising out of or in connection with them, are governed by the laws\n    of the Republic of Türkiye.\n\
  liability_cap:\n  text: is limited to the greater of USD 100 and the fees paid for your account, through Paddle or under a written\n    agreement with us, in the 12 months before the event that gave rise to the claim.\ntermination_notice:\n  period: 30 days\n  text: We may end these terms for convenience with at least 30 days' notice by email\nchange_notice:\n  period: 30 days\n  text: We email you about material changes at least 30 days before they take effect\nrate_or_usage_limits_referenced:\n  text: The limits of each plan (credits per month, requests per second, history depth, area query size, rows per\n    page and whether it includes live Data), how many credits each kind of response uses, and credit packs are published\n    in the pricing section and the API reference\n"
source_yaml_url: https://artifacts.apis.io/aistrail-com/terms/aistrail-com-terms-of-service.yml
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
summary_line: 15 quoted statements, read from AIS Trail's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Maritime
- AIS
- Data
- Real-Time
---
