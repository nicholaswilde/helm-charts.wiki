## Restart Loop

If you find that your pods go from the `ContainerCreating` to `Running` status but then restart and never get to the `READY 1/1 STATUS Running`, try disabling the probes. For some reason, the probes aren't able to detect that your pod is running and so kubernetes restarts your pod.

```yaml
# values.yaml
...
probes:
  liveness:
    enabled: false
  readiness:
    enabled: false
...
``` 

## 502 Bad Gateway

If you receive a `502 Bad Gateway` error when trying to view the ingress webpage, this is most likely due to the fact that your pod hasn't finished starting. Some images can be quite large so downloading them can take a while.

```bash
# Check the status of your pod.
$ kubectl get pods -n chartnamespace
```

## CrashLoopBackOff

Often times the CrashLoopBackOff error is generated because the chart image is not compatible with the cluster architecture.

Check the pod logs.

```bash
$ kubectl logs pod/chartname-7bd595bf64-nj6vg
```

Check the events.

```bash
$ kubectl logs pod/chartname-7bd595bf64-nj6vg
```