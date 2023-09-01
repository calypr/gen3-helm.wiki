# Managing the Deployments

Deployment of the commons can be done through the Makefile, with all available commands accessible through the `make help` command:

```sh
➜ make help
update               Update from the local helm chart repository
local                Deploy the Local commons
development          Deploy the Development commons
staging              Deploy the Staging commons
production           Deploy the Production commons
context              Output the current Kubernetes context
clean                Delete all existing deployments, configmaps, and secrets
help                 Show this help message
```

## Deployment Management

### Updating

To manually update the Charts from the local Helm repository (e.g. `./gen3-helm`), run the following:

```sh
➜ make update
Hang tight while we grab the latest from your chart repositories...
Update Complete. ⎈Happy Helming!⎈
```

### Deploying Local

Switch to the Local (Rancher Desktop) kubernetes context:

```sh
➜ make local-context
Switched to context "rancher-desktop".
```

Deploy the Local site:

```sh
➜ make local
Deploying local
Release "local" has been upgraded. Happy Helming!
```

### Deploying Development

Switch to the development kubernetes context:

```sh
➜ make development-context
Switched to context "rancher-desktop".
```

Deploy the development site:

```sh
➜ make development
Deploying development
Release "development" has been upgraded. Happy Helming!
```

### Deploying Staging

Switch to the staging kubernetes context:

```sh
➜ make staging-context
Switched to context "rancher-desktop".
```

Deploy the staging site:

```sh
➜ make staging
Deploying staging
Release "staging" has been upgraded. Happy Helming!
```

### Deploying Production

Switch to the production kubernetes context:

```sh
➜ make production-context
Switched to context "rancher-desktop".
```

Deploy the production site:

```sh
➜ make production
Deploying production
Release "production" has been upgraded. Happy Helming!
```

### Cleaning

To uninstall the deployment and remove all secrets and configmaps from the current context run the `make clean` command:

```sh
➜ make clean
Uninstall local? [y/N]: y
Uninstalling local
```
