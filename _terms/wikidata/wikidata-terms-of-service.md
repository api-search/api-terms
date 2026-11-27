---
api_specs:
- filename: wikidata-descriptions-api-openapi.yml
  format: yaml
  label: Wikidata Descriptions API
  slug: wikidata-descriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikidata/openapi/wikidata-descriptions-api-openapi.yml
- filename: wikidata-items-api-openapi.yml
  format: yaml
  label: Wikidata Items API
  slug: wikidata-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikidata/openapi/wikidata-items-api-openapi.yml
- filename: wikidata-labels-api-openapi.yml
  format: yaml
  label: Wikidata Labels API
  slug: wikidata-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikidata/openapi/wikidata-labels-api-openapi.yml
- filename: wikidata-properties-api-openapi.yml
  format: yaml
  label: Wikidata Properties API
  slug: wikidata-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikidata/openapi/wikidata-properties-api-openapi.yml
- filename: wikidata-statements-api-openapi.yml
  format: yaml
  label: Wikidata Statements API
  slug: wikidata-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikidata/openapi/wikidata-statements-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: true
    text: so long as that use is properly attributed and the same freedom to reuse and redistribute is granted to any derivative works.
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: three (3) days
    text: For changes for legal or administrative reasons, to correct an inaccurate statement, or changes in response to community comments, we will provide at least three (3) days' notice.
  effective_date: These Terms of Use went into effect on June 7, 2023.
  governing_law:
    jurisdiction: California, United States
    text: the laws of the State of California and, to the extent applicable, the laws of the United States of America will govern these Terms of Use
  liability_cap:
    text: In no event shall our liability exceed one thousand U.S. dollars (US$1,000.00) in aggregate.
  permitted_use:
  - summary: Read and reuse content
    text: Read and Print our articles and other media free of charge.
  - summary: Share and reuse under free licenses
    text: Share and Reuse our articles and other media under free and open licenses.
  prohibited_use:
  - summary: Abusive or unapproved automated use
    text: Engaging in automated uses of the Project Websites that are abusive or disruptive of the services, violate acceptable usage policies where available, or have not been approved by the Wikimedia community;
  - summary: Overloading services
    text: Disrupting the services by placing an undue burden on an API, Project Website or the networks or servers connected with a particular Project Website;
  - summary: Fraud and deception
    text: Posting or modifying content with the intent to deceive or mislead others;
  rate_or_usage_limits_referenced:
    text: We retain the right to create limits on use and storage at our sole discretion at any time with or without notice.
  redistribution:
    stance: conditional
    text: all users contributing to the Projects or Project Websites are required to grant broad permissions to the general public to redistribute and reuse their contributions freely, so long as that use is properly attributed
  termination_notice:
    period: null
    text: we reserve the right to suspend or end the services at any time, with or without cause, and with or without notice.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Wikidata
provenance_date: '2026-11-10'
provider_name: Wikidata
provider_slug: wikidata
slug: wikidata-terms-of-service
source_date: '2026-11-10'
source_filename: wikidata-terms-of-service.yml
source_heading: Terms of Service
source_page: https://foundation.wikimedia.org/wiki/Terms_of_Use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Wikidata\naid: wikidata\nurl: https://foundation.wikimedia.org/wiki/Terms_of_Use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: These Terms of Use went into effect on June 7, 2023.\npermitted_use:\n- summary: Read and reuse content\n  text: Read and Print our articles and other media free of charge.\n- summary: Share and reuse under free licenses\n  text: Share and Reuse our articles and other media under free and open licenses.\nprohibited_use:\n- summary: Abusive or unapproved automated use\n  text: Engaging in automated uses of the Project Websites that are abusive or disruptive of the services, violate\n\
  \    acceptable usage policies where available, or have not been approved by the Wikimedia community;\n- summary: Overloading services\n  text: Disrupting the services by placing an undue burden on an API, Project Website or the networks or servers\n    connected with a particular Project Website;\n- summary: Fraud and deception\n  text: Posting or modifying content with the intent to deceive or mislead others;\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: conditional\n  text: all users contributing to the Projects or Project Websites are required to grant broad permissions to the\n    general public to redistribute and reuse their contributions freely, so long as that use is properly attributed\nattribution:\n  required: true\n  text: so long as that use is properly attributed and the same freedom to reuse and redistribute is granted to\n    any derivative works.\ngoverning_law:\n  jurisdiction: California, United States\n  text: the laws\
  \ of the State of California and, to the extent applicable, the laws of the United States of America\n    will govern these Terms of Use\nliability_cap:\n  text: In no event shall our liability exceed one thousand U.S. dollars (US$1,000.00) in aggregate.\ntermination_notice:\n  period: null\n  text: we reserve the right to suspend or end the services at any time, with or without cause, and with or without\n    notice.\nchange_notice:\n  period: three (3) days\n  text: For changes for legal or administrative reasons, to correct an inaccurate statement, or changes in response\n    to community comments, we will provide at least three (3) days' notice.\nrate_or_usage_limits_referenced:\n  text: We retain the right to create limits on use and storage at our sole discretion at any time with or without\n    notice.\n"
source_yaml_url: https://artifacts.apis.io/wikidata/terms/wikidata-terms-of-service.yml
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
summary_line: 12 quoted statements, read from Wikidata's own page on 2026-11-10.
synthetic: false
tags:
- Knowledge Graph
- Linked Data
- Open Data
- Semantic Web
- SPARQL
- Wikipedia
---
