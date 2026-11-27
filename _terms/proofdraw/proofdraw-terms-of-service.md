---
api_specs:
- filename: proofdraw-account-api-openapi.yml
  format: yaml
  label: ProofDraw Account API
  slug: proofdraw-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofdraw/openapi/proofdraw-account-api-openapi.yml
- filename: proofdraw-auth-api-openapi.yml
  format: yaml
  label: ProofDraw Auth API
  slug: proofdraw-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofdraw/openapi/proofdraw-auth-api-openapi.yml
- filename: proofdraw-draws-api-openapi.yml
  format: yaml
  label: ProofDraw Draws API
  slug: proofdraw-draws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofdraw/openapi/proofdraw-draws-api-openapi.yml
- filename: proofdraw-system-api-openapi.yml
  format: yaml
  label: ProofDraw System API
  slug: proofdraw-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofdraw/openapi/proofdraw-system-api-openapi.yml
- filename: proofdraw-verification-api-openapi.yml
  format: yaml
  label: ProofDraw Verification API
  slug: proofdraw-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofdraw/openapi/proofdraw-verification-api-openapi.yml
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
    period: at least fifteen (15) days
    text: Material changes will take effect at least fifteen (15) days after we post them, except changes required by law or that benefit you, which may take effect immediately.
  effective_date: '2026-07-13'
  governing_law:
    jurisdiction: Michigan, United States
    text: These Terms and any dispute arising out of or relating to them or the Service are governed by the laws of the State of Michigan, United States, without regard to its conflict-of-laws principles.
  liability_cap:
    source: https://github.com/proofdraw/verifier/blob/main/LICENSE
    text: IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE
  permitted_use:
  - summary: Run verifiable random draws via the Service
    text: ProofDraw is an API-first platform for producing cryptographically verifiable random selections (draws, raffles, giveaways, sweepstakes, audit picks, and similar).
  - source: https://github.com/proofdraw/verifier/blob/main/LICENSE
    summary: use, copy, modify, merge, publish, distribute, sublicense, sell
    text: the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software
  prohibited_use:
  - summary: Unlawful lotteries or gambling
    text: Conduct any lottery, contest, sweepstakes, drawing, or promotion that violates applicable law in any jurisdiction where entrants reside or where the draw is promoted
  - summary: Personal identifiers as ticket IDs
    text: Include personally identifying information (such as full names, email addresses, phone numbers, or government IDs) as ticket identifiers, since those values are written to a permanent public list
  - summary: Reverse engineering
    text: Reverse engineer, decompile, or interfere with the Service except to the extent that applicable law expressly permits
  - summary: Spam, phishing, malware
    text: Use the Service to send spam, conduct phishing, or distribute malware
  - summary: Sharing or reselling accounts
    text: You may not share, sublicense, or resell your account or API keys.
  rate_or_usage_limits_referenced:
    text: You may not create multiple accounts to evade rate limits, tier caps, or suspensions.
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: We may suspend or terminate your access to the Service at any time, with or without notice
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: ProofDraw
provenance_date: '2026-11-10'
provider_name: ProofDraw
provider_slug: proofdraw
slug: proofdraw-terms-of-service
source_date: '2026-11-10'
source_filename: proofdraw-terms-of-service.yml
source_heading: Terms of Service
source_page: https://proofdraw.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: ProofDraw\naid: proofdraw\nurl: https://proofdraw.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://github.com/proofdraw/verifier/blob/main/LICENSE\n  - https://proofdraw.com/terms\neffective_date: '2026-07-13'\npermitted_use:\n- summary: Run verifiable random draws via the Service\n  text: ProofDraw is an API-first platform for producing cryptographically verifiable random selections (draws,\n    raffles, giveaways, sweepstakes, audit picks, and similar).\n- summary: use, copy, modify, merge, publish, distribute, sublicense, sell\n  text: the rights to use, copy, modify, merge, publish, distribute,\
  \ sublicense, and/or sell copies of the Software\n  source: https://github.com/proofdraw/verifier/blob/main/LICENSE\nprohibited_use:\n- summary: Unlawful lotteries or gambling\n  text: Conduct any lottery, contest, sweepstakes, drawing, or promotion that violates applicable law in any jurisdiction\n    where entrants reside or where the draw is promoted\n- summary: Personal identifiers as ticket IDs\n  text: Include personally identifying information (such as full names, email addresses, phone numbers, or government\n    IDs) as ticket identifiers, since those values are written to a permanent public list\n- summary: Reverse engineering\n  text: Reverse engineer, decompile, or interfere with the Service except to the extent that applicable law expressly\n    permits\n- summary: Spam, phishing, malware\n  text: Use the Service to send spam, conduct phishing, or distribute malware\n- summary: Sharing or reselling accounts\n  text: You may not share, sublicense, or resell your account or\
  \ API keys.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Michigan, United States\n  text: These Terms and any dispute arising out of or relating to them or the Service are governed by the laws of\n    the State of Michigan, United States, without regard to its conflict-of-laws principles.\nliability_cap:\n  text: IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,\n    WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE\n  source: https://github.com/proofdraw/verifier/blob/main/LICENSE\ntermination_notice:\n  period: null\n  text: We may suspend or terminate your access to the Service at any time, with or without notice\nchange_notice:\n  period: at least fifteen (15) days\n  text: Material changes will take effect at least fifteen (15) days after we post them, except changes required\n\
  \    by law or that benefit you, which may take effect immediately.\nrate_or_usage_limits_referenced:\n  text: You may not create multiple accounts to evade rate limits, tier caps, or suspensions.\n"
source_yaml_url: https://artifacts.apis.io/proofdraw/terms/proofdraw-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from ProofDraw's own page on 2026-11-10.
synthetic: false
tags:
- Randomness
- Provably Fair
- Drand
- Verifiable Randomness
- Cryptography
- raffle
- Giveaways
- Sweepstakes
- Lottery
- Verification
- Webhook
- REST API
---
