---
api_specs:
- filename: usps-addresses-api-openapi.yml
  format: yaml
  label: United States Postal Service Addresses API
  slug: usps-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usps/openapi/usps-addresses-api-openapi.yml
- filename: usps-carrier-pickup-api-openapi.yml
  format: yaml
  label: United States Postal Service Carrier Pickup API
  slug: usps-carrier-pickup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usps/openapi/usps-carrier-pickup-api-openapi.yml
- filename: usps-domestic-prices-api-openapi.yml
  format: yaml
  label: United States Postal Service Domestic Prices API
  slug: usps-domestic-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usps/openapi/usps-domestic-prices-api-openapi.yml
- filename: usps-files-api-openapi.yml
  format: yaml
  label: United States Postal Service Files API
  slug: usps-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usps/openapi/usps-files-api-openapi.yml
- filename: usps-listener-url-specification-api-openapi.yml
  format: yaml
  label: United States Postal Service Listener URL Specification API
  slug: usps-listener-url-specification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usps/openapi/usps-listener-url-specification-api-openapi.yml
- filename: usps-resources-api-openapi.yml
  format: yaml
  label: United States Postal Service Resources API
  slug: usps-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usps/openapi/usps-resources-api-openapi.yml
- filename: usps-tracking-api-openapi.yml
  format: yaml
  label: United States Postal Service Tracking API
  slug: usps-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usps/openapi/usps-tracking-api-openapi.yml
claim_count: 15
description: ''
doc:
  attribution:
    required: null
    text: null
  caching:
    max_duration: null
    stance: conditional
    text: copy, store, edit, change, prepare any derivative work of or alter in any way any of the information or data provided through the Services or usps.com except for uses related to Your mailing, shipping, and purchase of USPS products and services
  change_notice:
    period: null
    text: We reserve the right to change the terms, conditions, and notices under which the Service is offered.
  effective_date: 'Updated: 1/22/2026'
  governing_law:
    jurisdiction: United States federal law; District of Columbia federal courts
    text: THIS AGREEMENT IS GOVERNED BY UNITED STATES FEDERAL LAW. USER AGREES THAT ALL DISPUTES AND MATTERS WHATSOEVER ARISING UNDER, IN CONNECTION WITH OR INCIDENT TO THESE TERMS OF USE SHALL BE BROUGHT BY USER IN AND BEFORE A FEDERAL COURT LOCATED IN THE DISTRICT OF COLUMBIA
  liability_cap:
    text: UNDER NO CIRCUMSTANCES, INCLUDING BUT NOT LIMITED TO NEGLIGENCE, WILL THE POSTAL SERVICE BE LIABLE FOR DIRECT, SPECIAL, INDIRECT, EXEMPLARY, INCIDENTAL, PUNITIVE OR CONSEQUENTIAL DAMAGES THAT RESULT FROM OR RELATE TO THE USE OR INABILITY TO USE THE MATERIALS AND/OR INFORMATION PROVIDED UTILIZING THE SERVICES
  permitted_use:
  - summary: Shipping and mailing transactions only
    text: User warrants, represents, and agrees that interaction with the Services is for the sole purpose to facilitate and manage USPS shipping and/or mailing transactions and to receive information regarding Your mail.
  - summary: Commercial informational use of data
    text: The data You access through the Services may be used for commercial informational purposes solely to provide information regarding Your shipping and mailing transactions using USPS products and services.
  prohibited_use:
  - summary: Datamining or scraping
    text: use the Services for datamining or datascraping purposes;
  - summary: Building AI models or databases for others
    text: use the Services to develop a database, infobase, artificial intelligence model, or similar database service, or other information resource in any media
  - summary: Reselling data or Services
    text: resell or license for a fee the data from the Services or any derivative thereof;
  - summary: Address lists
    text: use the Services or data for the purpose of creating an address list;
  - summary: Competing product
    text: use any of the data, APIs, or Services to offer a competing product without specific written permission from the Postal Service;
  - summary: Reverse engineering
    text: translate, reverse engineer, decompile, disassemble, modify, or create derivative works based on the Services
  rate_or_usage_limits_referenced:
    text: The Services have a limit on the number of requests that You may make in a given day. Such limits are dependent on the type of API used or the type of data requested.
  redistribution:
    stance: prohibited
    text: User may not modify, copy, distribute, transmit, display, perform, reproduce, publish, license, create derivative works from, transfer, or sell any information, data, databases, software, products, or services
  termination_notice:
    period: without notice
    text: The Postal Service reserves the right to terminate User's access to the Service at any time without notice for any reason whatsoever.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: United States Postal Service
