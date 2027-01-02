---
api_specs:
- filename: pokeapi-berries-api-openapi.yml
  format: yaml
  label: PokéAPI Berries API
  slug: pokeapi-berries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-berries-api-openapi.yml
- filename: pokeapi-contests-api-openapi.yml
  format: yaml
  label: PokéAPI Contests API
  slug: pokeapi-contests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-contests-api-openapi.yml
- filename: pokeapi-encounters-api-openapi.yml
  format: yaml
  label: PokéAPI Encounters API
  slug: pokeapi-encounters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-encounters-api-openapi.yml
- filename: pokeapi-evolution-api-openapi.yml
  format: yaml
  label: PokéAPI Evolution API
  slug: pokeapi-evolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-evolution-api-openapi.yml
- filename: pokeapi-games-api-openapi.yml
  format: yaml
  label: PokéAPI Games API
  slug: pokeapi-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-games-api-openapi.yml
- filename: pokeapi-items-api-openapi.yml
  format: yaml
  label: PokéAPI Items API
  slug: pokeapi-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-items-api-openapi.yml
- filename: pokeapi-locations-api-openapi.yml
  format: yaml
  label: PokéAPI Locations API
  slug: pokeapi-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-locations-api-openapi.yml
- filename: pokeapi-machines-api-openapi.yml
  format: yaml
  label: PokéAPI Machines API
  slug: pokeapi-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-machines-api-openapi.yml
- filename: pokeapi-moves-api-openapi.yml
  format: yaml
  label: PokéAPI Moves API
  slug: pokeapi-moves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-moves-api-openapi.yml
- filename: pokeapi-utility-api-openapi.yml
  format: yaml
  label: PokéAPI Utility API
  slug: pokeapi-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-utility-api-openapi.yml
- filename: pokeapi-pokemon-api-openapi.yml
  format: yaml
  label: PokéAPI Pokémon API
  slug: pokeapi-pokemon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-pokemon-api-openapi.yml
- filename: pokeapi-location-api-openapi.yml
  format: yaml
  label: PokéAPI Location API
  slug: pokeapi-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-location-api-openapi.yml
claim_count: 11
description: ''
doc:
  attribution:
    required: true
    source: https://github.com/PokeAPI/pokeapi/blob/master/LICENSE.md
    text: Redistributions of source code must retain the above copyright notice
  caching:
    max_duration: null
    stance: conditional
    text: Locally cache resources whenever you request them.
  change_notice:
    period: null
    text: null
  governing_law:
    jurisdiction: null
    text: null
  liability_cap:
    source: https://github.com/PokeAPI/pokeapi/blob/master/LICENSE.md
    text: IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
  permitted_use:
  - summary: Free and open use
    text: PokéAPI is free and open to use.
  - source: https://github.com/PokeAPI/pokeapi/blob/master/LICENSE.md
    summary: Redistribution with or without modification
    text: Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met
  prohibited_use:
  - summary: Denial of service attacks
    text: we will not tolerate denial of service attacks preventing people from learning.
  - summary: Non-GET/HEAD/OPTIONS methods blocked
    text: All HTTP requests made with methods other than GET, HEAD or OPTIONS are blocked.
  - summary: IP ban for non-compliance
    text: People not complying with the fair use policy will have their IP address permanently banned.
  - source: https://github.com/PokeAPI/pokeapi/blob/master/LICENSE.md
    summary: No endorsement using PokéAPI name
    text: Neither the name of PokéAPI nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.
  rate_or_usage_limits_referenced:
    text: rate limiting has been removed entirely, but we still encourage you to limit the frequency of requests to limit our hosting costs.
  redistribution:
    source: https://github.com/PokeAPI/pokeapi/blob/master/LICENSE.md
    stance: conditional
    text: Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met
  termination_notice:
    period: null
    text: null
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: PokéAPI
provenance_date: '2026-11-10'
provider_name: PokéAPI
provider_slug: pokeapi
slug: pokeapi-terms-of-service
source_date: '2026-11-10'
source_filename: pokeapi-terms-of-service.yml
source_heading: Terms of Service
source_page: https://pokeapi.co/docs/v2#fairuse
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: PokéAPI\naid: pokeapi\nurl: https://pokeapi.co/docs/v2#fairuse\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\n  sources:\n  - https://github.com/PokeAPI/pokeapi/blob/master/LICENSE.md\n  - https://pokeapi.co/docs/v2#fairuse\neffective_date: null\npermitted_use:\n- summary: Free and open use\n  text: PokéAPI is free and open to use.\n- summary: Redistribution with or without modification\n  text: Redistribution and use in source and binary forms, with or without modification, are permitted provided\n    that the following conditions are met\n  source: https://github.com/PokeAPI/pokeapi/blob/master/LICENSE.md\n\
  prohibited_use:\n- summary: Denial of service attacks\n  text: we will not tolerate denial of service attacks preventing people from learning.\n- summary: Non-GET/HEAD/OPTIONS methods blocked\n  text: All HTTP requests made with methods other than GET, HEAD or OPTIONS are blocked.\n- summary: IP ban for non-compliance\n  text: People not complying with the fair use policy will have their IP address permanently banned.\n- summary: No endorsement using PokéAPI name\n  text: Neither the name of PokéAPI nor the names of its contributors may be used to endorse or promote products\n    derived from this software without specific prior written permission.\n  source: https://github.com/PokeAPI/pokeapi/blob/master/LICENSE.md\ncaching:\n  stance: conditional\n  max_duration: null\n  text: Locally cache resources whenever you request them.\nredistribution:\n  stance: conditional\n  text: Redistribution and use in source and binary forms, with or without modification, are permitted provided\n    that\
  \ the following conditions are met\n  source: https://github.com/PokeAPI/pokeapi/blob/master/LICENSE.md\nattribution:\n  required: true\n  text: Redistributions of source code must retain the above copyright notice\n  source: https://github.com/PokeAPI/pokeapi/blob/master/LICENSE.md\ngoverning_law:\n  jurisdiction: null\n  text: null\nliability_cap:\n  text: IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL,\n    EXEMPLARY, OR CONSEQUENTIAL DAMAGES\n  source: https://github.com/PokeAPI/pokeapi/blob/master/LICENSE.md\ntermination_notice:\n  period: null\n  text: null\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: rate limiting has been removed entirely, but we still encourage you to limit the frequency of requests to\n    limit our hosting costs.\n"
source_yaml_url: https://artifacts.apis.io/pokeapi/terms/pokeapi-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- caching
- redistribution
- attribution
- liability_cap
- rate_or_usage_limits_referenced
summary_line: 11 quoted statements, read from PokéAPI's own page on 2026-11-10.
synthetic: false
tags:
- Pokémon
- Open Source
- Open Data
- REST
- GraphQL
- Gaming
- Educational
- Community
- Pokemon
- Hasura
- Developer Tools
---
