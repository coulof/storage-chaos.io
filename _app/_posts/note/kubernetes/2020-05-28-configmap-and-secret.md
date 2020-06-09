---
layout: post
title: Merge ConfigMap and Secrets
desc: ・ Fusionner ConfigMap et Secrets ・
category: note
tags: lesson
---
TL; DR
======
To use a [Secret](https://kubernetes.io/docs/concepts/configuration/secret/)<i class="fas fa-dharmachakra" style="color:{{page.scheme-link}}"></i> value within a [ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/)<i class="fas fa-dharmachakra" style="color:{{page.scheme-link}}"></i> you can use an [initContainer](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)<i class="fas fa-dharmachakra" style="color:{{page.scheme-link}}"></i> to call a [template engine](https://en.wikipedia.org/wiki/ERuby)<i class="fab fa-wikipedia-w" style="color:{{page.scheme-link}}"></i>.

The premise
===========
In the [previous post](kubernetes-event-monitoring.html), I presented how to use [kubernetes-event-exporter]() <i class="fab fa-github" style="color:{{page.scheme-link}}"></i> with Elasticsearch.

One of the problems I faced is that the tool doesn't follow the configuration guidelines from the [12-factor app](https://12factor.net/config) methodology.

That is to say, we have to put the credentials in the YAML configuration rather than in environment variable :-(

As for Kubernetes, it doesn't allow us to mix Secret values within ConfigMap.

The solution
============
To solve that issue, we have 3 components:
1. the `Secret` as-is
2. the `ConfigMap` which will have the configuration as a __template__
3. the `initContainer` that will merge the two

SecretMap
---------
The secret comes from the [ECK Operator](https://www.elastic.co/elastic-cloud-kubernetes) ; we can get it with `kubectl get secrets quickstart-es-elastic-user -o yaml` :
```yaml
apiVersion: v1
kind: Secret
data:
  elastic: YU80bnc4NzZWMXBWMThOZThqOFlnOE1r
```

ConfigMap
---------
In the case of [k8s-events-reporting](https://github.com/coulof/k8s-events-reporting)<i class="fab fa-github" style="color:{{page.scheme-link}}"></i> the ConfigMap looks like this:

{% gist a9c73d015facf180a70d3e9dee4bd101 configmap.yaml %}

The important piece is the last line, `<=% %>` is the erb syntax to call ruby code, and [ENV](https://ruby-doc.org/core-2.7.0/ENV.html)<i class="fas fa-gem" style="color:#CC342D"></i> is a hash to acces the environment variables.
 
Why [ERB](https://docs.ruby-lang.org/en/master/ERB.html)<i class="fas fa-gem" style="color:#CC342D"></i>?
----------
1. Because I ♥ Ruby !
2. Because the erb command line comes with the [ruby docker official image](https://hub.docker.com/_/ruby)<i class="fab fa-docker" style="color:{{page.scheme-link}}"></i> (there is no need for a custom Dockerfile and therefore no maintenance)

initContainer
-------------
Last but not least, here is the `Deployment` with the initContainer `config` that will craft the config file from both the `Secret` passed as an environment variable and the `ConfigMap` template. The `event-exporter` container can later use that file.

{% gist a9c73d015facf180a70d3e9dee4bd101 deploy.yaml %}
