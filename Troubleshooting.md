* [Troubleshooting](./Troubleshooting)
  * [Ingress](./Ingress)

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