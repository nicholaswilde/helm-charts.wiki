
[Keel](https://keel.sh/) can be integrated into these helm charts by simply adding [Keel specific pod annotations](https://keel.sh/docs/#kubernetes-example) to the chart. Pod annotations can be added to these charts using the `podAnnotations` key. See the [common library values.yaml](https://github.com/nicholaswilde/helm-charts/blob/main/charts/common/values.yaml) file.

```yaml
# values.yaml
...
podAnnotations:
  keel.sh/policy: minor         # update policy (available: patch, minor, major, all, force)
  keel.sh/trigger: poll         # enable active repository checking (webhooks and GCR would still work)
  keel.sh/approvals: "1"        # required approvals to update
  keel.sh/match-tag: "true"     # only makes a difference when used with 'force' policy, will only update if tag matches :dev->:dev, :prod->:prod 
  keel.sh/pollSchedule: "@every 1m"
  keel.sh/notify: chan1,chan2   # chat channels to sent notification to
...
```

## Chart

A Keel chart can be found [here](https://artifacthub.io/packages/helm/keel/keel).

**Note:** These charts do not have `keel` specific yaml entries so the [helm example from keel](https://keel.sh/docs/#helm) will not work. See [#3](https://github.com/nicholaswilde/helm-charts/issues/3).
