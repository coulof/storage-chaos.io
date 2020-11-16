---
layout: post
title: CSI credentials in Vault
desc: ・  ・
category: note
tags: wip
---

TL; DR
======
The implementation chapter gives all the steps to use Vault as a repository for your VxFlexOS crendentials.


The premise
===========
[Vault](https://www.vaultproject.io/)<i class="fas fa-key"></i> is popular tool to store and manage secrets.
It comes with plenty of features and capabilities

We assume that you are already familiar with 

The implementation
==================
The same procedure can apply to all the DellEMC CSI drivers that uses (one key-pair)[^1]. 
You will have to adapt the path and variable names to the according driver.

The following 

## Create the vault secret

```
vault kv put secret/vxflexos/lglbx200 username="flo" password="ChangeMe1!"
vault kv get secret/vxflexos/lglbx200
```

## Enable Kubernetes auth

```
vault write auth/kubernetes/config \
        token_reviewer_jwt="$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)" \
        kubernetes_host="https://$KUBERNETES_PORT_443_TCP_ADDR:443" \
        kubernetes_ca_cert=@/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
```

## Map Vault's role to Kubernetes ServiceAccount
```
vault policy write vxflexos - <<EOF
path "secret/data/vxflexos/*" {
  capabilities = ["read"]
}
EOF
```

```
vault write auth/kubernetes/role/vxflexos \
        bound_service_account_names="*" \
        bound_service_account_namespaces=vxflexos \
        policies=vxflexos \
        ttl=5m
```

```
vxflexos          default                              1         6d22h
vxflexos          vxflexos-controller                  1         6d22h
vxflexos          vxflexos-node                        1         6d22h
```

## Patch driver deployment
{% raw %}
```
spec:
  template:
    metadata:
      annotations:
        vault.hashicorp.com/agent-inject: "true"
        vault.hashicorp.com/agent-inject-status: "update"
        vault.hashicorp.com/role: "vxflexos"
        vault.hashicorp.com/agent-inject-secret-custom_entrypoint.sh: "secret/data/vxflexos/lglbx200"
        vault.hashicorp.com/agent-inject-template-custom_entrypoint.sh: |
            {{- with secret "secret/data/vxflexos/lglbx200" -}}
            export X_CSI_VXFLEXOS_USER={{ .Data.data.username }}
            export X_CSI_VXFLEXOS_PASSWORD={{ .Data.data.password }}
            /csi-vxflexos.sh
            {{- end }}
    spec:
      dnsPolicy: ClusterFirstWithHostNet
      containers:
        - name: driver
          command: ["bash", "/vault/secrets/custom_entrypoint.sh"]
```
{% endraw %}

```
 kubectl patch statefulsets.apps -n vxflexos --patch "$(cat patch-inject-credentials-entrypoint.yaml)" vxflexos-controler
 kubectl patch daemonsets.apps -n vxflexos --patch "$(cat patch-inject-credentials-entrypoint.yaml)" vxflexos-node
```

```
NAME                       READY   STATUS    RESTARTS   AGE
vxflexos-controller-0      5/5     Running   0          27s
vxflexos-node-f8b4j        3/3     Running   0          10s
```

## (Optional) Cleanup the secret
It is probably safer to set the password to an empty or dummy value with something like :
```
kubectl patch secrets -n vxflexos vxflexos-creds --type json -p='[{"op": "replace", "path": "/data/password", "value":""}]'
```

I choose not to remove the secret entirely as it is a pre-check from the driver installer.

## To be done
Auto restart with a kill -HUP
https://github.com/kubernetes/kubernetes/issues/24957

## Sources
https://learn.hashicorp.com/vault/kubernetes/sidecar
https://github.com/hashicorp/vault-guides.git
https://www.vaultproject.io/docs/platform/k8s/injector
https://www.vaultproject.io/docs/auth/kubernetes


[^1] In the case of csi-unity with multi-array support a different template is necessary
