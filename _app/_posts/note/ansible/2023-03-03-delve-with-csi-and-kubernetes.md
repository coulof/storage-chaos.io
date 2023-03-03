---
layout: post
title: Use go debugger's delve with Kubernetes
category: note
tags: lesson
---

# Introduction
Some time ago I faced a bug where it was untrivial to understand the precise workflow.

One of the beauties of the open-source is that the user can also take the pilot seat ;-)

In this article, we will see how to compile the Dell CSI driver for PowerFlex with a debugger, configure the driver to allow remote debugging, and attach an IDE.

# Compilation

## Base image
First, it is important to know that Dell and RedHat are partners and all CSI/CSM containers are certified by RedHat.

This comes with a couple of constraints, one of them is that all containers use [UBI-minimal image](https://catalog.redhat.com/software/containers/ubi8/ubi-minimal){% fai fa-brands fa-redhat %} as a base-image and, to be certified, extra packages must come for a Redhat official repo.

CSI PowerFlex needs the [`e4fsprogs`](https://github.com/dell/csi-powerflex/blob/72b27acee7553006cc09df97f85405f58478d2e4/Dockerfile#L34){% fai %} package to format file systems in `ext4` that package is missing from the default UBI repo.

To install it you have a couple of options here :
1. If you build the image from a registered and subscribed RHEL host, the [repos of the server are automatically accessible](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux_atomic_host/7/html/getting_started_with_containers/using_red_hat_universal_base_images_standard_minimal_and_runtimes#adding_software_to_a_ubi_container_subscribed_host){% fai fa-brands fa-redhat %} from the UBI image. This only works with `podman build`.
2. You have a RedHat Satellite subscription and you can update the Dockerfile to point to that repo.
3. You can use a 3rd party repository.
4. You go the old way and you compile the package yourself (the source of that package is in UBI src repo)

In this post, we utilize an Oracle Linux mirror, which allows us to access binary-compatible packages without the need for registration or payment of a Satellite subscription.

The Oracle Linux 8 repo is :
```
[oracle-linux-8-baseos]
name=Oracle Linux 8 - BaseOS
baseurl=http://yum.oracle.com/repo/OracleLinux/OL8/baseos/latest/x86_64
gpgcheck = 0
enabled = 1
```

And we add it to the `Dockerfile` with a [`COPY`](https://github.com/coulof/csi-powerflex/blob/3002663e7986fe8bd2f7a640e385b4ff4ccfaac8/Dockerfile#L34){% fai %}.

## Delve

There are several debugger options available for Go, including the well-established GDB, a native solution like Delve, or an integrated debugger in your favorite IDE. For our purposes, we prefer to use Delve as it allows us to connect to a remote Kubernetes cluster. Additionally, our Dockerfile employs a multi-stage build approach, with one stage for compiling the driver and a final image containing the binary."



There are several debugger options available for Go, you can use the venerable [GDB](https://go.dev/doc/gdb){% fai fa-brands fa-golang %}, a native solution like like [delve](https://github.com/go-delve/delve){% fai %} or an integrated debugger in your favorite IDE.

For our purposes, we prefer to use Delve as it allows us to connect to a remote Kubernetes cluster

Our Dockerfile employs a [multi-staged build](https://docs.docker.com/build/building/multi-stage/){% fai fa-brands fa-docker %} approach, with one stage for [compiling the driver](https://github.com/coulof/csi-powerflex/blob/v2.5.0-delve/Dockerfile#L28){% fai %} and a  final image [containing the binary](https://github.com/coulof/csi-powerflex/blob/v2.5.0-delve/Dockerfile#L46){% fai %}.

In the build stage we download `delve` with :
```
RUN go get github.com/go-delve/delve/cmd/dlv
```

In the final image we copy the binary with:
```
COPY --from=builder /go/bin/dlv /
```

To achieve better results with the debugger, it is important to [disable optimizations](https://github.com/go-delve/delve/blob/master/Documentation/usage/dlv_exec.md){% fai %} when compiling the code.

This is done in the [`Makefile`](https://github.com/coulof/csi-powerflex/blob/3002663e7986fe8bd2f7a640e385b4ff4ccfaac8/Makefile#L35){% fai %} with:
```shell
CGO_ENABLED=0 GOOS=linux GO111MODULE=on go build -gcflags "all=-N -l"
```

After rebuilding the image with 'make docker' and pushing it to your registry, you need to expose the Delve port for the driver container.

You can achieve this by adding the following lines to your helm chart for the controller:
```yaml
          ports:
          - containerPort: 40000
```

Alternatively, you can use the `kubectl edit -n powerflex deployment` command to modify the Kubernetes deployment directly as displayed [here](https://github.com/coulof/csi-powerflex/blob/3002663e7986fe8bd2f7a640e385b4ff4ccfaac8/helm/csi-vxflexos/templates/controller.yaml#L331){% fai %}.


# Usage
Assuming that the build has been completed successfully and the driver is deployed on the cluster, we can expose the debugger socket locally by running the following command:

```shell
kubectl port-forward  -n powerflex pod/csi-powerflex-controller-uid 40000:40000
```

Next, we can open the project in our favorite IDE and ensure that we are on the **same branch** that was used to build the driver.

In the following screenshot I used [Goland](https://www.jetbrains.com/help/go/attach-to-running-go-processes-with-debugger.html#step-2-run-delve-on-the-host-machine){% fai fa-golang %} but [VSCode can do remote debugging](https://github.com/golang/vscode-go/wiki/debugging#connecting-to-headless-delve-with-target-specified-at-server-start-up){% fai %} too.

We can now connect the IDE to that forwarded socket and run the debugger live:
![](assets/img/delve/goland-config.gif)


And here is the result of a breakpoint on `CreateVolume` call:
![](assets/img/delve/goland.png)

The full code is here : [https://github.com/dell/csi-powerflex/compare/main...coulof:csi-powerflex:v2.5.0-delve](https://github.com/dell/csi-powerflex/compare/main...coulof:csi-powerflex:v2.5.0-delve){% fai %}.

If you liked this information and need more deep-dive details on Dell CSI & CSM feel free to reach out on : [https://dell-iac.slack.com](https://dell-iac.slack.com){% fai fa-brands fa-slack %}.