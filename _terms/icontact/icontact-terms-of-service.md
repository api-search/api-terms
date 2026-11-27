---
api_specs:
- filename: icontact-webhooks-asyncapi.yml
  format: yaml
  label: iContact REST API
  slug: rest-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/icontact/asyncapi/icontact-webhooks-asyncapi.yml
claim_count: 11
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
    text: From time to time, iContact may modify the terms and conditions set forth in this Agreement and/or in the Policies. All such changes shall become effective once posted on the Site
  effective_date: 'Effective date: August 1, 2025'
  governing_law:
    jurisdiction: New York
    text: This Agreement will be governed by the laws of the State of New York as applied to agreements entered into and performed entirely within the State of New York
  liability_cap:
    text: IN NO EVENT WILL iCONTACT OR ANY REPRESENTATIVE’S TOTAL CUMULATIVE LIABILITY TO CUSTOMER OR ANY OTHER PARTY FOR CLAIMS, LOSSES, OR DAMAGES OF ANY KIND, WHETHER BASED ON CONTRACT, TORT, NEGLIGENCE, INDEMNITY OR OTHERWISE, ARISING OUT OF OR RELATED IN ANY WAY TO THIS AGREEMENT, THE SERVICE, OR THE PROFESSIONAL SERVICES, EXCEED THE ACTUAL FEES CUSTOMER PAID TO iCONTACT FOR THE SERVICE DURING THE TWELVE (12) MONTH PERIOD ENDING ON THE DATE OF THE CAUSE OF ACTION GIVING RISE TO THE CLAIM, LOSS, OR DAMAGE.
  permitted_use:
  - summary: Internal business purposes only
    text: Customer agrees it will only use the Service for Customer’s own internal business purposes.
  prohibited_use:
  - summary: Spam and unsolicited messages
    text: (i) send spam or otherwise duplicative or unsolicited messages in violation of applicable laws;
  - summary: Messaging purchased lists
    text: (iii) send messages to any purchased (email) lists, purchased distribution lists, purchased newsgroups, or purchased email addresses;
  - summary: Prohibited content and commerce
    text: 'iContact expressly prohibits the use of iContact’s website, software or services by any party that engages in, or posts on its website content that relates to, the provision, distribution, display, performance, solicitation, disclosure and/or sale or rent of (as applicable) any of the following (“Prohibited Content”): pornography, adult entertainment, nudity, prostitution or escort services; online gambling;'
  - summary: Reverse engineering and modification of Software
    text: (ii) modify, translate, reverse engineer, decompile or disassemble the Software for any purpose, including, without limitation, the creation of derivative works or similar products;
  rate_or_usage_limits_referenced:
    text: The total number of emails per month that may be sent by Customer who has Subscriber Limits cannot exceed six (6) times the Subscriber Limits.
  redistribution:
    stance: prohibited
    text: Customer agrees that content provided to Customer through the use of the Monitoring Service will not be resold, republished or otherwise systematically distributed to third parties in any form, including but not limited to via an intranet, extranet or internet site.
  termination_notice:
    period: immediately
    text: iContact may terminate this Agreement immediately effective upon delivery to Customer of notice thereof.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: iContact
provenance_date: '2026-11-09'
provider_name: iContact
provider_slug: icontact
slug: icontact-terms-of-service
source_date: '2026-11-09'
source_filename: icontact-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.icontact.com/legal/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: iContact\naid: icontact\nurl: https://www.icontact.com/legal/terms-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Effective date: August 1, 2025'\npermitted_use:\n- summary: Internal business purposes only\n  text: Customer agrees it will only use the Service for Customer’s own internal business purposes.\nprohibited_use:\n- summary: Spam and unsolicited messages\n  text: (i) send spam or otherwise duplicative or unsolicited messages in violation of applicable laws;\n- summary: Messaging purchased lists\n  text: (iii) send messages to any purchased (email) lists, purchased distribution lists, purchased\
  \ newsgroups,\n    or purchased email addresses;\n- summary: Prohibited content and commerce\n  text: 'iContact expressly prohibits the use of iContact’s website, software or services by any party that engages\n    in, or posts on its website content that relates to, the provision, distribution, display, performance, solicitation,\n    disclosure and/or sale or rent of (as applicable) any of the following (“Prohibited Content”): pornography,\n    adult entertainment, nudity, prostitution or escort services; online gambling;'\n- summary: Reverse engineering and modification of Software\n  text: (ii) modify, translate, reverse engineer, decompile or disassemble the Software for any purpose, including,\n    without limitation, the creation of derivative works or similar products;\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: Customer agrees that content provided to Customer through the use of the Monitoring Service will not\
  \ be\n    resold, republished or otherwise systematically distributed to third parties in any form, including but not\n    limited to via an intranet, extranet or internet site.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: New York\n  text: This Agreement will be governed by the laws of the State of New York as applied to agreements entered into\n    and performed entirely within the State of New York\nliability_cap:\n  text: IN NO EVENT WILL iCONTACT OR ANY REPRESENTATIVE’S TOTAL CUMULATIVE LIABILITY TO CUSTOMER OR ANY OTHER PARTY\n    FOR CLAIMS, LOSSES, OR DAMAGES OF ANY KIND, WHETHER BASED ON CONTRACT, TORT, NEGLIGENCE, INDEMNITY OR OTHERWISE,\n    ARISING OUT OF OR RELATED IN ANY WAY TO THIS AGREEMENT, THE SERVICE, OR THE PROFESSIONAL SERVICES, EXCEED THE\n    ACTUAL FEES CUSTOMER PAID TO iCONTACT FOR THE SERVICE DURING THE TWELVE (12) MONTH PERIOD ENDING ON THE DATE\n    OF THE CAUSE OF ACTION GIVING RISE TO THE CLAIM, LOSS, OR DAMAGE.\ntermination_notice:\n\
  \  period: immediately\n  text: iContact may terminate this Agreement immediately effective upon delivery to Customer of notice thereof.\nchange_notice:\n  period: null\n  text: From time to time, iContact may modify the terms and conditions set forth in this Agreement and/or in the\n    Policies. All such changes shall become effective once posted on the Site\nrate_or_usage_limits_referenced:\n  text: The total number of emails per month that may be sent by Customer who has Subscriber Limits cannot exceed\n    six (6) times the Subscriber Limits.\n"
source_yaml_url: https://artifacts.apis.io/icontact/terms/icontact-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from iContact's own page on 2026-11-09.
synthetic: false
tags:
- Email Marketing
- Marketing Automation
- Campaigns
- Contacts
- List
- Segments
- Webhook
- Email Deliverability
- Small Business
---
