---
layout: post
title: Dell Container Storage Modules 1.3 release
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

The quarterly update for Dell CSI Drivers & [Dell Container Storage Modules (CSM)](https://github.com/dell/csm) is there !

The official changelog can be consulted on the [CHANGELOG directory of the CSM repository](https://github.com/dell/csm/blob/release-v1.3.0/CHANGELOG/CHANGELOG-1.3.0.md){%fai%}

- [CSM Features](#csm-features)
  - [CSM Operator](#csm-operator)
- [CSI features](#csi-features)
  - [Across portfolio](#across-portfolio)
  - [CSI PowerMax](#csi-powermax)
  - [CSI PowerScale](#csi-powerscale)
  - [CSI PowerStore](#csi-powerstore)
    - [Configurable Volume Attributes](#configurable-volume-attributes)
  - [`fsGroupPolicy` support](#fsgrouppolicy-support)
  - [Standalone Helm install](#standalone-helm-install)
  - [Volume Health Monitoring support](#volume-health-monitoring-support)
  - [Pave the road for full opensource!](#pave-the-road-for-full-opensource)
  - [Google Anthos 1.9](#google-anthos-19)
  - [NFSv4 POSIX and ACL support{% fai linux %}](#nfsv4-posix-and-acl-support-fai-linux-)
- [Useful links](#useful-links)

# CSM Features
## CSM Operator


# CSI features

## Across portfolio
This release gives for every driver the:

* Support of OpenShift 4.10
* Support of Kubernetes 1.24
* FSGroupPolicy now for all Dell storage backends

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


### Configurable Volume Attributes
[Configurable Volume Attributes](https://dell.github.io/csm-docs/docs/csidriver/features/powerstore/#configurable-volume-attributes-optional) allows the user to have more control over the volume provisioning.

Directly from the `PersistentVolumeClaim` we can add annotations that allow to :
* add a description to the volume 
* control the appliance on which the volume will be provision
* select the volume group
* etc.

Attributes are different depending on the volume type (block or file).

As usual the one and only official reference for the fields is the doc portal [here](https://dell.github.io/csm-docs/docs/csidriver/features/powerstore/#configurable-volume-attributes-optional).


## `fsGroupPolicy` support
Kubernetes v1.19 introduced the [`fsGroupPolicy`](https://kubernetes-csi.github.io/docs/support-fsgroup.html){% fai k8s %} to give more control to the CSI driver over the permission sets in the [`securityContext`](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/#configure-volume-permission-and-ownership-change-policy-for-pods){% fai k8s %}. 

There are three possible options :
* `None` ; which means the `fsGroup` directive from the `securityContext` will be ignored
* `File` ; which means the `fsGroup` directive will be applied on the volume ; that is the default setting for NAS systems like PowerScale or Unity-File
* `ReadWriteOnceWithFSType` ; which means the `fsGroup` directive will be applied on the volume if it has `fsType` defined and is `ReadWriteOnce` ; that is the default setting for block systems like PowerMax, PowerStore-Block, etc. 

In all cases, Dell CSI drivers let `kubelet` do the change ownership operations and do not do it at the driver level.

# Useful links

For more details you can :
* Read our VP blog post on the matter : [https://volumes.blog/2022/07/14/dell-container-storage-modules-csm-v1-3-are-now-available/](https://volumes.blog/2022/07/14/dell-container-storage-modules-csm-v1-3-are-now-available/)
* Watch CSM demos on our VP Youtube channel : [https://www.youtube.com/user/itzikreich/](https://www.youtube.com/user/itzikreich/search?query=CSM)<i class="fab fa-youtube"></i>
* Read the [FAQs](https://dell.github.io/csm-docs/docs/faq/)
* Subscribe to Github notification and be informed of the latest releases on: [https://github.com/dell/csm](https://github.com/dell/csm)<i class="fab fa-github"></i>
* Ask for help or chat with us on [Slack](https://dellcustomer.slack.com/messages/kubernetes-general)<i class="fab fa-slack"></i>

