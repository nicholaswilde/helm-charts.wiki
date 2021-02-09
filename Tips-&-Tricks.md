Some tips & tricks using kubernetes.

## Krew

I use [krew](https://krew.sigs.k8s.io/) with some plugins to help manage my cluster.

### ns

I use the [ns](https://github.com/ahmetb/kubectx) `krew` plugin to quickly change between namespaces.
```bash
$ kubectl ns chartnamespace
Context "default" modified.
Active namespace is "chartnamespace".
```

## Watch

The `watch` command can be used to watch the status of your kubernetes cluster and update every 2 seconds by default. This is useful when you're waiting for a pod to finish starting.

```bash
$ watch kubectl get pods -n chartnamespace
Every 2.0s: kubectl get all                                                                                                                                                                             amd: Tue Feb  9 08:48:43 2021

NAME                         READY   STATUS    RESTARTS   AGE
pod/novnc-85c8f5c876-m8rkw   1/1     Running   0          5d10h
```

## Wide

The `-o wide` output switch for `kubectl` is useful for diplaying more information about your cluster.

```bash
kubectl get pods -n chartnamespace -o wide
NAME                     READY   STATUS    RESTARTS   AGE   IP           NODE        NOMINATED NODE   READINESS GATES
haste-7bd595bf64-cdcdg   1/1     Running   0          68m   10.42.6.97   worker-07   <none>           <none>
```

## Restart Pod
```bash
$ kubectl rollout restart deployment -n chartnamespace
```

## Bash Aliases

Bash aliases may be used to as `kubectl` shortcuts.

```bash
# ~/.bashrc may be used instead.
$ nano ~/.bash_aliases

```bash
# .bash_aliases
...
if command -v kubectl &> /dev/null; then
    alias k=kubectl
    alias ke='kubectl edit'
    alias kg='kubectl get'
    alias kd='kubectl describe'
    alias kgp='kubectl get pods'
    alias kgn='kubectl get namespaces'
    alias kga='kubectl get all'
    alias kgi='kubectl get ingress'
    alias kl='kubectl logs'
    alias kdesc='kubectl describe'
    alias kdel='kubectl delete'
    alias wkp='watch kubectl get pods'
    alias wkns='watch kubectl get ns'
    alias wka='watch kubectl get all'
    alias restartpod='kubectl rollout restart deployment'
    alias geting="kubectl get all -n kube-system | grep '^service/traefik ' | awk '{print \$4}'"
fi
...
```

```bash
$ source ~/.bashrc
```
