---
api_specs:
- filename: sobot-agent-api-openapi.yml
  format: yaml
  label: Sobot Agent API
  slug: sobot-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sobot/openapi/sobot-agent-api-openapi.yml
- filename: sobot-basic-public-service-api-openapi.yml
  format: yaml
  label: Sobot basic-public/service/坐席信息管理 API
  slug: sobot-basic-public-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sobot/openapi/sobot-basic-public-service-api-openapi.yml
- filename: sobot-exts-api-openapi.yml
  format: yaml
  label: Sobot Exts API
  slug: sobot-exts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sobot/openapi/sobot-exts-api-openapi.yml
- filename: sobot-user-api-openapi.yml
  format: yaml
  label: Sobot User API
  slug: sobot-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sobot/openapi/sobot-user-api-openapi.yml
- filename: sobot-openapi-plant-store-api-openapi.yml
  format: yaml
  label: Sobot OpenAPI Plant Store API
  slug: sobot-openapi-plant-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sobot/openapi/sobot-openapi-plant-store-api-openapi.yml
claim_count: 10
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
    period: 30 days
    text: If Sobot makes significant changes to the Agreement that affect your rights, you will be provided with at least 30 days advance notice of the changes by an email to your primary email address.
  effective_date: December 24, 2024
  governing_law:
    jurisdiction: Singapore
    text: This Agreement shall be interpreted and construed in accordance with the laws of Singapore.
  liability_cap:
    text: In no event shall the aggregate liability of each party together with all of its affiliates arising out of or related to this Agreement exceed the total amount paid by you and its affiliates hereunder for the services giving rise to the liability in the twelve months preceding the first incident out of which the liability arose.
  permitted_use:
  - summary: Use services for internal business purposes
    text: Use the platform, services, or content, or any portion thereof, (i) for any purpose other than user's internal business purposes, or (ii) for the benefit of any third party or in any manner not permitted by this Agreement
  prohibited_use:
  - summary: No scraping or crawling
    text: Use manual or automated software, devices, or other processes to "crawl" or "spider" any page of the site; Harvest or scrape any content from the platform or services
  - summary: No reselling or service bureau use
    text: sell, resell, license, sublicense, distribute, rent or lease any service or content, or include any service or content in a service bureau or outsourcing offering
  - summary: No reverse engineering
    text: Attempt to decipher, decompile, disassemble, reverse engineer, or otherwise attempt to derive any source code, or underlying ideas, or algorithms of any of the software used to provide the platform, services, or content
  rate_or_usage_limits_referenced:
    text: Services and content are subject to usage limits specified in order forms and this Agreement.
  redistribution:
    stance: prohibited
    text: sell, resell, license, sublicense, distribute, rent or lease any service or content
  termination_notice:
    period: 30 days
    text: A party may terminate this Agreement for cause (i) upon 30 days written notice to the other party of a material breach if such breach remains uncured at the expiration of such period
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Sobot
provenance_date: '2026-11-10'
provider_name: Sobot
provider_slug: sobot
slug: sobot-terms-of-service
source_date: '2026-11-10'
source_filename: sobot-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.sobot.io/terms-of-services/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Sobot\naid: sobot\nurl: https://www.sobot.io/terms-of-services/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: December 24, 2024\npermitted_use:\n- summary: Use services for internal business purposes\n  text: Use the platform, services, or content, or any portion thereof, (i) for any purpose other than user's internal\n    business purposes, or (ii) for the benefit of any third party or in any manner not permitted by this Agreement\nprohibited_use:\n- summary: No scraping or crawling\n  text: Use manual or automated software, devices, or other processes to \"crawl\" or \"spider\" any page of the site;\n  \
  \  Harvest or scrape any content from the platform or services\n- summary: No reselling or service bureau use\n  text: sell, resell, license, sublicense, distribute, rent or lease any service or content, or include any service\n    or content in a service bureau or outsourcing offering\n- summary: No reverse engineering\n  text: Attempt to decipher, decompile, disassemble, reverse engineer, or otherwise attempt to derive any source\n    code, or underlying ideas, or algorithms of any of the software used to provide the platform, services, or content\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: sell, resell, license, sublicense, distribute, rent or lease any service or content\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Singapore\n  text: This Agreement shall be interpreted and construed in accordance with the laws of Singapore.\nliability_cap:\n  text: In no event shall the aggregate\
  \ liability of each party together with all of its affiliates arising out\n    of or related to this Agreement exceed the total amount paid by you and its affiliates hereunder for the services\n    giving rise to the liability in the twelve months preceding the first incident out of which the liability arose.\ntermination_notice:\n  period: 30 days\n  text: A party may terminate this Agreement for cause (i) upon 30 days written notice to the other party of a material\n    breach if such breach remains uncured at the expiration of such period\nchange_notice:\n  period: 30 days\n  text: If Sobot makes significant changes to the Agreement that affect your rights, you will be provided with at\n    least 30 days advance notice of the changes by an email to your primary email address.\nrate_or_usage_limits_referenced:\n  text: Services and content are subject to usage limits specified in order forms and this Agreement.\n"
source_yaml_url: https://artifacts.apis.io/sobot/terms/sobot-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 10 quoted statements, read from Sobot's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Enterprise
- Contact Center
- Customer Service
- Live Chat
- Chatbots
- Voice
- Ticketing
- WhatsApp
- Omnichannel
- Communications
- Artificial Intelligence
---
