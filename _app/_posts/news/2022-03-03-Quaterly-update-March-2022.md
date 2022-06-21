---
layout: post
title: Dell Container Storage Modules 1.2 release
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

- [CSM Features](#csm-features)
  - [New CSM operator!](#new-csm-operator)
  - [Replication support with PowerScale](#replication-support-with-powerscale)
- [CSI features](#csi-features)
  - [Across portfolio](#across-portfolio)
  - [`fsGroupPolicy` support](#fsgrouppolicy-support)
  - [Standalone Helm install](#standalone-helm-install)
  - [Volume Health Monitoring support](#volume-health-monitoring-support)
  - [Pave the road for full opensource!](#pave-the-road-for-full-opensource)
  - [Google Anthos 1.9](#google-anthos-19)
  - [NFSv4 POSIX and ACL support{% fai linux %}](#nfsv4-posix-and-acl-support-fai-linux-)
- [Useful links](#useful-links)

# CSM Features
## New CSM operator!
The [Dell Container Storage Modules (CSM)](https://github.com/dell/csm){% fai gh %} are modules that aim to add data services and features that are not in the scope of the CSI specification today. With an ever-growing ecosystem and added features, the deployment of a driver and affiliated  modules needs to be [carefully studied before beginning the deployment](https://dell.github.io/csm-docs/docs/faq/#is-the-container-storage-module-xyz-available-for-my-array){% fai dell %}.

The new operator goals are to :
* Be a one-stop-shop for all Dell CSI driver and Container Storage Modules deployment
* Ease the install and upgrade operations
* Leverage the Operator framework to give a clear status on the deployment of the resources
* Be certified by RedHat Openshift

In the short/middle term, the CSM Operator will deprecate the experimental CSM Installer.

## Replication support with PowerScale
For disaster recovery protection, PowerScale implements the data replication between appliances via the feature named [SyncIQ](https://www.delltechnologies.com/asset/en-us/products/storage/industry-market/h8224-replication-isilon-synciq-wp.pdf).

The SyncIQ replicates the data between two sites, one being read-write while the other is read-only ; just like with different Dell storage backends with async or sync replication.

The role of the CSM replication module and underlying CSI driver will be to provision the volume within Kubernetes clusters and prepare the export configurations, quotas, etc..

The CSM Replication for PowerScale has been designed and implemented in such a way that it won't collide with your existing Superna Eyeglass DR utility.

A live-action demo will be posted soon on : [https://www.youtube.com/user/itzikreich/](https://www.youtube.com/user/itzikreich/search?query=CSM){% fai fa-brands fa-youtube %}

# CSI features

## Across portfolio
This release gives for every driver the:

* Support of OpenShift 4.9
* Support of Kubernetes 1.23
* Support of [CSI Spec 1.5](https://kubernetes-csi.github.io/docs/){% fai k8s %}
* Update latest [UBI-minimal image](https://catalog.redhat.com/software/containers/ubi8/ubi-minimal){% fai rh %}
* Support of [`fsGroupPolicy`](#fsgrouppolicy-support)


## `fsGroupPolicy` support
Kubernetes v1.19 introduced the [`fsGroupPolicy`](https://kubernetes-csi.github.io/docs/support-fsgroup.html){% fai k8s %} to give more control to the CSI driver over the permission sets in the [`securityContext`](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/#configure-volume-permission-and-ownership-change-policy-for-pods){% fai k8s %}. 

There are three possible options :
* `None` ; which means the `fsGroup` directive from the `securityContext` will be ignored
* `File` ; which means the `fsGroup` directive will be applied on the volume ; that is the default setting for NAS systems like PowerScale or Unity-File
* `ReadWriteOnceWithFSType` ; which means the `fsGroup` directive will be applied on the volume if it has `fsType` defined and is `ReadWriteOnce` ; that is the default setting for block systems like PowerMax, PowerStore-Block, etc. 

In all cases, Dell CSI drivers let `kubelet` do the change ownership operations and do not do it at the driver level.


## Standalone Helm install
Drivers for PowerFlex and Unity can now be installed with the help of the install scripts we provide under `dell-csi-installer` directory.

Standalone helm chart helps to easily integrate it with the agent for Continuous Deployment like [Flux](https://fluxcd.io/) or [Argo CD](https://argo-cd.readthedocs.io/en/stable/).

Note that to ensure you install the driver on the supported Kubernetes version, the helm charts take advantage of the [`kubeVersion` field](https://helm.sh/docs/topics/charts/#the-kubeversion-field){% fai fa-solid fa-helmet-battle %}. This field is clunky with Kubernetes distribution using labels in `kubectl version` (e.g. `v1.21.3-`**`mirantis`**`-1`, `v1.20.7-`**`eks`**`-1-20-7`).

## Volume Health Monitoring support
Drivers for [PowerFlex](https://github.com/dell/csi-powerflex/blob/main/helm/csi-vxflexos/values.yaml#L76){% fai gh %} and [Unity](https://github.com/dell/csi-unity/blob/main/helm/csi-unity/values.yaml#L86){% fai gh %} implement the [Volume Health Monitoring](https://kubernetes-csi.github.io/docs/volume-health-monitor.html){% fai k8s %}.

That feature being in alpha in Q1-2022, is disabled by default.

Once enabled, the drivers will expose the [standard storage metrics](https://github.com/kubernetes/kubernetes/blob/master/test/e2e/storage/volume_metrics.go){% fai k8s %} like capacity usage, inode usage, etc. through, the [Kubernetes `/metrics` endpoint](https://kubernetes.io/docs/concepts/cluster-administration/system-metrics/){% fai k8s %}.

The metrics will flow natively in [popular dashboards](https://grafana.com/grafana/dashboards/11455) like the ones built-in Openshift Monitoring:
![Image](assets/img/csi_volume_health.png){: .size-small}


## Pave the road for full opensource!
Every Dell Drivers and dependencies like [gopowerstore](https://github.com/dell/gopowerstore){% fai gh %}, [gobrick](https://github.com/dell/gofsutil){% fai gh %}, and [more](https://github.com/orgs/dell/repositories?language=&q=go&sort=&type=all){% fai gh %} are now all on Github and will be fully open-sourced.

The umbrella project is and remains [https://github.com/dell/csm](https://github.com/dell/csm){% fai gh %}, from which you can open tickets, see the roadmap, etc.

## Google Anthos 1.9
The [partnership with Google](https://cloud.google.com/anthos/docs/resources/partner-storage#dell){% fai fa-brands fa-google %} continues, and the latest CSI drivers for PowerScale & PowerStore support [Anthos v1.9](https://cloud.google.com/anthos/docs/setup/on-premises){% fai fa-brands fa-google %}.

## NFSv4 POSIX and [ACL support](https://linux-nfs.org/wiki/index.php/ACLs){% fai linux %}
Both [CSI PowerScale](https://dell.github.io/csm-docs/docs/csidriver/features/powerscale/#configurable-permissions-for-volume-directory){% fai fa-solid fa-container-storage %} and now PowerStore allows setting the default permission for the newly created volume.

You can use [POSIX octal notation](https://en.wikipedia.org/wiki/File-system_permissions#Numeric_notation){% fai wiki %} or ACL. 

In PowerScale, you can use plain ACL or the built-in values like : `private_read`, `private`, `public_read`, `public_read_write`, `public` or [custom ones](https://www.osc.edu/book/export/html/4523){% fai linux %}; and in PowerStore you can use [the custom ones](https://www.osc.edu/book/export/html/4523){% fai linux %} like : `A::OWNER@:RWX,A::GROUP@:RWX`, `A::OWNER@:rxtncy`, etc.

# Useful links

For more details you can :

* Watch CSM demos on our VP Youtube channel : [https://www.youtube.com/user/itzikreich/](https://www.youtube.com/user/itzikreich/search?query=CSM)<i class="fab fa-youtube"></i>
* Read the [FAQs](https://dell.github.io/csm-docs/docs/faq/)
* Subscribe to Github notification and be informed of the latest releases on: [https://github.com/dell/csm](https://github.com/dell/csm)<i class="fab fa-github"></i>
* Ask for help or chat with us on [Slack](https://dellcustomer.slack.com/messages/kubernetes-general)<i class="fab fa-slack"></i>
