---
api_specs:
- filename: nexbid-dev-agent-api-openapi.yml
  format: yaml
  label: nexbid-dev Agent API
  slug: nexbid-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexbid-dev/openapi/nexbid-dev-agent-api-openapi.yml
- filename: nexbid-dev-attribution-api-openapi.yml
  format: yaml
  label: nexbid-dev Attribution API
  slug: nexbid-dev-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexbid-dev/openapi/nexbid-dev-attribution-api-openapi.yml
- filename: nexbid-dev-discovery-api-openapi.yml
  format: yaml
  label: nexbid-dev Discovery API
  slug: nexbid-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexbid-dev/openapi/nexbid-dev-discovery-api-openapi.yml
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
    text: Material changes will be communicated on the website. Continued use of the Service after changes constitutes acceptance of the new Terms.
  effective_date: 'Last updated: 2026-02-22'
  governing_law:
    jurisdiction: Switzerland (Zug place of jurisdiction)
    text: Swiss law applies exclusively, excluding conflict of laws rules and the UN Convention on Contracts for the International Sale of Goods (CISG). The place of jurisdiction is Zug, Switzerland.
  liability_cap:
    text: In any case, liability is limited to the amount the user has paid for the use of the Service in the last 12 months.
  permitted_use:
  - summary: Discovery API use
    text: The API may only be used for contextual URL analysis.
  - summary: Lawful use of the Service
    text: The use of the Service is permitted only for lawful purposes.
  prohibited_use:
  - summary: Transmitting personal data via API
    text: Transmit personal data through the API
  - summary: Overloading or unauthorized scraping
    text: Intentionally overload the infrastructure (DDoS, unauthorized scraping)
  - summary: Sharing credentials
    text: Share API keys or access credentials with third parties
  - summary: Circumventing security
    text: Circumvent or tamper with security mechanisms
  rate_or_usage_limits_referenced:
    text: Rate limits apply as specified in the current API documentation.
  redistribution:
    stance: prohibited
    text: Unauthorized use, reproduction, or distribution is prohibited.
  termination_notice:
    period: without notice
    text: The usage agreement is concluded for an indefinite period and may be terminated by either party at any time without notice.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: nexbid-dev
provenance_date: '2026-11-10'
provider_name: nexbid-dev
provider_slug: nexbid-dev
slug: nexbid-dev-terms-of-service
source_date: '2026-11-10'
source_filename: nexbid-dev-terms-of-service.yml
source_heading: Terms of Service
source_page: https://nexbid.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: nexbid-dev\naid: nexbid-dev\nurl: https://nexbid.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: 2026-02-22'\npermitted_use:\n- summary: Discovery API use\n  text: The API may only be used for contextual URL analysis.\n- summary: Lawful use of the Service\n  text: The use of the Service is permitted only for lawful purposes.\nprohibited_use:\n- summary: Transmitting personal data via API\n  text: Transmit personal data through the API\n- summary: Overloading or unauthorized scraping\n  text: Intentionally overload the infrastructure (DDoS, unauthorized scraping)\n- summary: Sharing credentials\n\
  \  text: Share API keys or access credentials with third parties\n- summary: Circumventing security\n  text: Circumvent or tamper with security mechanisms\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: Unauthorized use, reproduction, or distribution is prohibited.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Switzerland (Zug place of jurisdiction)\n  text: Swiss law applies exclusively, excluding conflict of laws rules and the UN Convention on Contracts for the\n    International Sale of Goods (CISG). The place of jurisdiction is Zug, Switzerland.\nliability_cap:\n  text: In any case, liability is limited to the amount the user has paid for the use of the Service in the last\n    12 months.\ntermination_notice:\n  period: without notice\n  text: The usage agreement is concluded for an indefinite period and may be terminated by either party at any time\n    without notice.\nchange_notice:\n\
  \  period: null\n  text: Material changes will be communicated on the website. Continued use of the Service after changes constitutes\n    acceptance of the new Terms.\nrate_or_usage_limits_referenced:\n  text: Rate limits apply as specified in the current API documentation.\n"
source_yaml_url: https://artifacts.apis.io/nexbid-dev/terms/nexbid-dev-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from nexbid-dev's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Commerce
- Advertising
- Switzerland
- Open Source
---
