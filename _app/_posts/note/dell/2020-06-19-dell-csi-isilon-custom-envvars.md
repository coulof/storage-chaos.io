---
layout: post
title: Pod uses dynamic environment variable
desc: ・ Configurer le driver CSI PowerScale/Isilon dans un environement avec plusieurs réseaux ・
category: note
tags: lesson
---

TL; DR
======
This post is build-up on the [Merge ConfigMap and Secrets]({% post_url note/kubernetes/2020-05-28-configmap-and-secret %})<i class="fas fa-save"></i> post.
It is another use of [initContainers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)<i class="fas fa-dharmachakra"></i>, [templating](https://docs.ruby-lang.org/en/master/ERB.html)<i class="fas fa-gem" style="color:#CC342D"></i> and [entrypoint](https://docs.docker.com/engine/reference/builder/#entrypoint)<i class="fab fa-docker"></i> to customize a container startup.

The premise
===========
I worked on a Kubernetes architecture where the hosts of the cluster had several NIC Cards connected to different networks (one to expose the services, one for management, one for storage, etc.).

When to create and mount an NFS volume, the [CSI driver for PowerScale/Isilon](https://github.com/dell/csi-isilon/)<i class="fab fa-github"></i> passes a client IP that is used to create the export array-side.
The driver picks the IP return by the fieldRef[^1] `status.hostIP`, as you can see [here](https://github.com/dell/csi-isilon/blob/master/helm/csi-isilon/templates/node.yaml#L113))<i class="fab fa-github"></i>.

The problem is that IP is used to serve Kubernetes services (aka the Internal IP displayed by `kubectl get node -o wide`). So how to change that value to use the storage network-related IP ?

The implementation
==================
In my setup, I know which NIC card connects to which network (in this case `ens33`).
The patch to the native [csi-isilon](https://github.com/dell/csi-isilon/)<i class="fab fa-github"></i> deployment aims to :
1. Have a simple way to get the IP address of a specific NIC card
2. Pass that information on the driver startup

The first piece of configuration is to create a custom [entrypoint](https://docs.docker.com/engine/reference/builder/#entrypoint)<i class="fab fa-docker"></i> that will set the `X_NODE_IP` variable with the proper.

Here I use an [ERB](https://docs.ruby-lang.org/en/master/ERB.html)<i class="fas fa-gem" style="color:#CC342D"></i> template in which I call the `ip addr` [command in a subshell](https://ruby-doc.org/core-2.7.1/Kernel.html#method-i-60)<i class="fas fa-gem" style="color:#CC342D"></i> with `%x@ @` syntax, then I extract the IP with the [substring](https://ruby-doc.org/core-2.7.1/String.html#method-i-5B-5D)<i class="fas fa-gem" style="color:#CC342D"></i> `[/inet\s+(\d+(\.\d+){3})/,1]`. If you use IPv6 or another NIC card you can easily adjust it at line 9 of the following snippet.

It is not displayed in the configuration above, but the `ip addr` command works because the Isilon Node Pod has access to the host network thanks to ```hostNetwork: true``` in its definition.
{% gist d4260e4e17910bbdefbbecce4286074f nodeip-configmap.yaml %}


The second step is to add an [initContainers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)<i class="fas fa-dharmachakra"></i> to the [DaemonSet](https://github.com/dell/csi-isilon/blob/master/helm/csi-isilon/templates/node.yaml)<i class="fab fa-github"></i> to generate a new entrypoint, and then force the driver Pod to use the new entrypoint :
{% gist d4260e4e17910bbdefbbecce4286074f isilon-ds.yaml %}

To apply the patch you can create the config map with :
```shell
kubectl create -f nodeip-configmap.yaml
```

And patch the Isilon daemon set with :
```
kubectl patch daemonset isilon-node -n isilon --patch "$(cat isilon-ds.patch)"
```

Wrap-up
=======
The same tools (ERB, ConfigMap, initContainer, Entrypoint), can be use to tune pretty much any Kubernetes Pod deployments to customize or add extra-capabilities to your Pod startup (integration with [Vault](https://www.vaultproject.io/)<i class="fas fa-key"></i>, tweak program startup, etc.).

[^1]: The list of fieldRef possible values is documented [here](https://kubernetes.io/docs/tasks/inject-data-application/downward-api-volume-expose-pod-information/#capabilities-of-the-downward-api)<i class="fas fa-dharmachakra"></i>,
