---
api_specs:
- filename: ex2-com-compare-api-openapi.yml
  format: yaml
  label: ex2-com Compare API
  slug: ex2-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ex2-com/openapi/ex2-com-compare-api-openapi.yml
- filename: ex2-com-domains-api-openapi.yml
  format: yaml
  label: ex2-com Domains API
  slug: ex2-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ex2-com/openapi/ex2-com-domains-api-openapi.yml
- filename: ex2-com-ex2-catalogue-api-api-openapi.yml
  format: yaml
  label: ex2-com Ex2 Catalogue API
  slug: ex2-com-ex2-catalogue-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ex2-com/openapi/ex2-com-ex2-catalogue-api-api-openapi.yml
- filename: ex2-com-migration-api-openapi.yml
  format: yaml
  label: ex2-com Migration API
  slug: ex2-com-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ex2-com/openapi/ex2-com-migration-api-openapi.yml
- filename: ex2-com-plans-api-openapi.yml
  format: yaml
  label: ex2-com Plans API
  slug: ex2-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ex2-com/openapi/ex2-com-plans-api-openapi.yml
- filename: ex2-com-status-api-openapi.yml
  format: yaml
  label: ex2-com Status API
  slug: ex2-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ex2-com/openapi/ex2-com-status-api-openapi.yml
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
    period: null
    text: null
  governing_law:
    jurisdiction: Canada
    text: L’ensemble de ce site est régi par la législation canadienne ainsi que par les conventions internationales en matière de droit d’auteur et de propriété intellectuelle.
  liability_cap:
    text: la responsabilité financière de Ex2, le cas échéant, sera limitée au montant des sommes effectivement versées par le CLIENT pour la partie du service concernée.
  permitted_use:
  - summary: Website hosting only
    text: Le service fourni est destiné exclusivement à l’hébergement de sites web.
  prohibited_use:
  - summary: Storage/backup use of hosting
    text: L’hébergement web ne doit pas être utilisé comme serveur de sauvegarde ou de stockage pour des données utilisateurs.
  - summary: Game, IRC and bot servers
    text: Il est également interdit d’héberger des services tels que des serveurs de jeux, des serveurs IRC, des bots (eggdrop, etc.) ou tout autre service similaire.
  - summary: Spam or illicit communications
    text: Il est strictement interdit d’utiliser un compte Ex2 pour l’envoi de spam ou de toute autre communication illicite.
  - summary: Splitting or reselling shared plans
    text: Il est interdit de diviser et de revendre un même abonnement entre plusieurs utilisateurs.
  rate_or_usage_limits_referenced:
    text: Les espaces disque illimités offerts dans le cadre des offres « Entreprise » et « Privé » sont réservés exclusivement à l’hébergement web.
  redistribution:
    stance: prohibited
    text: La reproduction totale ou partielle du contenu du site Ex2 est interdite sans autorisation préalable.
  termination_notice:
    period: 7 jours
    text: sauf notification écrite de résiliation par l’une des parties au moins 7 jours avant l’expiration
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: ex2-com
provenance_date: '2026-11-09'
provider_name: ex2-com
provider_slug: ex2-com
slug: ex2-com-terms-of-service
source_date: '2026-11-09'
source_filename: ex2-com-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.ex2.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: ex2-com\naid: ex2-com\nurl: https://www.ex2.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: null\npermitted_use:\n- summary: Website hosting only\n  text: Le service fourni est destiné exclusivement à l’hébergement de sites web.\nprohibited_use:\n- summary: Storage/backup use of hosting\n  text: L’hébergement web ne doit pas être utilisé comme serveur de sauvegarde ou de stockage pour des données utilisateurs.\n- summary: Game, IRC and bot servers\n  text: Il est également interdit d’héberger des services tels que des serveurs de jeux, des serveurs IRC, des bots\n    (eggdrop, etc.)\
  \ ou tout autre service similaire.\n- summary: Spam or illicit communications\n  text: Il est strictement interdit d’utiliser un compte Ex2 pour l’envoi de spam ou de toute autre communication\n    illicite.\n- summary: Splitting or reselling shared plans\n  text: Il est interdit de diviser et de revendre un même abonnement entre plusieurs utilisateurs.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: La reproduction totale ou partielle du contenu du site Ex2 est interdite sans autorisation préalable.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: Canada\n  text: L’ensemble de ce site est régi par la législation canadienne ainsi que par les conventions internationales\n    en matière de droit d’auteur et de propriété intellectuelle.\nliability_cap:\n  text: la responsabilité financière de Ex2, le cas échéant, sera limitée au montant des sommes effectivement versées\n    par le CLIENT pour la\
  \ partie du service concernée.\ntermination_notice:\n  period: 7 jours\n  text: sauf notification écrite de résiliation par l’une des parties au moins 7 jours avant l’expiration\nchange_notice:\n  period: null\n  text: null\nrate_or_usage_limits_referenced:\n  text: Les espaces disque illimités offerts dans le cadre des offres « Entreprise » et « Privé » sont réservés\n    exclusivement à l’hébergement web.\n"
source_yaml_url: https://artifacts.apis.io/ex2-com/terms/ex2-com-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- rate_or_usage_limits_referenced
summary_line: 10 quoted statements, read from ex2-com's own page on 2026-11-09.
synthetic: false
tags:
- Hosting
- Sustainability
- Web Hosting
- Quebec
- Green Tech
---
