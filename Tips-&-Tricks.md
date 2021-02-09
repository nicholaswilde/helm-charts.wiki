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