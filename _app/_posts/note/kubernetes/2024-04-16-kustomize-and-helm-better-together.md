---
layout: post
title: Helm and Kustomize better together
desc: ・ Helm et Kustomize fonctionnent mieux ensemble ・
category: note
tags: lesson
---
# TL; DR
To patch an Helm chart without modifying manually the template, you can combine Kustomize's [patch transformer](https://kubectl.docs.kubernetes.io/references/kustomize/builtins/#_patchtransformer_){% fai k8s %} and [Helm chart generator](https://kubectl.docs.kubernetes.io/references/kustomize/builtins/#_helmchartinflationgenerator_){% fai k8s %} .

# The premise
I guess like every other Helm charts, the [Dell CSM Helm charts](https://github.com/dell/helm-charts/blob/main/installation-wizard/container-storage-modules/values.yaml) {% fai %} see more and more variables being templatized.

This has proven to be challenging to maintain and a burden for users who want to customize original Helm charts.

For example, [here](https://github.com/dell/helm-charts/pull/385){% fai %} the contributor needs to control the [priority and preemption](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#priorityclass){% fai k8s %} of the CSI Driver for PowerScale Pod and pushed for a change.

Making that change in this Helm chart means for the maintainer of the repository to propagate that change in every other Helm charts (no less than 14 at the time of the writing) and of course document the new variables.

# The solution
Instead of waiting for a change to be released in the official chart we can use Kustomize to install a patched Helm chart.

In this case, we need to use the:
- The `helmCharts` generator to configure the deployment of the driver use the public repository
- The `patches` transformer to add the `priorityClassName` to the rendered files  

{% gist aacc92e4a95cff85d5c5693aedb7c980 %}

Once we have the files ready, we can render the Helm chart with the `kustomize build --enable-helm . `. It creates a `charts` directory you can use for installation with `kubectl apply -f charts`.


# Conclusion
Kustomize is a bliss to easily patch deployment and it the same trick can be used at scale with a GitOps agent like [Flux](https://fluxcd.io/flux/components/kustomize/kustomizations/) or [Argo CD](https://argo-cd.readthedocs.io/en/stable/user-guide/kustomize/).

This is indeed better to combine it with a GitOps agent since, by using Helm for template rendering and `kubectl` to apply the configuration we lose all the Helm features like `helm ls`, `helm uninstall`, `helm update`, etc. 

# Sources
- [Exhaustive example](https://github.com/kubernetes-sigs/kustomize/blob/master/examples/chart.md) {% fai %} using Helm generator from official repo
- [Using CSM with Flux/Azure Arc]({% post_url note/kubernetes/2022-07-10-azure-arc-csm %}) {% fai fa-solid fa-arrows-to-eye %}
- [Medium blog on the same topic](https://medium.com/@tharukam/generate-kubernetes-manifests-with-helm-charts-using-kustomize-2f82ab5c5f11) with more details on the same topic