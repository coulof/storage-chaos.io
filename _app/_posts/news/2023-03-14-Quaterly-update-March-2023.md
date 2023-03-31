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

- [CSI Features](#csi-features)
  - [Supported Kubernetes distributions](#supported-kubernetes-distributions)
  - [Installation Wizard](#installation-wizard)
  - [`cert-csi` Open-source](#cert-csi-open-source)
  - [Other features](#other-features)
- [CSM Features](#csm-features)
  - [CSM Operator adds PowerStore support](#csm-operator-adds-powerstore-support)
  - [CSM Resiliency PowerStore support](#csm-resiliency-powerstore-support)
  - [CSM Replication PowerFlex support](#csm-replication-powerflex-support)
  - [CSM Observability PowerMax support](#csm-observability-powermax-support)
- [Useful links](#useful-links)


# CSI Features

## Supported Kubernetes distributions
The newly supported Kubernetes distributions are :
* Kubernetes 1.26
* MKE 3.6
* RKE 1.4

> **_Note:_** Notably missing is Openshift 4.12 official qualification.
> There is no technical blocker to use Dell CSI driver and affiliated CSM modules.
> Indeed these modules have been tested against Kubernetes 1.25 which is Openshift 4.12 base.
> But you have to install them with Helm package manager and not the CSI or CSM Operators.

## Installation Wizard
One of the biggest new features for CSI in that release is the Installation Wizard.

If you are a faithful reader of this blog, you already know that Dell's CSI and CSM moved to pure helm charts and are distributed via our [helm chart repository](https://dell.github.io/helm-charts). This paved the way for the wizard installer !

Straight from the documentation portal, you can launch the wizard to configure and install the CSI and CSM modules for PowerStore and PowerMax. All the dependencies between CSI and CSM are managed.

The wizard doesn't aim to cover all use cases but gives an excellent default `values.yaml`, which can always be tuned later on.

It has never been easier to install CSI and CSM :

![Image](assets/img/csm-wizard.gif){: .size-small }

## `cert-csi` Open-source
[cert-csi](https://github.com/dell/cert-csi/releases) is Dell's test framework to validate and qualify drivers against the Kubernetes distributions.

If all tests from `cert-csi` pass, we call a platform (Linux OS + Kubernetes distribution) certified and officially supported by Dell Engineering and support structure.

With `cert-csi` open-sourced, the community can validate a platform, even if not in the support matrix yet.

You can refer to the [documentation portal](https://dell.github.io/csm-docs/docs/) for more details on the usage of that utility.

## Other features
The `dellctl images` CLI prints all the container images need by Dell CSI drivers.

PowerMax Metro volumes are now fully compliant with CSI specification for volume expansion, clone and snapshot.

# CSM Features

## CSM Operator adds PowerStore support
The CSM Operator is the future of the Operator framework for Dell CSI driver **and** Dell Container Storage Modules and now integrates the modules for PowerStore.


## CSM Resiliency PowerStore support
Kubernetes is notably conservative with StatefulSets on node failures; it won't reschedule them automatically and requires and administrator to [force the deletion of the pods](https://kubernetes.io/docs/tasks/run-application/force-delete-stateful-set-pod/).

CSM resiliency solves that problem (and more) by querying the backend storage and getting the volumes' status to allow rescheduling in a few seconds after a node is `NotReady` for Kubernetes.

PowerStore is now part of the supported storage backends !


## CSM Replication PowerFlex support
CSM replication supports PowerFlex and it is possible to combine it with an offering of [PowerFlex in AWS](https://aws.amazon.com/marketplace/pp/prodview-zyjp4svhlkggg).

For these types of designs, it is recommended to have low latency between the source and the target.

For example, below is the architecture of our lab:
![Image](assets/img/powerflex-replication-to-aws.png){: .size-small }

And the result of a replicated volume in PowerFlex UI in AWS:
![Image](assets/img/powerflex-ui-aws.png){: .size-small }


You can learn more about PowerFlex in AWS https://www.youtube.com/watch?v=05PgNK--Ht8 https://volumes.blog/2022/11/21/dell-powerflex-is-now-available-on-aws/


## CSM Observability PowerMax support
CSM Observability can collect PowerMax metrics, including the performance of the storage groups that back the PVC, the capacity on storage resource pool, and more.
![Image](assets/img/powermax-sg-perf.png){: .size-small }


# Useful links

Stay informed of the latest updates of Dell CSM eco-system by subscribing to :
* The [Dell CSM Github repository](https://infohub.delltechnologies.com/p/dell-container-storage-modules-1-5-release/)
* Our [DevOps & Automation Youtube playlist](https://www.youtube.com/watch?v=On85eebGhhE&list=PL2nlzNk2-VMHsKVguetbetbmxd4eMfc_X&index=24)
* The [Slack](https://dell-csm.slack.com)
