---
api_specs:
- filename: openmenu-analytics-api-openapi.yml
  format: yaml
  label: OpenMenu Analytics API
  slug: openmenu-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmenu/openapi/openmenu-analytics-api-openapi.yml
- filename: openmenu-deals-api-openapi.yml
  format: yaml
  label: OpenMenu Deals API
  slug: openmenu-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmenu/openapi/openmenu-deals-api-openapi.yml
- filename: openmenu-ingredients-api-openapi.yml
  format: yaml
  label: OpenMenu Ingredients API
  slug: openmenu-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmenu/openapi/openmenu-ingredients-api-openapi.yml
- filename: openmenu-restaurants-api-openapi.yml
  format: yaml
  label: OpenMenu Restaurants API
  slug: openmenu-restaurants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmenu/openapi/openmenu-restaurants-api-openapi.yml
- filename: openmenu-search-api-openapi.yml
  format: yaml
  label: OpenMenu Search API
  slug: openmenu-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmenu/openapi/openmenu-search-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: conditional
    text: Caching is only allowed with expressed written permission from OpenMenu. If caching is allowed your API page on OpenMenu will explicitly say that caching is allowed.
  change_notice:
    period: null
    text: Open Menu, LLC reserves the right to make any changes to our Terms and as we deem necessary or desirable without prior notification to you.
  effective_date: 'updated: 2017-02-24'
  governing_law:
    jurisdiction: South Carolina, USA
    text: These Terms shall be governed by and construed in accordance with the laws of the state of South Carolina without regard to the conflict of laws provisions thereof.
  liability_cap:
    text: null
  permitted_use:
  - summary: Personal, commercial or non-profit use of cached content
    text: Content obtained through the API or connected directly to through the restaurant's OpenMenu URL may be accessed, used and stored locally ("cached" or "caching" - only as outlined in section 3.2.1 on caching) for personal, commercial or non-profit use.
  - summary: Personal non-commercial use of services
    text: Subject to these Terms, Open Menu, LLC may offer to provide certain services, solely for your own personal, non-commercial use.
  prohibited_use:
  - summary: Storing significant portions of content
    text: You shall not store any significant portion of any content including, without limitation, text, graphics, logos, icons, images, and rendered menu or restaurant information
  - summary: Disparaging use of content
    text: Any Content obtained through the API, or provided by OpenMenu.com, may not be used to offer or promote services that are damaging to, disparaging of, or otherwise detrimental to OpenMenu, OpenMenu.com, Open Menu LLC or its licensors, licensees, affiliates, registrars and partners.
  - summary: Competing or misleading uses
    text: use the Content in an API, or similar delivery method or technology, in a way that competes with and/or negates this API;
  - summary: Unauthorized caching
    text: Caching any content without written permission will have access to the OpenMenu API permanently removed with no refunds.
  rate_or_usage_limits_referenced:
    text: Call credits apply to the current calendar month only and don't roll over to the next month.
  redistribution:
    stance: conditional
    text: may not be redistributed, to include but not limited to an API or data dumps or public URL in any format except rendered for customers, without expressed written permission from Open Menu, LLC.
  termination_notice:
    period: null
    text: Open Menu, LLC may terminate or suspend access to the API immediately, without prior notice or liability, if the End User breaches any of these Terms or for any other reason.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: OpenMenu
provenance_date: '2026-11-10'
provider_name: OpenMenu
provider_slug: openmenu
slug: openmenu-terms-of-service
source_date: '2026-11-10'
source_filename: openmenu-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.openmenu.com/tos-api.php
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: OpenMenu\naid: openmenu\nurl: https://www.openmenu.com/tos-api.php\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'updated: 2017-02-24'\npermitted_use:\n- summary: Personal, commercial or non-profit use of cached content\n  text: Content obtained through the API or connected directly to through the restaurant's OpenMenu URL may be accessed,\n    used and stored locally (\"cached\" or \"caching\" - only as outlined in section 3.2.1 on caching) for personal,\n    commercial or non-profit use.\n- summary: Personal non-commercial use of services\n  text: Subject to these Terms, Open Menu, LLC may offer to provide\
  \ certain services, solely for your own personal,\n    non-commercial use.\nprohibited_use:\n- summary: Storing significant portions of content\n  text: You shall not store any significant portion of any content including, without limitation, text, graphics,\n    logos, icons, images, and rendered menu or restaurant information\n- summary: Disparaging use of content\n  text: Any Content obtained through the API, or provided by OpenMenu.com, may not be used to offer or promote services\n    that are damaging to, disparaging of, or otherwise detrimental to OpenMenu, OpenMenu.com, Open Menu LLC or its\n    licensors, licensees, affiliates, registrars and partners.\n- summary: Competing or misleading uses\n  text: use the Content in an API, or similar delivery method or technology, in a way that competes with and/or\n    negates this API;\n- summary: Unauthorized caching\n  text: Caching any content without written permission will have access to the OpenMenu API permanently removed\n    with\
  \ no refunds.\ncaching:\n  stance: conditional\n  max_duration: null\n  text: Caching is only allowed with expressed written permission from OpenMenu. If caching is allowed your API\n    page on OpenMenu will explicitly say that caching is allowed.\nredistribution:\n  stance: conditional\n  text: may not be redistributed, to include but not limited to an API or data dumps or public URL in any format\n    except rendered for customers, without expressed written permission from Open Menu, LLC.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: South Carolina, USA\n  text: These Terms shall be governed by and construed in accordance with the laws of the state of South Carolina\n    without regard to the conflict of laws provisions thereof.\nliability_cap:\n  text: null\ntermination_notice:\n  period: null\n  text: Open Menu, LLC may terminate or suspend access to the API immediately, without prior notice or liability,\n    if the End User breaches any of these\
  \ Terms or for any other reason.\nchange_notice:\n  period: null\n  text: Open Menu, LLC reserves the right to make any changes to our Terms and as we deem necessary or desirable\n    without prior notification to you.\nrate_or_usage_limits_referenced:\n  text: Call credits apply to the current calendar month only and don't roll over to the next month.\n"
source_yaml_url: https://artifacts.apis.io/openmenu/terms/openmenu-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- governing_law
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 12 quoted statements, read from OpenMenu's own page on 2026-11-10.
synthetic: false
tags:
- Restaurant
- Menus
- Menu Data
- Search
- Nutrition
- Structured Data
---
