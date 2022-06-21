---
layout: post
title: ⚡ Blazing fast kubectl completion ⚡
desc: ・ completion kubectl à la vitesse de l'éclair ・
category: note
tags: lesson
---
TL; DR
======
You can use cache_builder from [kubectl-fzf](https://github.com/bonnefoa/kubectl-fzf){% fai %} to speed-up completion and use a [systemd unit](https://gist.github.com/coulof/ed08dbd4e03794090711b5537b2c02bf){% fai %} to start it on session login.

The premise
===========
At the time of the writing my `.kube/config` has a dozen of cluster configured, some of them are on slow networks.
Striking the tab key {% fai fas fa-indent %} with `kubectl` can lead to veeerrrryyy slow [completion](https://kubernetes.io/docs/tasks/tools/install-kubectl/#enabling-shell-autocompletion){% fai %} and freeze the terminal till the completion functions finish.

The solution
============
A simple search on *kubectl cache* lead me to that project : [https://github.com/bonnefoa/kubectl-fzf](https://github.com/bonnefoa/kubectl-fzf){%fai%} ; which uses [`fzf`](https://github.com/junegunn/fzf){% fai %} coupled with a cache mechanism.



~/.oh-my-zsh/plugins/kubectl_fzf
```
export KUBECTL_FZF_CACHE=$HOME/tmp/kubectl_fzf_cache
$HOME/.local/share/systemd/user/cache-builder.service
```
{% gist ed08dbd4e03794090711b5537b2c02bf cache-builder.service %}

```
systemctl --user enable cache-builder.service
systemctl --user restart cache-builder.service
systemctl --user status cache-builder.service
```
