---
api_specs:
- filename: rhel-advisories-api-openapi.yml
  format: yaml
  label: Red Hat Enterprise Linux Advisories API
  slug: rhel-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhel/openapi/rhel-advisories-api-openapi.yml
- filename: rhel-oval-api-openapi.yml
  format: yaml
  label: Red Hat Enterprise Linux OVAL API
  slug: rhel-oval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhel/openapi/rhel-oval-api-openapi.yml
- filename: rhel-subscriptions-api-openapi.yml
  format: yaml
  label: Red Hat Enterprise Linux Subscriptions API
  slug: rhel-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhel/openapi/rhel-subscriptions-api-openapi.yml
- filename: rhel-systems-api-openapi.yml
  format: yaml
  label: Red Hat Enterprise Linux Systems API
  slug: rhel-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhel/openapi/rhel-systems-api-openapi.yml
- filename: rhel-cves-api-openapi.yml
  format: yaml
  label: Red Hat Enterprise Linux CV Es API
  slug: rhel-cves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhel/openapi/rhel-cves-api-openapi.yml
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
    text: Red Hat may revise these terms at any time.
  effective_date: 'Updated: 20 March 2023'
  governing_law:
    jurisdiction: State of New York, USA
    text: These terms, and any claim, controversy, or dispute arising out of or related to these terms, are governed by and construed in accordance with the laws of the State of New York without giving effect to any conflicts of laws provision.
  liability_cap:
    text: THE MAXIMUM LIABILITY OF RED HAT IN AGGREGATE FOR ALL CLAIMS MADE AGAINST RED HAT IN CONTRACT, TORT, OR OTHERWISE UNDER OR IN CONNECTION WITH THESE TERMS WILL NOT EXCEED $100.
  permitted_use:
  - summary: Copy unlicensed Red Hat content for personal or internal business use
    text: Red Hat hereby grants you a copyright license to copy such material for your own personal or internal business purposes.
  - summary: Use Content under the license that accompanies it
    text: Content is governed by the license that accompanies it. By using or downloading any Content, you agree to the applicable license.
  prohibited_use:
  - summary: Deploying robots, spiders or retrieval applications
    text: e) generates or facilitates sending unsolicited email or deploys any robot, spider, or site/search retrieval application;
  - summary: Unauthorized access or hacking
    text: d) attempts to gain unauthorized access to the Site, the server on which the Site is stored or any server, computer, or database connected to the Site;
  - summary: Cryptocurrency mining or forging
    text: g) attempts to or does mine or forge cryptocurrencies, enable illegal file sharing;
  - summary: Violating laws or infringing rights
    text: You will not use the Site in a way that violates any laws or these terms, infringes anyone's rights (including but not limited to intellectual property rights), is offensive, or interferes with the Site or its features.
  rate_or_usage_limits_referenced:
    text: null
  redistribution:
    stance: unstated
    text: null
  termination_notice:
    period: null
    text: Red Hat may suspend or deactivate your Account if Red Hat determines that this step is needed (such as if your Account has been compromised or you have violated these terms).
layer: terms_of_service
layer_version: 0.1.0
layout: terms
method: harvested
model: claude-haiku-5-5
name: Red Hat Enterprise Linux
provenance_date: '2026-11-10'
provider_name: Red Hat Enterprise Linux
provider_slug: rhel
slug: rhel-terms-of-service
source_date: '2026-11-10'
source_filename: rhel-terms-of-service.yml
source_heading: Terms of Service
source_page: https://www.redhat.com/en/about/terms-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nterms_of_service: 0.1.0\nprovider: Red Hat Enterprise Linux\naid: rhel\nurl: https://www.redhat.com/en/about/terms-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\neffective_date: 'Updated: 20 March 2023'\npermitted_use:\n- summary: Copy unlicensed Red Hat content for personal or internal business use\n  text: Red Hat hereby grants you a copyright license to copy such material for your own personal or internal business\n    purposes.\n- summary: Use Content under the license that accompanies it\n  text: Content is governed by the license that accompanies it. By using or downloading any Content, you agree to\n    the applicable license.\nprohibited_use:\n\
  - summary: Deploying robots, spiders or retrieval applications\n  text: e) generates or facilitates sending unsolicited email or deploys any robot, spider, or site/search retrieval\n    application;\n- summary: Unauthorized access or hacking\n  text: d) attempts to gain unauthorized access to the Site, the server on which the Site is stored or any server,\n    computer, or database connected to the Site;\n- summary: Cryptocurrency mining or forging\n  text: g) attempts to or does mine or forge cryptocurrencies, enable illegal file sharing;\n- summary: Violating laws or infringing rights\n  text: You will not use the Site in a way that violates any laws or these terms, infringes anyone's rights (including\n    but not limited to intellectual property rights), is offensive, or interferes with the Site or its features.\ncaching:\n  stance: unstated\n  max_duration: null\n  text: null\nredistribution:\n  stance: unstated\n  text: null\nattribution:\n  required: null\n  text: null\ngoverning_law:\n\
  \  jurisdiction: State of New York, USA\n  text: These terms, and any claim, controversy, or dispute arising out of or related to these terms, are governed\n    by and construed in accordance with the laws of the State of New York without giving effect to any conflicts\n    of laws provision.\nliability_cap:\n  text: THE MAXIMUM LIABILITY OF RED HAT IN AGGREGATE FOR ALL CLAIMS MADE AGAINST RED HAT IN CONTRACT, TORT, OR\n    OTHERWISE UNDER OR IN CONNECTION WITH THESE TERMS WILL NOT EXCEED $100.\ntermination_notice:\n  period: null\n  text: Red Hat may suspend or deactivate your Account if Red Hat determines that this step is needed (such as if\n    your Account has been compromised or you have violated these terms).\nchange_notice:\n  period: null\n  text: Red Hat may revise these terms at any time.\nrate_or_usage_limits_referenced:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/rhel/terms/rhel-terms-of-service.yml
stated_fields:
- permitted_use
- prohibited_use
- governing_law
- liability_cap
- termination_notice
- change_notice
summary_line: 10 quoted statements, read from Red Hat Enterprise Linux's own page on 2026-11-10.
synthetic: false
tags:
- Automation
- Compliance
- Enterprise
- Linux
- Operating System
- Red Hat
- RHEL
- Security
- Subscription Management
- Vulnerability Management
---
