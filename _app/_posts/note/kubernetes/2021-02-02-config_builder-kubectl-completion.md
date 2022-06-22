---
layout: post
title: ⚡ Blazing fast kubectl completion ⚡
desc: ・ completion kubectl à la vitesse de l'éclair ・
category: note
tags: lesson
---
TL; DR
======
You can use cache_builder from [kubectl-fzf](https://github.com/bonnefoa/kubectl-fzf){% fai %} to speed-up completion and use a [systemd unit](https://gist.github.com/coulof/ed08dbd4e03794090711b5537b2c02bf){% fai %} to start it on login.

The premise
===========
At the time of the writing, my `.kube/config` has a dozen of clusters configured; some of them are on slow networks.
Striking the tab key {% fai fas fa-indent %} with `kubectl` can lead to veeerrrryyy slow [completion](https://kubernetes.io/docs/tasks/tools/install-kubectl/#enabling-shell-autocompletion){% fai %} and freeze the terminal till the completion functions finish.

The solution
============
A simple web search on *kubectl cache* led me to that project : [https://github.com/bonnefoa/kubectl-fzf](https://github.com/bonnefoa/kubectl-fzf){%fai%} ; which uses [`fzf`](https://github.com/junegunn/fzf){% fai %} to search from a cache.

`kubectl-fzf` can be installed locally or on the target cluster. Since I'm dealing with plenty of ephemeral clusters I opted-in for the local approach.

The two twists I'm adding to the standard installation process documented [here](https://github.com/bonnefoa/kubectl-fzf#local-installation){%fai%} are:
## 1. Load `kubectl-fzf` as an [oh-my-zsh](https://ohmyz.sh/) plugin:
To do so just copy [`kubectl_fzf.plugin.zsh`](https://github.com/bonnefoa/kubectl-fzf/blob/master/kubectl_fzf.plugin.zsh){% fai %} under `~/.oh-my-zsh/plugins/kubectl_fzf`.

And replace the first line to put the cache in the home directory:
```shell
sed -i '1 s@export KUBECTL_FZF_CACHE@export KUBECTL_FZF_CACHE=$HOME/tmp/kubectl_fzf_cache@' ~/.oh-my-zsh/plugins/kubectl_fzf
```

## 2. Add a systemd service for the local user:
To help building the cache as soon as I log in.

To do so you can add the following config to : `$HOME/.local/share/systemd/user/cache-builder.service`

{% gist ed08dbd4e03794090711b5537b2c02bf cache-builder.service %}

As you can see, systemd prefers [Specifiers](https://www.freedesktop.org/software/systemd/man/systemd.unit.html#Specifiers){% fai linux %} over environment variables like `$HOME` or `$USER`.

Now comes the time to enable our cache-builder service
```
systemctl --user enable cache-builder.service
systemctl --user restart cache-builder.service
systemctl --user status cache-builder.service
```

`systemctl --user restart cache-builder` is useful to force rebuilding the cache when you switch `kubeconfig` for example.

Conclusion
==========

The `cache_builder` from `kubectl-fzf`, `fzf` itself & [systemd](https://systemd.io/) are {%fai fa-solid fa-wand-magic-sparkles %} !

There is still plenty to tune in each of these modules like & non-exclusively :
* [blocklist in the cache](https://github.com/bonnefoa/kubectl-fzf#configuration){% fai %}
* [change fzf display](https://github.com/bonnefoa/kubectl-fzf#options){% fai %}
* or run `cache_builder` as a container
