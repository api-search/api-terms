---
api_specs:
- filename: lifen-communicationrequest-api-openapi.yml
  format: yaml
  label: Lifen CommunicationRequest API
  slug: lifen-communicationrequest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifen/openapi/lifen-communicationrequest-api-openapi.yml
- filename: lifen-coverage-api-openapi.yml
  format: yaml
  label: Lifen Coverage API
  slug: lifen-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifen/openapi/lifen-coverage-api-openapi.yml
- filename: lifen-encounter-api-openapi.yml
  format: yaml
  label: Lifen Encounter API
  slug: lifen-encounter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifen/openapi/lifen-encounter-api-openapi.yml
- filename: lifen-organization-api-openapi.yml
  format: yaml
  label: Lifen Organization API
  slug: lifen-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifen/openapi/lifen-organization-api-openapi.yml
- filename: lifen-patient-api-openapi.yml
  format: yaml
  label: Lifen Patient API
  slug: lifen-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifen/openapi/lifen-patient-api-openapi.yml
- filename: lifen-practitioner-api-openapi.yml
  format: yaml
  label: Lifen Practitioner API
  slug: lifen-practitioner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifen/openapi/lifen-practitioner-api-openapi.yml
- filename: lifen-token-api-openapi.yml
  format: yaml
  label: Lifen Token API
  slug: lifen-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifen/openapi/lifen-token-api-openapi.yml
claim_count: 8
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
    text: L’Utilisateur sera informé de chaque modification substantielle
  governing_law:
    jurisdiction: France
    text: Les présentes CGU sont soumises au droit français.
  liability_cap:
    text: Lifen n’est tenu qu’à une obligation de moyens et n’est pas tenu à une obligation générale de surveillance des contributions.
  permitted_use:
  - summary: Sending and receiving medical documents
    text: 'Lifen propose comme principaux services : Lifen Documents : l’envoi et la réception de Documents médicaux'
  prohibited_use:
  - summary: No commercial or promotional use
    text: ne pas utiliser Lifen au bénéfice d’une action commerciale ou promotionnelle quelconque
  - summary: No illicit content
    text: ne pas diffuser du contenu illicite ou des informations contraires à l’ordre public et aux bonnes mœurs
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: prohibited
    text: Toute utilisation, reproduction, copie, diffusion d’un ou de plusieurs Services Lifen pour un usage autre que privé est interdite.
  termination_notice:
    period: null
    text: 'Chaque Utilisateur peut à tout moment résilier son Compte Lifen en contactant Lifen à l’adresse e-mail suivante : support@lifen.fr.'
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Lifen
provenance_date: '2026-11-09'
provider_name: Lifen
provider_slug: lifen
slug: lifen-terms-of-service
source_date: '2026-11-09'
source_filename: lifen-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.lifen.fr/cgu
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Lifen\naid: lifen\nurl: https://www.lifen.fr/cgu\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\neffective_date: null\npermitted_use:\n- summary: Sending and receiving medical documents\n  text: 'Lifen propose comme principaux services : Lifen Documents : l’envoi et la réception de Documents médicaux'\nprohibited_use:\n- summary: No commercial or promotional use\n  text: ne pas utiliser Lifen au bénéfice d’une action commerciale ou promotionnelle quelconque\n- summary: No illicit content\n  text: ne pas diffuser du contenu illicite ou des informations contraires à l’ordre public et aux bonnes mœurs\ncaching:\n\
  \  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: Toute utilisation, reproduction, copie, diffusion d’un ou de plusieurs Services Lifen pour un usage autre\n    que privé est interdite.\nattribution:\n  required: null\n  text: null\ngoverning_law:\n  jurisdiction: France\n  text: Les présentes CGU sont soumises au droit français.\nliability_cap:\n  text: Lifen n’est tenu qu’à une obligation de moyens et n’est pas tenu à une obligation générale de surveillance\n    des contributions.\ntermination_notice:\n  period: null\n  text: 'Chaque Utilisateur peut à tout moment résilier son Compte Lifen en contactant Lifen à l’adresse e-mail\n    suivante : support@lifen.fr.'\nchange_notice:\n  period: null\n  text: L’Utilisateur sera informé de chaque modification substantielle\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/lifen/terms/lifen-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- redistribution
- governing_law
- liability_cap
- termination_notice
- change_notice
summary_line: 8 quoted statements, read from Lifen's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- FHIR
- Interoperability
- Health Data
- Electronic Health Records
- Medical Documents
- Secure Messaging
- France
- HL7
---
