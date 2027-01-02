---
api_specs:
- filename: ibanforge-api-keys-api-openapi.yml
  format: yaml
  label: IBANforge API Keys API
  slug: ibanforge-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibanforge/openapi/ibanforge-api-keys-api-openapi.yml
- filename: ibanforge-bic-api-openapi.yml
  format: yaml
  label: IBANforge BIC API
  slug: ibanforge-bic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibanforge/openapi/ibanforge-bic-api-openapi.yml
- filename: ibanforge-compliance-api-openapi.yml
  format: yaml
  label: IBANforge Compliance API
  slug: ibanforge-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibanforge/openapi/ibanforge-compliance-api-openapi.yml
- filename: ibanforge-credits-api-openapi.yml
  format: yaml
  label: IBANforge Credits API
  slug: ibanforge-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibanforge/openapi/ibanforge-credits-api-openapi.yml
- filename: ibanforge-free-api-openapi.yml
  format: yaml
  label: IBANforge Free API
  slug: ibanforge-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibanforge/openapi/ibanforge-free-api-openapi.yml
- filename: ibanforge-iban-api-openapi.yml
  format: yaml
  label: IBANforge IBAN API
  slug: ibanforge-iban-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibanforge/openapi/ibanforge-iban-api-openapi.yml
- filename: ibanforge-mcp-api-openapi.yml
  format: yaml
  label: IBANforge MCP API
  slug: ibanforge-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibanforge/openapi/ibanforge-mcp-api-openapi.yml
- filename: ibanforge-swiss-clearing-api-openapi.yml
  format: yaml
  label: IBANforge Swiss Clearing API
  slug: ibanforge-swiss-clearing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibanforge/openapi/ibanforge-swiss-clearing-api-openapi.yml
- filename: ibanforge-account-api-openapi.yml
  format: yaml
  label: IBANforge Account API
  slug: ibanforge-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibanforge/openapi/ibanforge-account-api-openapi.yml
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
    period: 30 days' notice
    text: We may update these Terms with 30 days' notice published on this page
  effective_date: October 5, 2026
  governing_law:
    jurisdiction: Switzerland
    text: These Terms are governed by Swiss law , excluding conflict-of-law rules.
  liability_cap:
    text: Our aggregate liability for any claims arising out of the Service is limited to the amounts you paid for the Service in the 12 months preceding the claim.
  permitted_use:
  - summary: Use of API and website under terms
    text: These Terms govern your use of the IBANforge API ( api.ibanforge.com ) and website ( ibanforge.com ), operated by IBANforge
  - summary: Display results with credit
    text: when results obtained on either free step are shown to people (a page, a screen, a document), you display the credit the response carries ("Powered by IBANforge", linked)
  - summary: Free use of API responses in products
    text: API responses may be used freely within your products
  prohibited_use:
  - summary: No bulk extraction for resale
    text: 'You must not: (a) resell raw bulk extracts of the underlying databases, obtained through the Service, as a standalone dataset'
  - summary: No disruption or quota circumvention
    text: (c) attempt to disrupt the Service, circumvent quotas or metering, or probe for vulnerabilities outside a responsible-disclosure context
  - summary: No multiple keys to multiply free volume
    text: (e) create or use multiple keys, accounts or e-mail addresses in order to multiply free volume
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: the underlying databases may not be extracted wholesale through the Service
  termination_notice:
    period: at least 30 days' notice for a free key, and at least six months' notice for the keys of a paying customer
    text: Otherwise we give at least 30 days' notice for a free key, and at least six months' notice for the keys of a paying customer.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: IBANforge
provenance_date: '2026-11-09'
provider_name: IBANforge
provider_slug: ibanforge
slug: ibanforge-terms-of-service
source_date: '2026-11-09'
source_filename: ibanforge-terms-of-service.yml
source_heading: Terms of Service
source_page: https://ibanforge.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: IBANforge\naid: ibanforge\nurl: https://ibanforge.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: October 5, 2026\npermitted_use:\n- summary: Use of API and website under terms\n  text: These Terms govern your use of the IBANforge API ( api.ibanforge.com ) and website ( ibanforge.com ), operated\n    by IBANforge\n- summary: Display results with credit\n  text: when results obtained on either free step are shown to people (a page, a screen, a document), you display\n    the credit the response carries (\"Powered by IBANforge\", linked)\n- summary: Free use of API responses in products\n  text:\
  \ API responses may be used freely within your products\nprohibited_use:\n- summary: No bulk extraction for resale\n  text: 'You must not: (a) resell raw bulk extracts of the underlying databases, obtained through the Service, as\n    a standalone dataset'\n- summary: No disruption or quota circumvention\n  text: (c) attempt to disrupt the Service, circumvent quotas or metering, or probe for vulnerabilities outside\n    a responsible-disclosure context\n- summary: No multiple keys to multiply free volume\n  text: (e) create or use multiple keys, accounts or e-mail addresses in order to multiply free volume\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: the underlying databases may not be extracted wholesale through the Service\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Switzerland\n  text: These Terms are governed by Swiss law , excluding conflict-of-law rules.\nliability_cap:\n  text:\
  \ Our aggregate liability for any claims arising out of the Service is limited to the amounts you paid for\n    the Service in the 12 months preceding the claim.\ntermination_notice:\n  period: at least 30 days' notice for a free key, and at least six months' notice for the keys of a paying customer\n  text: Otherwise we give at least 30 days' notice for a free key, and at least six months' notice for the keys\n    of a paying customer.\nchange_notice:\n  period: 30 days' notice\n  text: We may update these Terms with 30 days' notice published on this page\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/ibanforge/terms/ibanforge-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
summary_line: 11 quoted statements, read from IBANforge's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Compliance
- MCP
- A2A
- IBAN Validation
- BIC
- SEPA
- Sanctions Screening
- Verification of Payee
- Swiss QR-bill
- x402
- Switzerland
---
