---
layout: post
title: CSI Mount SElinux
category: note
tags: wip
---
https://wiki.gentoo.org/wiki/SELinux
https://github.com/SELinuxProject/refpolicy/tree/master/policy/support
https://wiki.gentoo.org/wiki/SELinux/Tutorials/Creating_your_own_policy_module_file
https://wiki.gentoo.org/wiki/SELinux/Labels



What is the issue ?
SELinux relies on file label (sometimes call context) in the file extended attributes to apply its policies. See examples below :
ls -lZd /root /home /etc 
drwxr-xr-x. root root system_u:object_r:etc_t:s0       /etc
drwxr-xr-x. root root system_u:object_r:home_root_t:s0 /home
dr-xr-x---. root root system_u:object_r:admin_home_t:s0 /root

By default, on a newly formatted and mounted FS the files are unlabeled :
mkfs.ext4 /dev/loop0
mount -o loop /dev/loop0 /media/xxx
ls -Z
drwxr-xr-x. root root system_u:object_r:unlabeled_t:s0 xxx

The problem is, on VISA systems SELinux forbids any action on unlabeled files

How to fix it ?
The typical way to relabel a directory is to use the command restorecon against the mount point, which will restore the security context and label. This is complicated/tedious/insecure to do it because we are in a containerized environment and this would mean on any pod definition will have to be modified and allowed to run commands on the host.

On big FS with many files, you can create a file named .autorelabel at the root level so it forces a relabel on mount. Slightly better but, still, the customer will have to update aaaaaalllll the POD definition that needs a VxFlexOS PV.

Another option is to mount the FS with the context option set ; but this is not possible since the CSI driver doesn’t have an option to configure the mount options (too many occurrences of the word option in this sentence…).

The last possibility (the one we choose) is to write a specific policy to allow containers to manipulate the files and directories.
Since SELinux follows a model of the least-privilege (aka you can’t do anything except if explicitly whitelisted), the challenge was to have all the syscalls a container needs to do their job. After some research I came up with that list : class file { create open getattr setattr read write append rename link unlink ioctl lock };
class dir { add_name create getattr ioctl link lock open read remove_name rename reparent rmdir search setattr unlink write };

What is unique to VISA ?
To be honest, I don’t know for sure…
Obviously, they have an SELinux policy that forbids usage of unlabled files.
But on my system (CentOS 7.5 + container-selinux-2.107 or 2.119) the problem doesn’t happen.
My guesses are that policy might come from:
•	A specific version of a package mentioned above
•	A policy that comes with Docker EE
•	A custom policy they apply at VISA on every of their system

What is the long term fix?
Get the CSI Drivers (not only VxFlexOS) to offer the mount option feature.
Once available we can get rid of the custom policy.

HTH
