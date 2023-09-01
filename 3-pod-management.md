# Managing the Pods

## Listing Pods

To list all pods run the `kubectl get pods` command:

```sh
➜ kubectl get pods
NAME                                              READY   STATUS
argo-wrapper-deployment-69464b4fc6-p86l8          1/1     Running
revproxy-deployment-cb7c544bc-lns6g               1/1     Running
local-postgresql-0                                1/1     Running
...
```

## Describing Pods

To get more info from a pod run the `kubectl describe` command (especially helpful for debugging failing pods):

```sh
➜ kubectl describe deployment/portal-deployment
Name:                   portal-deployment
Namespace:              default
...
```

## Logging Pods

To output the logs of a running pod run the `kubectl logs` command:

```sh
➜ kubectl logs deployment/portal-deployment -f
APP="${APP:-dev}"

if [ -f custom/favicon/$APP-favicon.ico ]; then
  cp custom/favicon/$APP-favicon.ico src/img/favicon.ico
fi
...
```

### Execing Into Pods

To exec into a running pod run the `kubectl exec` command. For instance to exec into the Portal pod we'd run the following:

```sh
➜ kubectl exec --stdin --tty deployment/portal-deployment -- /bin/bash
root@portal-deployment-<POD ID>:/data-portal# exit
```

## Restarting Pods

To restart a pod run the `kubectl rollout restart` command:

```sh
➜ kubectl rollout restart deployment/portal-deployment
```

## Listing Contexts

To list the current kubernetes context run the `kubectl config current-context` command:

```sh
➜ kubectl config current-context
rancher-desktop
```

To list the all available kubernetes contexts run the `kubectl config get-contexts` command:

```sh
➜ kubectl config get-contexts
CURRENT   NAME
          arn:aws:eks:us-west-2:119548034047:cluster/aced-commons-development
          arn:aws:eks:us-west-2:119548034047:cluster/aced-commons-production
          arn:aws:eks:us-west-2:119548034047:cluster/aced-commons-staging
*         rancher-desktop
```

## Listing Secrets

```sh
kubectl get secrets

# Alternative methood
kubectl get pods -o json | jq '.items[].spec.containers[].env[]?.valueFrom.secretKeyRef.name' | grep -v null | sort | uniq
```

## Counting pods neither Running or Completed

```sh
kubectl get pods --all-namespaces | grep -v Running | grep -v Completed  | grep -v NAMES | wc -l
```
