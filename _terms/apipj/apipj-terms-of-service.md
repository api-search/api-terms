---
api_specs:
- filename: apipj-billing-api-openapi.yml
  format: yaml
  label: apipj (MASTER BI TECNOLOGIA LTDA) Billing API
  slug: apipj-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apipj/openapi/apipj-billing-api-openapi.yml
- filename: apipj-chaves-api-openapi.yml
  format: yaml
  label: apipj (MASTER BI TECNOLOGIA LTDA) Chaves API
  slug: apipj-chaves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apipj/openapi/apipj-chaves-api-openapi.yml
- filename: apipj-consulta-api-openapi.yml
  format: yaml
  label: apipj (MASTER BI TECNOLOGIA LTDA) Consulta API
  slug: apipj-consulta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apipj/openapi/apipj-consulta-api-openapi.yml
- filename: apipj-conta-api-openapi.yml
  format: yaml
  label: apipj (MASTER BI TECNOLOGIA LTDA) Conta API
  slug: apipj-conta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apipj/openapi/apipj-conta-api-openapi.yml
- filename: apipj-interno-api-openapi.yml
  format: yaml
  label: apipj (MASTER BI TECNOLOGIA LTDA) Interno API
  slug: apipj-interno-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apipj/openapi/apipj-interno-api-openapi.yml
- filename: apipj-p-blico-api-openapi.yml
  format: yaml
  label: apipj (MASTER BI TECNOLOGIA LTDA) Público API
  slug: apipj-p-blico-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apipj/openapi/apipj-p-blico-api-openapi.yml
claim_count: 12
description: ''
doc:
  attribution:
    required: true
    text: (i) ao exibir os dados a terceiros, omitir a origem (dados abertos da RFB) e o mês de referência informado em atualizado_em
  caching:
    max_duration: null
    stance: allowed
    text: armazená-los em cache ou em banco próprio pelo tempo que precisar
  change_notice:
    period: 30 dias
    text: Preços e limites dos planos pagos só mudam com aviso por e-mail e no painel com pelo menos 30 dias de antecedência
  effective_date: Vigente desde 28/10/2026
  governing_law:
    jurisdiction: Brazil
    text: Estes Termos são regidos pela lei brasileira
  liability_cap:
    text: Nossa responsabilidade total, por qualquer causa, fica limitada ao valor que você nos pagou nos 3 meses anteriores ao evento ou, no plano gratuito, a R$ 100,00 (cem reais).
  permitted_use:
  - summary: Integrate API data into own systems, including commercial
    text: Você pode integrar os dados obtidos pela API nos seus sistemas, produtos e processos, inclusive comerciais, e armazená-los em cache ou em banco próprio pelo tempo que precisar, desde que como insumo da sua atividade e não como o produto em si.
  prohibited_use:
  - summary: Resell or redistribute data/base
    text: (a) revender, sublicenciar, redistribuir ou disponibilizar os dados ou a base, no todo ou em parte substancial, como produto concorrente, "API espelho", lista para venda ou arquivo para download
  - summary: Mass extraction / scraping
    text: (b) extrair a base em massa (scraping, varredura sequencial ou aleatória de CNPJs, download integral), inclusive usando várias contas ou chaves, além do uso legítimo do seu plano
  - summary: Circumvent limits
    text: (c) contornar ou tentar contornar limites por minuto, cotas, bloqueios ou outras medidas de proteção
  rate_or_usage_limits_referenced:
    text: Os planos vigentes, com preço, limite por minuto e cota mensal, estão publicados em https://apipj.com.br/precos e reproduzidos no Anexo A
  redistribution:
    stance: prohibited
    text: revender, sublicenciar, redistribuir ou disponibilizar os dados ou a base, no todo ou em parte substancial, como produto concorrente
  termination_notice:
    period: 30 dias
    text: Contas gratuitas sem nenhum uso por 12 meses consecutivos podem ser encerradas por nós, após aviso por e-mail com 30 dias de antecedência.
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: apipj (MASTER BI TECNOLOGIA LTDA)
provenance_date: '2026-11-09'
provider_name: apipj (MASTER BI TECNOLOGIA LTDA)
provider_slug: apipj
slug: apipj-terms-of-service
source_date: '2026-11-09'
source_filename: apipj-terms-of-service.yml
source_heading: Terms of Service
source_page: https://apipj.com.br/termos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: apipj (MASTER BI TECNOLOGIA LTDA)\naid: apipj\nurl: https://apipj.com.br/termos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: Vigente desde 28/10/2026\npermitted_use:\n- summary: Integrate API data into own systems, including commercial\n  text: Você pode integrar os dados obtidos pela API nos seus sistemas, produtos e processos, inclusive comerciais,\n    e armazená-los em cache ou em banco próprio pelo tempo que precisar, desde que como insumo da sua atividade\n    e não como o produto em si.\nprohibited_use:\n- summary: Resell or redistribute data/base\n  text: (a) revender, sublicenciar, redistribuir ou\
  \ disponibilizar os dados ou a base, no todo ou em parte substancial,\n    como produto concorrente, \"API espelho\", lista para venda ou arquivo para download\n- summary: Mass extraction / scraping\n  text: (b) extrair a base em massa (scraping, varredura sequencial ou aleatória de CNPJs, download integral), inclusive\n    usando várias contas ou chaves, além do uso legítimo do seu plano\n- summary: Circumvent limits\n  text: (c) contornar ou tentar contornar limites por minuto, cotas, bloqueios ou outras medidas de proteção\ncaching:\n  stance: allowed\n  max_duration: null\n  text: armazená-los em cache ou em banco próprio pelo tempo que precisar\nredistribution:\n  stance: prohibited\n  text: revender, sublicenciar, redistribuir ou disponibilizar os dados ou a base, no todo ou em parte substancial,\n    como produto concorrente\nattribution:\n  required: true\n  text: (i) ao exibir os dados a terceiros, omitir a origem (dados abertos da RFB) e o mês de referência informado\n    em\
  \ atualizado_em\ngoverning_law:\n  jurisdiction: Brazil\n  text: Estes Termos são regidos pela lei brasileira\nliability_cap:\n  text: Nossa responsabilidade total, por qualquer causa, fica limitada ao valor que você nos pagou nos 3 meses\n    anteriores ao evento ou, no plano gratuito, a R$ 100,00 (cem reais).\ntermination_notice:\n  period: 30 dias\n  text: Contas gratuitas sem nenhum uso por 12 meses consecutivos podem ser encerradas por nós, após aviso por e-mail\n    com 30 dias de antecedência.\nchange_notice:\n  period: 30 dias\n  text: Preços e limites dos planos pagos só mudam com aviso por e-mail e no painel com pelo menos 30 dias de antecedência\nrate_or_usage_limits_referenced:\n  text: Os planos vigentes, com preço, limite por minuto e cota mensal, estão publicados em https://apipj.com.br/precos\n    e reproduzidos no Anexo A\n"
source_yaml_url: https://artifacts.apis.io/apipj/terms/apipj-terms-of-service.yml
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
summary_line: 12 quoted statements, read from apipj (MASTER BI TECNOLOGIA LTDA)'s own page on 2026-11-09.
synthetic: false
tags:
- Company
- Brazil
- CNPJ
- Registry
- Public APIs
---
