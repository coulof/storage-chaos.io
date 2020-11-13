---
layout: post
title: PersistentVolume static provisioning
desc: ・ Chargement statique des PersistentVolume ・
category: note
author: frank_and_flo
tags: dell
---
TL; DR
======
In this article, we will discuss and present a script ([ingest-static-pv.sh](https://github.com/coulof/dell-csi-static-pv){% fai %}) for Persistent Volume [static provisioning](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#static){% fai k8s %} of Dell CSI Drivers for [PowerMax](https://github.com/dell/csi-powermax){% fai %}, [PowerStore](https://github.com/dell/csi-powerstore){% fai %}, [PowerScale](https://github.com/dell/csi-powerscale){% fai %}, [PowerFlex](https://github.com/dell/csi-vxflexos){% fai %}, and [Unity](https://github.com/dell/csi-unity){% fai %}.

The premise
===========
As part of an OpenShift migration project from one cluster to a new one, we wanted to ease the transition by loading the existing persistent storage in the new cluster.

- [TL; DR](#tl-dr)
- [The premise](#the-premise)
- [Concepts for static provisioning](#concepts-for-static-provisioning)
  - [`PersistentVolume` static provisioning](#persistentvolume-static-provisioning)
  - [`reclaimPolicy`](#reclaimpolicy)
  - [`Provisioner`](#provisioner)
  - [`volumeHandle`](#volumehandle)
    - [PowerMax](#powermax)
    - [PowerStore](#powerstore)
    - [PowerScale](#powerscale)
    - [PowerFlex](#powerflex)
    - [Unity](#unity)
- [`ingest-static-pv.sh` ; step by step with PowerMax](#ingest-static-pvsh--step-by-step-with-powermax)
  - [Get the volume details](#get-the-volume-details)
  - [Confirm the Provisioner and StorageClass](#confirm-the-provisioner-and-storageclass)
  - [Prepare the `volumeHandle` value](#prepare-the-volumehandle-value)
  - [Dry-run](#dry-run)
  - [And run it for real !](#and-run-it-for-real-)
  - [Map the PVC to a Pod](#map-the-pvc-to-a-pod)
- [Conclusion](#conclusion)

Concepts for static provisioning
================================
Before we dive into the implementation, let us review some Kubernetes concepts that back the static provisioning.
## `PersistentVolume` static provisioning
The [static provisioning](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#static){% fai k8s %}, as opposite to [dynamic provisioning](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#dynamic){% fai k8s %}, is the action of creating `PersistentVolume` upfront to they are ready to be consumed later by a `PersistentVolumeClaim`.

## `reclaimPolicy`
Each `StorageClass` has a [`reclaimPolicy`](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#reclaiming){% fai k8s %} that tells Kubernetes what to do with a volume once it is released from it usage. Every Dell drivers support the [`Retain`](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#retain){% fai k8s %} and [`Delete`](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#delete){% fai k8s %} policies.

If set to `Delete`, the Dell drivers will remove the volume and other objects (like the exports, quotas, etc.) on the backend array. If set to `Retain`, only the Kubernetes objects (`PersistentVolume`, `VolumeAttachment`) will be deleted. With `Retain`, it is up to the storage administrator to cleanup or not.

The `reclaimPolicy` is inherited in the `PersistentVolume` under the attribute `persistentVolumeReclaimPolicy`.
It is possible to change a [`persistentVolumeReclaimPolicy`](https://kubernetes.io/docs/tasks/administer-cluster/change-pv-reclaim-policy/) at any point in time with a `kubectl edit pv [my_pv]` or command like :
```
kubectl patch pv [my_pv] -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

## `Provisioner`
The [provisioner](https://kubernetes.io/docs/concepts/storage/storage-classes/#provisioner) gives the driver to be used for the volume provisioning. The Dell drivers defaults are:
```
NAME                 PROVISIONER                  RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
isilon (default)     csi-isilon.dellemc.com       Delete          Immediate              true                   15d
powermax (default)   csi-powermax.dellemc.com     Delete          Immediate              true                   46d
powermax-xfs         csi-powermax.dellemc.com     Delete          Immediate              true                   46d
powerstore (default) csi-powerstore.dellemc.com   Delete          WaitForFirstConsumer   true                   22h
powerstore-nfs       csi-powerstore.dellemc.com   Delete          WaitForFirstConsumer   true                   22h
powerstore-xfs       csi-powerstore.dellemc.com   Delete          WaitForFirstConsumer   true                   22h
unity (default)      csi-unity.dellemc.com        Delete          Immediate              true                   20d
unity-iscsi          csi-unity.dellemc.com        Delete          Immediate              true                   20d
unity-nfs            csi-unity.dellemc.com        Delete          Immediate              true                   20d
vxflexos (default)   csi-vxflexos.dellemc.com     Delete          WaitForFirstConsumer   true                   29d
vxflexos-xfs         csi-vxflexos.dellemc.com     Delete          WaitForFirstConsumer   true                   29d
```

[csi-powerstore](https://github.com/dell/csi-powerstore){% fai %} and [csi-powermax](https://github.com/dell/csi-powermax){% fai %} drivers allow you to tweak the provisioner. It enables you to spin multiple instances of the driver in the same cluster and, therefore, connect to different array or create more granular `StorageClass`.

To do so you can, during the installation, edit the variable [`driverName`](https://github.com/dell/csi-powerstore/blob/09afdf03a3cea66ed0c3795bb8d8714474cf57b9/helm/csi-powerstore/values.yaml#L2){% fai %} for PowerStore and the variable [`customDriverName`](https://github.com/dell/csi-powermax/blob/f16597ff8f2c725e552096fff8ab3b5c6c4b03a5/helm/csi-powermax/values.yaml#L4){% fai %} for PowerMax.

## `volumeHandle`
The `volumeHandle` is the unique identifier of the volume created on the storage backend and returned by the CSI driver during the volume creation. Any call by the CSI drivers on a volume will reference that unique id.

What follows is probably the most important piece of this article. We will list for each Dell driver how the `volumeHandle` is construct and how to load an existing volume as a PV.

### PowerMax
The PowerMax `volumeHandle` consists of:
```
    csi-<Cluster Prefix>-<Volume Prefix>-<Volume Name>-<Symmetrix ID>-<Symmetrix Vol ID>
    1          2               3              4             5              6
```

1. **csi-** is an hardcoded value
2. **Cluster Prefix**, is the value given during the installation of the driver in the variable named [`clusterPrefix`](https://github.com/dell/csi-powermax/blob/f16597ff8f2c725e552096fff8ab3b5c6c4b03a5/helm/csi-powermax/values.yaml#L40){% fai %}.
3. **Volume Prefix**, is the value given during the installation of the driver in the variable named [`volumeNamePrefix`](https://github.com/dell/csi-powermax/blob/f16597ff8f2c725e552096fff8ab3b5c6c4b03a5/helm/csi-powermax/values.yaml#L44){% fai %}.
4. **Volume Name**, is a random UUID given by the controller sidecar.
5. **Symmetrix ID** is the twelve characters long PowerMax identifier.
6. **Symmetrix Vol ID** is the LUN identifier.

The `volumeHandle` can be found in Unisphere for PowerMax under *Storage > Volumes*. Highlighting the volume will populate the window on the left showing this information.

The construction of the `volumeHandle` is given [here](https://github.com/dell/csi-powermax/blob/v1.4.0/service/controller.go#L720){% fai %} and you can test your `volumeHandle` is valid on [rubular](https://rubular.com/r/TSQDPIDss2K9Hb){% fai rb %} or directly from `STORAGECLASS=powermax VOLUMEHANDLE=help ingest-static-pv.sh`.

### PowerStore
The PowerStore `volumehandle` is just volume’s or NFS share ID. For example:
```
    volumeHandle: 880fb26c-9a94-4565-9e6e-c0bf2b029ecc
```
The easiest to get the identifier, is to connect to the WebUI and copy the UUID from the URL like here:

![Image](assets/img/static-pv/03_powerstore_uid.png){: .size-small}

You can test your `volumeHandle` is valid a valid UUID on [rubular](https://rubular.com/r/7HgR3Zzn6VPMA1){% fai rb %} or directly from `STORAGECLASS=powerstore VOLUMEHANDLE=help ingest-static-pv.sh`.

### PowerScale
The PowerScale/Isilon `volumeHandle` is the volume name, the Export ID and the Access Zone separated by `=_=_=`.  For example:
```
    volumeHandle: PowerScaleStaticVolTest=_=_=176=_=_=System
```
This information can be found in the PowerScale OneFS GUI under *Protocols > Unix sharing (NFS) > NFS Exports*

The construction of the `volumeHandle` is given [here](https://github.com/dell/csi-powerscale/blob/3c6bb929adbcfe3118387be566576cf812b638c5/common/utils/utils.go#L341){% fai %} and you can test your `volumeHandle` is valid on [rubular](https://rubular.com/r/4iQnXaX26sipCb){% fai rb %} or directly from `STORAGECLASS=isilon VOLUMEHANDLE=help ingest-static-pv.sh`.

### PowerFlex
The PowerFlex/VxFlexOS `volumehandle` is just volume’s ID.  For example:
```
    volumeHandle: ecdbd5bd0000000a
```
The volume's ID can be found in the VxFlex OS GUI under *Frontend > Volumes*. Click on the volume then the *Show property sheet* icon. The ID will be listed under *Identity > ID* ; or you can check it with : `scli --query_all_volumes`

> The volume ID is missing from the 3.5 Web UI.

### Unity
The Unity `volumeHandle` is the volume name or filesystem name, the protocol (iSCSI, FC or NFS), and the *CLI ID* separated by dashes `-`.
```
    volumeHandle: csiunity-fde5df688a-iSCSI-fnm00000000000-sv_16
    volumeHanble: csiunity-46d0385efd-FC-fnm00000000000-sv_938
    volumeHandle: csiunity-a7bb9ee130-NFS-fnm00000000000-fs_5
```

This information can be found in the Unisphere for Unity ; under Storage then Block or File. The CLI ID may not be visible by default. To view the CLI ID click *Customize your view > Columns* check the *CLI ID* check box.

The construction of the `volumeHandle` is given [here](https://github.com/dell/csi-unity/blob/067f9044455399124d199f017d66ecb49519fc27/service/utils/emcutils.go#L57){% fai %} and you can test your `volumeHandle` is valid on [rubular](https://rubular.com/r/Cuf9BnPq7ZCEgp){% fai rb %} or directly from:
```
STORAGECLASS=unity VOLUMEHANDLE=help ./ingest-static-pv.sh
```


# `ingest-static-pv.sh` ; step by step with PowerMax
The `ingest-static-pv.sh` script (available on [https://github.com/coulof/dell-csi-static-pv](https://github.com/coulof/dell-csi-static-pv){% fai %}) will ease the loading of existing volume as a PV or both PV and PVC. It is designed to take the minimal required fields by the provisioner to work.

The example below will go through every step to statically load a PowerMax LUN in Kubernetes.

## Get the volume details
For the first step you can connect to Unisphere and get the *Volume Identifier* (here `csi-fdg-pmax-9e954fcdfa`), the *Symmetrix ID*  (`000197900704`), the *Symmetrix Vol ID* (`0017C`) and the *Capacity* (`8GB`) which are mandatory to provision the PV.
![Image](assets/img/static-pv/01_pmax_volume_details.gif){: .size-small}

## Confirm the Provisioner and StorageClass
You can validate the provisioner for your driver with `kubectl get sc -o custom-columns=NAME:.metadata.name,PROVISIONER:.provisioner` 
```
NAME           PROVISIONER
powermax       csi-powermax.dellemc.com
powermax-xfs   csi-powermax.dellemc.com
```
In this case, we will use the default one given by the StorageClass name.

## Prepare the `volumeHandle` value
As mentioned in the [chapter above](#volumehandle){% fai fas fa-expand-arrows-alt%}, the construction of `volumeHandle` is the key piece to map a Kubernetes PersistentVolume to its actual volume in the backend storage array.

To get help on the `volumeHandle` for the storage system you need to load, you can use : `STORAGECLASS=powermax VOLUMEHANDLE=help ./ingest-static-pv.sh` ; or here, refer to the [PowerMax chapter of this blog](#powermax){% fai fas fa-expand-arrows-alt%}.

For the help on all the parameters, run `./ingest-static-pv.sh` without any environment variable.

Thanks to the Unisphere values we found [above](#get-the-volume-details){% fai fas fa-expand-arrows-alt%}, we must define the value of `VOLUMEHANDLE` as `csi-fdg-pmax-9e954fcdfa-000197900704-0017C`.

> Tip: in case you need to create a volume from scratch and you need to cook a PV name with a UUID you can use the following command: `UUID=$(uuidgen) && echo ${UUID: -10}`

## Dry-run
The script will output the definitions on stdout only by default.

In the example below, we decided to create both the PV and the PVC (cf. `PVCNAME` variable) in the default namespace.

To do so we execute:
```
STORAGECLASS=powermax VOLUMEHANDLE=csi-fdg-pmax-9e954fcdfa-000197900704-0017C PVNAME=pmax-9e954fcdfa SIZE=8 PVCNAME=testpvc ./ingest-static-pv.sh
```
 which results in :
```yaml
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pmax-9e954fcdfa
spec:
  capacity:
    storage: 8Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: powermax
  volumeMode: Filesystem
  csi:
    driver: csi-powermax.dellemc.com
    volumeHandle: csi-fdg-pmax-9e954fcdfa-000197900704-0017C
    fsType: ext4
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: testpvc
  namespace: default
spec:
  volumeName: pmax-9e954fcdfa
  storageClassName: powermax
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 8Gi
```

If you run the script without `PVNAME` the PersistentVolume definition only will be displayed.

## And run it for real !

To load the definition in your Kubernetes instance you must specify `DRYRUN=false`.

<video controls preload='metadata' onclick='(function(el){ if(el.paused) el.play(); else el.pause() })(this)'>
  <source src='assets/img/static-pv/02_pv_pvc_creation.mp4' type='video/mp4; codecs="avc1.42E01E, mp4a.40.2"'>
</video>

## Map the PVC to a Pod
Now that the PVC is Bound to the PV, we can use it in a Pod.

If the CSI driver succeeds to mount the volume to the Pod, we will have `VolumeAttachment` object displayed with `kubectl get volumeattachments`:

```
NAME                                                                   ATTACHER                   PV                NODE                   ATTACHED   AGE
csi-39d511b28dc4490d47ede7f573d7616ae05addda6db9f2a8b6aecf7649a00722   csi-powermax.dellemc.com   pmax-9e954fcdfa   lsisfty94.lss.emccom   true       82s
```

And the events attached to the Pod will show a *SuccessfulAttachVolume* message like below :
```
Events:
Type    Reason                  Age        From                     Message
----    ------                  ----       ----                     -------
Normal  Scheduled               28s        default-scheduler        Successfully assigned default/testpod-script to lsisfty94.lss.emc.com
Normal  SuccessfulAttachVolume  18s        attachdetach-controller  AttachVolume.Attach succeeded for volume "pmax-9e954fcdfa"
```

# Conclusion
The static provisioning proved to be very useful for migration projects.

The script [ingest-static-pv.sh](https://github.com/coulof/dell-csi-static-pv){% fai %} is planned to be used in a couple of projects.
One for a migration from an existing OpenShift cluster to a new one ; the second for a migration of an OpenShift storage backend from Pure storage to PowerMax.

Feel free to try it and open tickets to the repo {% fai fas fa-smile-wink %}.