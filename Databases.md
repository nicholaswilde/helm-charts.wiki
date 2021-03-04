## MariaDB

Databases can be integrated into charts. `nicholaswilde/helm-charts` currently only include [MariaDB](https://mariadb.org/) databases because the image from `linuxserver.io` is the only one that supports multiple architectures.

Reference the [shiori chart](https://github.com/nicholaswilde/helm-charts/tree/main/charts/shiori) for an example.

Add the following to the `Chart.yaml` of the new chart.

```yaml
# Chart.yaml
...
dependencies:
  - name: mariadb
    version: ~0.1.1
    repository: https://nicholaswilde.github.io/helm-charts/
    condition: mariadb.enabled
...
```

where `~0.1.1` is the current version of the MariaDB chart.

Add the following to the `values.yaml` of the new chart.

```yaml
# values.yaml
...
mariadb:
  enabled: false
  secret: {}
    # MYSQL_ROOT_PASSWORD: shiori-pass
    # MYSQL_USER: shiori
    # MYSQL_PASSWORD: shiori-pass
  env: {}
    # TZ: "America/Los_Angeles"
    # PUID: "1000"
    # PGID: "1000"
    # REMOTE_SQL: "http://URL1/your.sql,https://URL2/your.sql"
    # MYSQL_DATABASE: shiori
  persistence:
    config:
      enabled: false
      emptyDir: false
      mountPath: /config
      # storageClass: "-"
      accessMode: ReadWriteOnce
      size: 1Gi
      skipuninstall: false
...
```

Reference the [MariaDB chart values.yaml](https://github.com/nicholaswilde/helm-charts/tree/main/charts/mariadb) for more values.