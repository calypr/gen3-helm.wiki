# Troubleshooting

## Issue: pelican-creds.yaml error blocks deployment

Example:
```sh
➜ make development
Checking Context...OK
Checking Secrets...OK
Deploying development
Error: UPGRADE FAILED: YAML parse error on gen3/charts/sower/templates/pelican-creds.yaml: error converting YAML to JSON: yaml: line 9: could not find expected ':'
make: *** [deploy] Error 1
```

## Fix: Add Pelican bucket to values.yaml

1. Verify that the local `develop` branch is up to date

    ```sh
    git pull origin develop
    ```

2. Add the following `pelican.bucket` value under the `sower` block in values.yaml:

   ```yaml
   sower:
     pelican:
       bucket: "aced-development-pelican-bucket"
   ```

3. Update dependencies and redeploy

    ```sh
    make update
    make development
    ```

## Issue: 'field is immutable' error blocking deployment 

```
Error: UPGRADE FAILED: cannot patch "useryaml" with kind Job: Job.batch "useryaml" is invalid: spec.template:
...
field is immutable
```

## Fix: Delete all completed jobs and redeploy

```sh
kubectl delete jobs --field-selector status.successful=1
make <DEPLOYMENT>
```

# Future Plans

- Add a `make release` target that would create a new `release` branch off `devlop`, somewhat similar to Funnel's strategy
- Add tests for Helm charts to be invoked during the development/release process (e.g. `make test`)
