## Manual
1. Update the `values.yaml` file.
    1. Update the `tag` key.
    2. Replace all other key values.
2. Update the `Chart.yaml` file with all appropriate values.
3. Update the `README.md.gotmpl` file with the appropriate values. See the [helm-docs](./helm-docs) wiki page.
4. From the `chartname` folder, run `helm-docs` to generate the `README.md` file.
5. Add, commit, and push the new chart to the repository.

## Semi Automatic

The [update.sh](https://github.com/nicholaswilde/helm-charts/blob/main/update.sh) script may be used to generate the new chart.

1. Run the `update.sh` script from the `helm-charts` directory.
```bash
$ ./update.sh ghcr.io/linuxserver/transmission:3.00-r2-ls76
```
2. Update the `values.yaml` file.
    1. Replace all other key values.
3. Update the `Chart.yaml` file with all appropriate values.
4. Update the `README.md.gotmpl` file with the appropriate values. See the [helm-docs](./helm-docs) wiki page.
5. From the chartname folder, run `helm-docs` to generate the `README.md` file.
6. Add, commit, and push the new chart to the repository.