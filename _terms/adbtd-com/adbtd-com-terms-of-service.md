---
api_specs:
- filename: adbtd-com-account-api-openapi.yml
  format: yaml
  label: adbtd Account API
  slug: adbtd-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-account-api-openapi.yml
- filename: adbtd-com-check-api-openapi.yml
  format: yaml
  label: adbtd Check API
  slug: adbtd-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-check-api-openapi.yml
- filename: adbtd-com-deliverability-api-openapi.yml
  format: yaml
  label: adbtd Deliverability API
  slug: adbtd-com-deliverability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-deliverability-api-openapi.yml
- filename: adbtd-com-domains-api-openapi.yml
  format: yaml
  label: adbtd Domains API
  slug: adbtd-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-domains-api-openapi.yml
- filename: adbtd-com-ips-api-openapi.yml
  format: yaml
  label: adbtd Ips API
  slug: adbtd-com-ips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-ips-api-openapi.yml
- filename: adbtd-com-mailboxes-api-openapi.yml
  format: yaml
  label: adbtd Mailboxes API
  slug: adbtd-com-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-mailboxes-api-openapi.yml
- filename: adbtd-com-me-api-openapi.yml
  format: yaml
  label: adbtd Me API
  slug: adbtd-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-me-api-openapi.yml
- filename: adbtd-com-messages-api-openapi.yml
  format: yaml
  label: adbtd Messages API
  slug: adbtd-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-messages-api-openapi.yml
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
    period: null
    text: null
  effective_date: '2026-05-03'
  governing_law:
    jurisdiction: France
    text: The present terms shall be governed by, and construed in accordance with, French law.
  liability_cap:
    text: our aggregate liability arising out of or in connection with the service shall be limited to the total amount actually paid by the customer to adbtd during the twelve (12) months preceding the event giving rise to the claim.
  permitted_use:
  - summary: Use of email infrastructure service
    text: The following terms govern your access to and use of the adbtd service.
  prohibited_use:
  - summary: Spam and unsolicited bulk email
    text: to send unsolicited bulk email (commonly referred to as “spam”)
  - summary: Phishing, malware, fraud, harassment
    text: to send phishing communications, malware, fraudulent solicitations, harassing or unlawful content
  - summary: Unauthorized third-party relay
    text: to relay messages through our infrastructure on behalf of any third party without our prior written consent
  - summary: Circumventing rate limits or sending caps
    text: to attempt to circumvent applicable rate limits, reputation safeguards, or per-mailbox sending caps
  rate_or_usage_limits_referenced:
    text: to attempt to circumvent applicable rate limits, reputation safeguards, or per-mailbox sending caps
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: adbtd
provenance_date: '2026-11-09'
provider_name: adbtd
provider_slug: adbtd-com
slug: adbtd-com-terms-of-service
source_date: '2026-11-09'
source_filename: adbtd-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://adbtd.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: adbtd\naid: adbtd-com\nurl: https://adbtd.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: '2026-05-03'\npermitted_use:\n- summary: Use of email infrastructure service\n  text: The following terms govern your access to and use of the adbtd service.\nprohibited_use:\n- summary: Spam and unsolicited bulk email\n  text: to send unsolicited bulk email (commonly referred to as “spam”)\n- summary: Phishing, malware, fraud, harassment\n  text: to send phishing communications, malware, fraudulent solicitations, harassing or unlawful content\n- summary: Unauthorized third-party relay\n  text: to relay messages\
  \ through our infrastructure on behalf of any third party without our prior written consent\n- summary: Circumventing rate limits or sending caps\n  text: to attempt to circumvent applicable rate limits, reputation safeguards, or per-mailbox sending caps\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: France\n  text: The present terms shall be governed by, and construed in accordance with, French law.\nliability_cap:\n  text: our aggregate liability arising out of or in connection with the service shall be limited to the total amount\n    actually paid by the customer to adbtd during the twelve (12) months preceding the event giving rise to the\n    claim.\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: to attempt to circumvent applicable rate limits,\
  \ reputation safeguards, or per-mailbox sending caps\n"
source_yaml_url: https://artifacts.apis.io/adbtd-com/terms/adbtd-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- rate_or_usage_limits_referenced
summary_line: 8 quoted statements, read from adbtd's own page on 2026-11-09.
synthetic: false
tags:
- Email Infrastructure
- SMTP
- IMAP
- Dedicated IP
- Deliverability
- Webhook
- MCP
---
