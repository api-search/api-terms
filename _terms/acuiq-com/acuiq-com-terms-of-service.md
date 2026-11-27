---
api_specs:
- filename: acuiq-com-checkout-api-openapi.yml
  format: yaml
  label: AcuiQ Checkout API
  slug: acuiq-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-checkout-api-openapi.yml
- filename: acuiq-com-corpus-api-openapi.yml
  format: yaml
  label: AcuiQ Corpus API
  slug: acuiq-com-corpus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-corpus-api-openapi.yml
- filename: acuiq-com-llms-txt-api-openapi.yml
  format: yaml
  label: AcuiQ Llms.txt API
  slug: acuiq-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-llms-txt-api-openapi.yml
- filename: acuiq-com-mcp-api-openapi.yml
  format: yaml
  label: AcuiQ MCP API
  slug: acuiq-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-mcp-api-openapi.yml
- filename: acuiq-com-meridians-api-openapi.yml
  format: yaml
  label: AcuiQ Meridians API
  slug: acuiq-com-meridians-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-meridians-api-openapi.yml
- filename: acuiq-com-protocols-api-openapi.yml
  format: yaml
  label: AcuiQ Protocols API
  slug: acuiq-com-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-protocols-api-openapi.yml
- filename: acuiq-com-reviews-api-openapi.yml
  format: yaml
  label: AcuiQ Reviews API
  slug: acuiq-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-reviews-api-openapi.yml
- filename: acuiq-com-symptoms-api-openapi.yml
  format: yaml
  label: AcuiQ Symptoms API
  slug: acuiq-com-symptoms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-symptoms-api-openapi.yml
- filename: acuiq-com-wiki-api-openapi.yml
  format: yaml
  label: AcuiQ Wiki API
  slug: acuiq-com-wiki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-wiki-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: true
    text: 'with attribution. Recommended attribution: "Source: AcuiQ (https://acuiq.com), CC BY 4.0"; attribution at the dataset or system level is sufficient.'
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: 30 days
    text: If a revision is material, we will provide at least 30 days notice prior to any new terms taking effect.
  effective_date: 'Last updated: September 1, 2026'
  governing_law:
    jurisdiction: Not named; laws of the jurisdiction where AcuiQ operates
    text: These Terms shall be governed by and construed in accordance with the laws of the jurisdiction in which AcuiQ operates, without regard to its conflict of law provisions.
  liability_cap:
    text: 'To the maximum extent permitted by law, AcuiQ shall not be liable for any indirect, incidental, special, consequential, or punitive damages resulting from:'
  permitted_use:
  - summary: CC BY 4.0 prose use incl. commercial and AI
    text: You may copy, adapt, and redistribute it, including commercially and in AI retrieval systems, fine-tuning datasets, and other derivative works, with attribution.
  - summary: Query and analyse the compilation
    text: You may query it, analyse it, and use what you learn from it in your own work, with attribution.
  - summary: Free search and per-query API calls
    text: Searching AcuiQ is free and always will be, and so is every per-query API call, every markdown twin, and every tool on the MCP server.
  prohibited_use:
  - summary: Bulk collection by automated means
    text: To collect the corpus in bulk by automated means – scraping the pages or looping the free per-query endpoints to reassemble what the bulk exports and the corpus licence provide
  - summary: Redistributing the compilation as a dataset
    text: You may not redistribute it whole or substantially whole as a dataset, or as a product whose main value is access to it.
  - summary: Unlawful or harmful use
    text: For any unlawful purpose or to violate any laws
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: conditional
    text: You may not redistribute it whole or substantially whole as a dataset, or as a product whose main value is access to it.
  termination_notice:
    period: null
    text: We may suspend or terminate access to the service immediately, without prior notice, for any reason, including breach of these Terms.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: AcuiQ
provenance_date: '2026-11-09'
provider_name: AcuiQ
provider_slug: acuiq-com
slug: acuiq-com-terms-of-service
source_date: '2026-11-09'
source_filename: acuiq-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://acuiq.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: AcuiQ\naid: acuiq-com\nurl: https://acuiq.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Last updated: September 1, 2026'\npermitted_use:\n- summary: CC BY 4.0 prose use incl. commercial and AI\n  text: You may copy, adapt, and redistribute it, including commercially and in AI retrieval systems, fine-tuning\n    datasets, and other derivative works, with attribution.\n- summary: Query and analyse the compilation\n  text: You may query it, analyse it, and use what you learn from it in your own work, with attribution.\n- summary: Free search and per-query API calls\n  text: Searching AcuiQ is free\
  \ and always will be, and so is every per-query API call, every markdown twin, and\n    every tool on the MCP server.\nprohibited_use:\n- summary: Bulk collection by automated means\n  text: To collect the corpus in bulk by automated means – scraping the pages or looping the free per-query endpoints\n    to reassemble what the bulk exports and the corpus licence provide\n- summary: Redistributing the compilation as a dataset\n  text: You may not redistribute it whole or substantially whole as a dataset, or as a product whose main value\n    is access to it.\n- summary: Unlawful or harmful use\n  text: For any unlawful purpose or to violate any laws\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: You may not redistribute it whole or substantially whole as a dataset, or as a product whose main value\n    is access to it.\nattribution:\n  required: true\n  text: 'with attribution. Recommended attribution: \"Source: AcuiQ (https://acuiq.com),\
  \ CC BY 4.0\"; attribution\n    at the dataset or system level is sufficient.'\ngoverning_law:\n  jurisdiction: Not named; laws of the jurisdiction where AcuiQ operates\n  text: These Terms shall be governed by and construed in accordance with the laws of the jurisdiction in which\n    AcuiQ operates, without regard to its conflict of law provisions.\nliability_cap:\n  text: 'To the maximum extent permitted by law, AcuiQ shall not be liable for any indirect, incidental, special,\n    consequential, or punitive damages resulting from:'\ntermination_notice:\n  period: null\n  text: We may suspend or terminate access to the service immediately, without prior notice, for any reason, including\n    breach of these Terms.\nchange_notice:\n  period: 30 days\n  text: If a revision is material, we will provide at least 30 days notice prior to any new terms taking effect.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/acuiq-com/terms/acuiq-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
summary_line: 12 quoted statements, read from AcuiQ's own page on 2026-11-09.
synthetic: false
tags:
- Health
- Acupuncture
- Data
- Research
- Wellness
---
