---
layout: post
title: Customize environment variables of CSI Isilon
desc: ・ Paramétrer les variables d'environnement pour le driver CSI Isilon ・
category: note
tags: wip
---

TL; DR
======
Let's have another use of [initContainers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/), templating and entrypoint to customize a container startup.

The premise
===========
