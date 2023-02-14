---
layout: post
title: Dell Container Storage Modules 1.5 release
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

The release of our flagship products for storage management in Cloud-native App Dell CSI Drivers & [Dell Container Storage Modules (CSM)](https://github.com/dell/csm) is there !

The official changelog can be consulted on the [CHANGELOG directory of the CSM repository](https://github.com/dell/csm/blob/release-v1.5.0/CHANGELOG/CHANGELOG-1.5.0.md){%fai%}

- [CSM Features](#csm-features)
  - [CSM Operator](#csm-operator)
  - [(tech-preview) CSM Application mobility](#tech-preview-csm-application-mobility)
- [CSI features](#csi-features)
  - [CSI PowerMax](#csi-powermax)
  - [CSI PowerScale](#csi-powerscale)
  - [CSI PowerStore](#csi-powerstore)
  - [CSI PowerFlex](#csi-powerflex)
- [Useful links](#useful-links)

# CSM Features
## CSM Operator
The CSM Operator, which is still in tech-preview, allows the management to CSI driver and its Dell Container Storage Modules at once, as opposite to the CSI Operator which manages CSI only.

CSM 1.5 comes with the support for PowerFlex CSI Driver, the Authorization Proxy Server and the Observability for PowerFlex & PowerScale.

## (tech-preview) CSM Application mobility
Also, and for the first time on that channel a live demo of the CSM Application Mobility:
<iframe width="560" height="315" src="https://www.youtube.com/embed/ZpoMOJ6ajJU" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
# CSI features

This release gives for every driver the support of:
* OpenShift 4.11
* Kubernetes 1.25

## CSI PowerMax
* Support for standalone Helm Chart install, which enables easier deployment from agent like fluxCD or ArgoCD. The tradeoff is that you have to make sure all the pre-requisites are there (iscsi service, multipath, etc.)
* SRDF Metro support across Namespaces, it means that you can create a fault domain for multiple namespaces at once & you don't need to create a `storageClass` per RDF Group.
* Filter Topology Keys,
* Migrate volume from replicated to normal and vice-versa with help of [annotations](https://dell.github.io/csm-docs/docs/replication/migrating-volumes/){% fai %}. note that it only works with synchronous and asynchronous replication ; not metro.

## CSI PowerScale
* Configurable path length, in case your base path is longer than 128 characters you can configure the driver to allow longer path in the variable named `maxPathLen`.

## CSI PowerStore
* NVMe-over-FC is now supported ; note that the more popular NVMe-over-TCP wass already supported since the driver version 2.2.0
* VolumeGroupSnapshot Support to be able to snap multiple PV at once

## CSI PowerFlex
* Support for QoS

<iframe width="560" height="315" src="https://www.youtube.com/embed/0PC6UfQr4MA" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

# Useful links

For more details you can :
* The [Dell Technologies blog announcement](https://infohub.delltechnologies.com/p/dell-container-storage-modules-1-5-release/)
* Watch CSM demos on our Youtube channel : [https://www.youtube.com/user/itzikreich/](https://www.youtube.com/playlist?list=PL2nlzNk2-VMHsKVguetbetbmxd4eMfc_X)<i class="fab fa-youtube"></i>
* Read the [FAQs](https://dell.github.io/csm-docs/docs/faq/)
* Subscribe to Github notification and be informed of the latest releases on: [https://github.com/dell/csm](https://github.com/dell/csm)<i class="fab fa-github"></i>
* Ask for help or chat with us on [Slack](https://dell-csm.slack.com)<i class="fab fa-slack"></i>