provenance_date: '2026-11-10'
provider_name: United States Postal Service
provider_slug: usps
slug: usps-terms-of-service
source_date: '2026-11-10'
source_filename: usps-terms-of-service.yml
source_heading: Terms of Service
source_page: https://developers.usps.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: United States Postal Service\naid: usps\nurl: https://developers.usps.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Updated: 1/22/2026'\npermitted_use:\n- summary: Shipping and mailing transactions only\n  text: User warrants, represents, and agrees that interaction with the Services is for the sole purpose to facilitate\n    and manage USPS shipping and/or mailing transactions and to receive information regarding Your mail.\n- summary: Commercial informational use of data\n  text: The data You access through the Services may be used for commercial informational purposes solely to\
  \ provide\n    information regarding Your shipping and mailing transactions using USPS products and services.\nprohibited_use:\n- summary: Datamining or scraping\n  text: use the Services for datamining or datascraping purposes;\n- summary: Building AI models or databases for others\n  text: use the Services to develop a database, infobase, artificial intelligence model, or similar database service,\n    or other information resource in any media\n- summary: Reselling data or Services\n  text: resell or license for a fee the data from the Services or any derivative thereof;\n- summary: Address lists\n  text: use the Services or data for the purpose of creating an address list;\n- summary: Competing product\n  text: use any of the data, APIs, or Services to offer a competing product without specific written permission\n    from the Postal Service;\n- summary: Reverse engineering\n  text: translate, reverse engineer, decompile, disassemble, modify, or create derivative works based on the\
  \ Services\ncaching:\n  stance: conditional\n  max_duration: null\n  text: copy, store, edit, change, prepare any derivative work of or alter in any way any of the information or\n    data provided through the Services or usps.com except for uses related to Your mailing, shipping, and purchase\n    of USPS products and services\nredistribution:\n  stance: prohibited\n  text: User may not modify, copy, distribute, transmit, display, perform, reproduce, publish, license, create derivative\n    works from, transfer, or sell any information, data, databases, software, products, or services\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: United States federal law; District of Columbia federal courts\n  text: THIS AGREEMENT IS GOVERNED BY UNITED STATES FEDERAL LAW. USER AGREES THAT ALL DISPUTES AND MATTERS WHATSOEVER\n    ARISING UNDER, IN CONNECTION WITH OR INCIDENT TO THESE TERMS OF USE SHALL BE BROUGHT BY USER IN AND BEFORE A\n    FEDERAL COURT LOCATED IN THE\
  \ DISTRICT OF COLUMBIA\nliability_cap:\n  text: UNDER NO CIRCUMSTANCES, INCLUDING BUT NOT LIMITED TO NEGLIGENCE, WILL THE POSTAL SERVICE BE LIABLE FOR DIRECT,\n    SPECIAL, INDIRECT, EXEMPLARY, INCIDENTAL, PUNITIVE OR CONSEQUENTIAL DAMAGES THAT RESULT FROM OR RELATE TO THE\n    USE OR INABILITY TO USE THE MATERIALS AND/OR INFORMATION PROVIDED UTILIZING THE SERVICES\ntermination_notice:\n  period: without notice\n  text: The Postal Service reserves the right to terminate User's access to the Service at any time without notice\n    for any reason whatsoever.\nchange_notice:\n  period: null\n  text: We reserve the right to change the terms, conditions, and notices under which the Service is offered.\nrate_or_usage_limits_referenced:\n  text: The Services have a limit on the number of requests that You may make in a given day. Such limits are dependent\n    on the type of API used or the type of data requested.\n"
source_yaml_url: https://artifacts.apis.io/usps/terms/usps-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
- rate_or_usage_limits_referenced
summary_line: 15 quoted statements, read from United States Postal Service's own page on 2026-11-10.
synthetic: false
tags:
- Government
- Postal Service
- Shipping
- Logistics
- Address Validation
- Package Tracking
---
