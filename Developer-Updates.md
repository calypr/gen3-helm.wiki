# Developer Updates + Changelog

This page collects required updates for managing and deploying Gen3 instances, along with steps for [troubleshooting](#troubleshooting) issues.

# February 27 2024

## Updates

- Production updated with [v0.2.1 of ACED ETL Pod](https://github.com/ACED-IDP/aced_etl_pod/releases/tag/v0.2.1) (quay.io/ohsu-comp-bio/aced-etl:v0.2.1)
- Data analysts removed from list for administrators for more realistic testing of future users
- Tags and Images explicitly included for all services in `values.yaml` 

## Issues

- Required restarting pidgin service due to following JWT error resulting in `404` error when clicking download links on Explorer page:

```sh
➜ kubectl logs peregrine-deployment-<Pod ID>

2024-02-27 23:51:03,874] ERROR in api: [401] - Authentication Error: Signature verification failed
Traceback (most recent call last):
  File "/usr/local/lib/python3.6/site-packages/authutils/token/validate.py", line 143, in _validate_jwt
    encoded_token, key=public_key, algorithms=["RS256"], audience=random_aud
  ...
  File "/usr/local/lib/python3.6/site-packages/authutils/token/validate.py", line 150, in _validate_jwt
    raise JWTError(e)
authutils.errors.JWTError: [401] - Authentication Error: Signature verification failed
172.33.164.98 - - [28/Feb/2024:00:23:29 +0000] "POST /v0/submission/graphql/ HTTP/1.1" 401 66 "-" "python-requests/2.28.2" "-"

➜ kubectl rollout restart deployment/pidgin-deployment
<The new pidgin pod had no such error>
```

# February 23 2024

This update includes the updated sower configuration to use different tags of the ACED ETL Pod between Development/Staging and Production: 

## Quay 
- Development, Staging will use the **development** tag
- Production uses a release branch strategy to lock version, separate from **main/latest** tag
- Github branch name: **release/v0.1.0**
- Github tag name: **v0.1.0**
- Quay tag: **v0.1.0** ← Used in values.yaml
- Release branch is merged back to **main** following [git-flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) convention
  - “includes any release-focused updates — point-only bug fixes, documentation generation, etc”

## Consequences
- **main** and **latest** tags are not used in any deployments.
- Merges to develop branch will affect both Development and Staging deployments (but not Production)

## Updates

- Updated Development and Staging to use the [`development` tag of the ACED ETL Pod](https://quay.io/repository/ohsu-comp-bio/aced-etl?tab=tags&tag=development)

- Added required Sower lines in user.yaml for Development and Staging

- Increased Fence timeout to 24 hours for Development and Staging

- Updated logo on Development

# February 16 2024

This update includes support for ElasticSearch 7. In order to run locally the following updates are must be made:

- Updated Guppy and Metadata to the 2023.12 version in values.yaml:

**values.yaml**
```yaml
# Guppy configuration
guppy:
  image:
    tag: "2023.12"   <--- Update version

# Metadata configuration
metadata:
  image:
    tag: "2023.12"   <--- Update version
```

- Updated Elasticsearch configuration in values.yaml:

**values.yaml**
```yaml
elasticsearch:
  replicas: 1
  minimumMasterNodes: 1
  securityContext:
    fsGroup: 1000
  persistence:
    enabled: true
  masterService: "gen3-elasticsearch-master"
  esJavaOpts: "-Xms300m -Xmx300m"
  resources:
    requests:
      memory: "1Gi"
      cpu: "500m"
    limits:
      memory: "1Gi"
      cpu: "600m"
```

- Pull in and apply the latest updates from the `develop` branch (recently rebased onto `upstream/master`)

```sh
git checkout develop
git pull origin develop

# Update the helm charts (helm dependency update ./helm/gen3)
make update

# Deploy the local Gen3 instance
make local
```

- After a successful deployment you should see only one ElasticSearch pod running:

```
kgp | grep elastic
NAME                                              READY   STATUS             RESTARTS         AGE
elasticsearch-master-0                            1/1     Running            0                3m
```

- You can also verify the connection by exec-ing into the ETL pod and querying `gen3-elasticsearch-master:9200`:

```sh
➜ kubectl exec --stdin --tty etl -- /bin/bash

root@etl:~# curl gen3-elasticsearch-master:9200
{
  "name" : "elasticsearch-master-0",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "uLfrgGAmRK6fGmAIXq04pQ",
  "version" : {
    "number" : "7.17.3",
    "build_flavor" : "default",
    "build_type" : "docker",
    "build_hash" : "5ad023604c8d7416c9eb6c0eadb62b14e766caff",
    "build_date" : "2022-04-19T08:11:19.070913226Z",
    "build_snapshot" : false,
    "lucene_version" : "8.11.1",
    "minimum_wire_compatibility_version" : "6.8.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
```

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
