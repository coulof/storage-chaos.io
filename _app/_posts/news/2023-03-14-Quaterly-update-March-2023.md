---
layout: post
title: Dell Container Storage Modules 1.6 release
category: news
tags: news
scheme-text: "#000"
scheme-link: "#FF9F05"
scheme-hover: "#FF9F05"
scheme-code: "#FF9F05"
scheme-hero-text: "#FF9F05"
css: |
  .post-content a { color: #FF9F05; }
  .fa, .fab, .fas { color: #FF9F05; }
---

The first release of 2023 for Kubernetes CSI Driver & [Dell Container Storage Modules (CSM)](https://github.com/dell/csm) is here !

The official changelog can be consulted on the [CHANGELOG directory of the CSM repository](https://github.com/dell/csm/blob/release-v1.6.0/CHANGELOG/CHANGELOG-1.6.0.md){%fai%}

- [CSM Features](#csm-features)
  - [Installation Wizard](#installation-wizard)
- [Useful links](#useful-links)

# CSM Features
## Installation Wizard
If you are an faithful reader of this blog you already know that Dell's CSI and CSM moved to pure helm charts and are distributed via our [helm chart repository](https://dell.github.io/helm-charts). This paved the way for the wizard installer !

Directly from the doc portal we have an lean form to configure and install the CSI and CSM modules for PowerStore and PowerMax. All the dependencies between CSI and CSM are managed.

The wizard doesn't aim to cover all use-cases but gives an excellent default `values.yaml` which can always be tuned later on if needed.

It never have been easier to install CSI and CSM :

![Image](assets/img/csm-wizard.gif){: .size-small



# Useful links

For more details you can :
* The [Dell Technologies blog announcement](https://infohub.delltechnologies.com/p/dell-container-storage-modules-1-5-release/)
* Watch CSM demos on our Youtube channel : [https://www.youtube.com/user/itzikreich/](https://www.youtube.com/playlist?list=PL2nlzNk2-VMHsKVguetbetbmxd4eMfc_X)<i class="fab fa-youtube"></i>
* Read the [FAQs](https://dell.github.io/csm-docs/docs/faq/)
* Subscribe to Github notification and be informed of the latest releases on: [https://github.com/dell/csm](https://github.com/dell/csm)<i class="fab fa-github"></i>
* Ask for help or chat with us on [Slack](https://dell-csm.slack.com)<i class="fab fa-slack"></i>
