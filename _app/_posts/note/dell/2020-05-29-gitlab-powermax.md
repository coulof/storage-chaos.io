---
layout: post
title: Gitlab CI/CD with CSI PowerMax
desc: ・ Intégration d'un processus CI/CD Gitlab avec CSI PowerMax ・
category: note
tags: dell
---

TL; DR
======
Watch the [basic deployment](https://youtu.be/dfKPWqKMuGk)<i class="fab fa-youtube"  style="color:{{page.scheme-link}}"></i> & [snapshot based deployment](https://youtu.be/6sClYeToXRg)<i class="fab fa-youtube"  style="color:{{page.scheme-link}}"></i> videos on Youtube and check the [.gitlab-ci-cd.yaml](https://gitlab.com/coulof/todos)<i class="fab fa-gitlab"  style="color:{{page.scheme-link}}"></i> on Gitlab.

The premise
===========
For the fisrt release of the [CSI Driver for PowerMax](https://github.com/dell/csi-powermax)<i class="fab fa-github"  style="color:{{page.scheme-link}}"></i> we wanted to show how the PV dynamic provisioning and snapshot capabilities.

To present a realistic scenario used Gitlab CI/CD, its [Kubernetes runner](https://docs.gitlab.com/ee/user/project/clusters/add_remove_clusters.html#adding-and-removing-kubernetes-clusters) and the CSI Driver off course.

The application itself is a fork of the [VueJS example app TODO](https://vuejs.org/v2/examples/todomvc.html)<i class="fab fa-vuejs" style="color:{{page.scheme-link}}"></i> which we modified to use [Sinatra as an API provider](https://gitlab.com/coulof/todos/-/blob/master/server.rb)<i class="fas fa-gem" style="color:#CC342D"></i> and sqlite to store the TODOs.

The concept is to create an environment per branch and on branch creation we start from a snapshot of the production DB.

Most of the magic on the storage layer happens in the [PVC](https://gitlab.com/coulof/todos/-/blob/master/deploy/todos/templates/pvc.yaml) and [Snap](https://gitlab.com/coulof/todos/-/blob/master/deploy/todos/templates/snap.yaml) definitions:

```yaml
{{ if eq .Values.tag "latest"}}
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: todosdb{{ .Values.tag }}
  namespace: {{ .Values.ns }}
spec:
  accessModes:
  - ReadWriteOnce
  volumeMode: Filesystem
  resources:
    requests:
      storage: 2Gi
  storageClassName: {{ .Values.sc }}
{{ else }}
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: todosdb{{ .Values.tag }}
  namespace: {{ .Values.ns }}
spec:
  storageClassName: {{ .Values.sc }}
  dataSource:
    name: todosdblatest-snap-{{ .Values.tag }}
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
{{ end }}
```

> **Note** : The current version of the CSI driver (v1.2) the snapshot API is v1alpha1.


Videos
======
For a live demo of the 
<iframe height="560" src="https://www.youtube.com/embed/dfKPWqKMuGk" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

<iframe height="560" src="https://www.youtube.com/embed/6sClYeToXRg" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>