---
layout: post
title: Gitlab CI/CD with CSI PowerMax
desc: ・ Intégration d'un processus CI/CD Gitlab avec CSI PowerMax ・
category: note
tags: dell
---

TL; DR
======
Watch the [basic deployment](https://youtu.be/dfKPWqKMuGk)<i class="fab fa-youtube"  style="color:{{page.scheme-link}}"></i> & [snapshot-based deployment](https://youtu.be/6sClYeToXRg)<i class="fab fa-youtube"  style="color:{{page.scheme-link}}"></i> videos on Youtube and check the [.gitlab-ci-cd.yaml](https://gitlab.com/coulof/todos)<i class="fab fa-gitlab"  style="color:{{page.scheme-link}}"></i> on Gitlab.

The premise
===========
For the first release of the [CSI Driver for PowerMax](https://github.com/dell/csi-powermax)<i class="fab fa-github"  style="color:{{page.scheme-link}}"></i> we wanted to show how the PV dynamic provisioning and snapshot capabilities.

To present a realistic scenario, we used Gitlab CI/CD, its [Kubernetes runner](https://docs.gitlab.com/ee/user/project/clusters/add_remove_clusters.html#adding-and-removing-kubernetes-clusters)<i class="fab fa-gitlab"  style="color:{{page.scheme-link}}"></i>, and the CSI Driver off course.

The application itself is a fork of the [VueJS example app TODO](https://vuejs.org/v2/examples/todomvc.html)<i class="fab fa-vuejs" style="color:{{page.scheme-link}}"></i>, which we modified to use [Sinatra as an API provider](https://gitlab.com/coulof/todos/-/blob/master/server.rb)<i class="fas fa-gem" style="color:#CC342D"></i> and SQLite to store the TODOs.


The implementation
==================
The concept is:
* the master branch corresponds to the latest image and is the production environment
* anytime we push a new branch to GitLab we:
  * build the image
  * take a snapshot of PV from production
  * create an [environment](https://docs.gitlab.com/ee/ci/environments/)<i class="fab fa-gitlab"  style="color:{{page.scheme-link}}"></i> to access the new app
* new commits on the branch will keep using their own environment with an independent PV
* on branch merge:
  * the dedicated environment and related PV are deleted
  * the production is redeployed with the latest image

Most of the magic on the storage layer happens in the [PVC](https://gitlab.com/coulof/todos/-/blob/master/deploy/todos/templates/pvc.yaml)<i class="fab fa-gitlab"  style="color:{{page.scheme-link}}"></i>, [Snap](https://gitlab.com/coulof/todos/-/blob/master/deploy/todos/templates/snap.yaml)<i class="fab fa-gitlab"  style="color:{{page.scheme-link}}"></i> definitions, and with the Helm variables.

we can see that, if the branch is the latest, we deploy a dedicated volume (i.e. only the first time). For every other branches we start from a snapshot taken at the time of the first branch creation.

Under the scene, we will have two independent volumes in PowerMax. For more deep-dive on PowerMax SnapVX (i.e. PowerMax local replicas) you can check that [white paper](https://www.dellemc.com/resources/en-us/asset/white-papers/products/storage/h13697-dell-emc-powermax-vmax-all-flash-timefinder-snapvx-local-replication.pdf)<i class="fas fa-laptop-code" style="color:{{page.scheme-link}}"></i>.


{% gist 25d38cc5fc58fa16df71f2e87dfcb840 pvc.yaml %}

To avoid, the storage box to be bloated by the project, we also defined a resource Quota on the namespace.

{% gist 25d38cc5fc58fa16df71f2e87dfcb840 quota.yaml %}



---
**Limitations**
> The current version of the CSI driver (v1.2) the snapshot API is v1alpha1 and not compatible with Kubernetes v1.17 and beyond.
> 
> A snapshot is only accessible from the [same namespace](https://kubernetes.io/blog/2019/12/09/kubernetes-1-17-feature-cis-volume-snapshot-beta/#importing-an-existing-volume-snapshot-with-kubernetes)<i class="fas fa-dharmachakra" style="color:{{page.scheme-link}}"></i> and cannot restore a volume on a different namespace.

Other tips
--------------
One of the [tricks](https://gitlab.com/coulof/todos/-/blob/master/.gitlab-ci.yml#L41)<i class="fab fa-gitlab"  style="color:{{page.scheme-link}}"></i> is is to put the Gitlab variable `CI_COMMIT_SHORT_SHA` in the helm template ; that way, we make sure it is re-proceed and therefore redeployed with the latest build by Helm.

Finally, to save some time in building the images, I used [local gems](https://gitlab.com/coulof/todos/-/blob/master/Dockerfile#L11)<i class="fab fa-gitlab"  style="color:{{page.scheme-link}}"></i>.

Videos
======
For a live demo, check the videos here:
<iframe height="560" src="https://www.youtube.com/embed/dfKPWqKMuGk" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

<iframe height="560" src="https://www.youtube.com/embed/6sClYeToXRg" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>