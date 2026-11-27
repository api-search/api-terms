---
api_specs:
- filename: tropia-pl-openapi.yml
  format: yaml
  label: tropia.pl API
  slug: tropia-pl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tropia-pl/openapi/tropia-pl-openapi.yml
claim_count: 10
description: ''
doc:
  attribution:
    required: true
    text: z zachowaniem linku do Serwisu
  caching:
    max_duration: null
    stance: unstated
    text: null
  change_notice:
    period: null
    text: zmiany istotne dla usług płatnych - także e-mailem, z prawem wypowiedzenia przed wejściem zmian w życie.
  effective_date: Wersja z 18 sierpnia 2026 r.
  governing_law:
    jurisdiction: Poland
    text: Prawem właściwym jest prawo polskie.
  liability_cap:
    text: Operator nie odpowiada za decyzje podjęte na podstawie informacji z Serwisu ani za treść danych w rejestrach źródłowych.
  permitted_use:
  - summary: Free search and browsing
    text: 'Bezpłatnie: wyszukiwarka podmiotów i osób, profile spółek z podstawowym zakresem danych, katalogi, rankingi i barometry.'
  - summary: Embed ranking widget and badges
    text: Widget rankingowy i znaczki można osadzać na własnych stronach w niezmienionej postaci, z zachowaniem linku do Serwisu.
  prohibited_use:
  - summary: Mass scraping, circumvention, resale, disruption
    text: 'Zakazane jest: masowe automatyczne pobieranie danych (scraping) bez zgody Operatora, obchodzenie zabezpieczeń i limitów, odsprzedaż danych z Serwisu, działania zakłócające pracę Serwisu.'
  rate_or_usage_limits_referenced:
    text: W ramach Premium przysługuje pula 3 raportów w miesiącu kalendarzowym
  redistribution:
    stance: prohibited
    text: odsprzedaż danych z Serwisu
  termination_notice:
    period: null
    text: Abonament można anulować w każdej chwili
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: tropia-pl
provenance_date: '2026-11-10'
provider_name: tropia-pl
provider_slug: tropia-pl
slug: tropia-pl-terms-of-service
source_date: '2026-11-10'
source_filename: tropia-pl-terms-of-service.yml
source_heading: Terms of Service
source_page: https://tropia.pl/regulamin
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: tropia-pl\naid: tropia-pl\nurl: https://tropia.pl/regulamin\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Wersja z 18 sierpnia 2026 r.\npermitted_use:\n- summary: Free search and browsing\n  text: 'Bezpłatnie: wyszukiwarka podmiotów i osób, profile spółek z podstawowym zakresem danych, katalogi, rankingi\n    i barometry.'\n- summary: Embed ranking widget and badges\n  text: Widget rankingowy i znaczki można osadzać na własnych stronach w niezmienionej postaci, z zachowaniem linku\n    do Serwisu.\nprohibited_use:\n- summary: Mass scraping, circumvention, resale, disruption\n  text: 'Zakazane jest: masowe\
  \ automatyczne pobieranie danych (scraping) bez zgody Operatora, obchodzenie zabezpieczeń\n    i limitów, odsprzedaż danych z Serwisu, działania zakłócające pracę Serwisu.'\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: prohibited\n  text: odsprzedaż danych z Serwisu\nattribution:\n  required: true\n  text: z zachowaniem linku do Serwisu\ngoverning_law:\n  jurisdiction: Poland\n  text: Prawem właściwym jest prawo polskie.\nliability_cap:\n  text: Operator nie odpowiada za decyzje podjęte na podstawie informacji z Serwisu ani za treść danych w rejestrach\n    źródłowych.\ntermination_notice:\n  period: null\n  text: Abonament można anulować w każdej chwili\nchange_notice:\n  period: null\n  text: zmiany istotne dla usług płatnych - także e-mailem, z prawem wypowiedzenia przed wejściem zmian w życie.\nrate_or_usage_limits_referenced:\n  text: W ramach Premium przysługuje pula 3 raportów w miesiącu kalendarzowym\n"
source_yaml_url: https://artifacts.apis.io/tropia-pl/terms/tropia-pl-terms-of-service.yml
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
summary_line: 10 quoted statements, read from tropia-pl's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Data
- Poland
- Finance
- Public Records
---
