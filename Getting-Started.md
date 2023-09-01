# Getting Started

## Install Rancher

Install Rancher Desktop from [Github Releases page](https://github.com/rancher-sandbox/rancher-desktop/releases/latest)

Note: after restarting rancher desktop, you will need to ensure this value is still set to 262144:

```sh
echo 'sudo sysctl -p' | rdctl shell
# vm.max_map_count = 262144
```

### Increase Elasticsearch Memory

As referenced in the [Gen3 developer docs](gen3_developer_environments.md#elasticsearch-error), Elasticsearch may output an error regarding too low of `max virtual memory` —

```
ERROR: [1] bootstrap checks failed
[1]: max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]
```

To fix this we'll open a shell into the Rancher Desktop node and update the required memory fields —

```sh
rdctl shell

sudo sysctl -w vm.max_map_count=262144
sudo sh -c 'echo "vm.max_map_count=262144" >> /etc/sysctl.conf'

sysctl vm.max_map_count
# vm.max_map_count = 262144
```

## Install Kubernetes

```sh
brew install kubectl
```

## Install Helm

```sh
brew install helm
helm repo add gen3 https://helm.gen3.org
helm repo update
```

## Clone the gen3-helm codebase

```sh
# Clone gen3-helm 
git clone https://github.com/ACED-IDP/gen3-helm
cd gen3-helm
```

## Switch to the Local (Rancher Desktop) Kubernetes Context

```sh
# This step must be done in the `gen3-helm` directory cloned in the previous step
make local-context

# Changing context to local
# Switched to context "rancher-desktop".
Change Secrets link to local? [y/N]: y
# Changing Secrets link to Secrets.local
```

## Deploy the ACED Commons

```sh
# Uninstall any previous version
make clean

# Update dependencies
make update

# Start deployment 
make local
```

## ACED Specific Files

* gitops.json - Controls windmill UI configuration - see values.yaml
  Gitops values are encoded as a json string under portal.gitops.json
  
    ```yaml
    portal:
    ...  
    # -- (map) GitOps configuration for portal
        gitops:
        # -- (string) multiline string - gitops.json
        json: |
    ```

* fence-config.yaml - Authentication config. Same as legacy compose services file except addition of header

    ```yaml
    fence:
    FENCE_CONFIG:
        APP_NAME:
        ...
    ```

* user.yaml - Authorization config. Same as legacy compose services file except addition of header, note contents are a yaml string

    ```yaml
    fence:
    USER_YAML: |
        ...
    ```

* certs
    *See [OneDrive](https://ohsuitg-my.sharepoint.com/:f:/r/personal/walsbr_ohsu_edu/Documents/compbio-tls?csf=1&web=1&e=7oFdxd)*

    Copy the keys into the `gen3-certs.yaml` file.

    ```sh
    cp Secrets/TLS/gen3-certs-example.yaml Secrets/TLS/gen3-certs.yaml
    cat service.* >> Secrets/TLS/gen3-certs.yaml
    # Then match the key-key value formats in the file
    ```
