---
api_specs:
- filename: typesearch-ai-charts-api-openapi.yml
  format: yaml
  label: typesearch-ai Charts API
  slug: typesearch-ai-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typesearch-ai/openapi/typesearch-ai-charts-api-openapi.yml
- filename: typesearch-ai-contents-api-openapi.yml
  format: yaml
  label: typesearch-ai Contents API
  slug: typesearch-ai-contents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typesearch-ai/openapi/typesearch-ai-contents-api-openapi.yml
- filename: typesearch-ai-embed-api-openapi.yml
  format: yaml
  label: typesearch-ai Embed API
  slug: typesearch-ai-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typesearch-ai/openapi/typesearch-ai-embed-api-openapi.yml
- filename: typesearch-ai-indexes-api-openapi.yml
  format: yaml
  label: typesearch-ai Indexes API
  slug: typesearch-ai-indexes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typesearch-ai/openapi/typesearch-ai-indexes-api-openapi.yml
- filename: typesearch-ai-jobs-api-openapi.yml
  format: yaml
  label: typesearch-ai Jobs API
  slug: typesearch-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typesearch-ai/openapi/typesearch-ai-jobs-api-openapi.yml
- filename: typesearch-ai-search-api-openapi.yml
  format: yaml
  label: typesearch-ai Search API
  slug: typesearch-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typesearch-ai/openapi/typesearch-ai-search-api-openapi.yml
- filename: typesearch-ai-similar-api-openapi.yml
  format: yaml
  label: typesearch-ai Similar API
  slug: typesearch-ai-similar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typesearch-ai/openapi/typesearch-ai-similar-api-openapi.yml
- filename: typesearch-ai-usage-api-openapi.yml
  format: yaml
  label: typesearch-ai Usage API
  slug: typesearch-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typesearch-ai/openapi/typesearch-ai-usage-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: true
    text: when you show results to people, show the source and link to the original article;
  caching:
    max_duration: 30 days
    stance: conditional
    text: don’t keep excerpts or descriptions for more than 30 days (you may keep links and headlines);
  change_notice:
    period: 30 days
    text: We’ll announce any change at least 30 days before it takes effect, on the pricing page and by email to the owners of each organization.
  effective_date: Last updated September 26, 2026
  governing_law:
    jurisdiction: Argentina
    text: These terms are governed by the laws of the Argentine Republic.
  liability_cap:
    text: our total liability for any claim related to the Service is limited to what you paid us in the 12 months before the event that gave rise to the claim.
  permitted_use:
  - summary: Build products on results
    text: Building your own product on top of the results — an agent, an app, a research tool — is exactly what the Service is for;
  prohibited_use:
  - summary: Resell raw index or thin API wrapper
    text: resell or give others access to the raw index, whether by bulk-exporting results into a dataset or by offering the API, or a thin wrapper around it, as your own search or data service.
  - summary: Rebuild or republish articles
    text: don’t rebuild, republish or redistribute articles from excerpts;
  - summary: Get around paywalls or blocks
    text: don’t use typesearch to get around paywalls, logins or publishers’ blocks;
  rate_or_usage_limits_referenced:
    text: try to get around rate limits, spend limits, billing or metering
  redistribution:
    stance: prohibited
    text: don’t rebuild, republish or redistribute articles from excerpts;
  termination_notice:
    period: null
    text: When we reasonably can, we’ll warn you first.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: typesearch-ai
provenance_date: '2026-11-10'
provider_name: typesearch-ai
provider_slug: typesearch-ai
slug: typesearch-ai-terms-of-service
source_date: '2026-11-10'
source_filename: typesearch-ai-terms-of-service.yml
source_heading: Terms of Service
source_page: https://typesearch.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: typesearch-ai\naid: typesearch-ai\nurl: https://typesearch.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Last updated September 26, 2026\npermitted_use:\n- summary: Build products on results\n  text: Building your own product on top of the results — an agent, an app, a research tool — is exactly what the\n    Service is for;\nprohibited_use:\n- summary: Resell raw index or thin API wrapper\n  text: resell or give others access to the raw index, whether by bulk-exporting results into a dataset or by offering\n    the API, or a thin wrapper around it, as your own search or data service.\n- summary:\
  \ Rebuild or republish articles\n  text: don’t rebuild, republish or redistribute articles from excerpts;\n- summary: Get around paywalls or blocks\n  text: don’t use typesearch to get around paywalls, logins or publishers’ blocks;\ncaching:\n  stance: conditional\n  max_duration: 30 days\n  text: don’t keep excerpts or descriptions for more than 30 days (you may keep links and headlines);\nredistribution:\n  stance: prohibited\n  text: don’t rebuild, republish or redistribute articles from excerpts;\nattribution:\n  required: true\n  text: when you show results to people, show the source and link to the original article;\ngoverning_law:\n  jurisdiction: Argentina\n  text: These terms are governed by the laws of the Argentine Republic.\nliability_cap:\n  text: our total liability for any claim related to the Service is limited to what you paid us in the 12 months\n    before the event that gave rise to the claim.\ntermination_notice:\n  period: null\n  text: When we reasonably can, we’ll\
  \ warn you first.\nchange_notice:\n  period: 30 days\n  text: We’ll announce any change at least 30 days before it takes effect, on the pricing page and by email to the\n    owners of each organization.\nrate_or_usage_limits_referenced:\n  text: try to get around rate limits, spend limits, billing or metering\n"
source_yaml_url: https://artifacts.apis.io/typesearch-ai/terms/typesearch-ai-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from typesearch-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Search
- Software-as-a-Service
- Data
---
