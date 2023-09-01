# Code Management and Troubleshooting

## Branching Strategy

The typical flow for deployments and testing follows a [Gitflow-like](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) pattern outlined below, whereby:

- the `devlop` branch serves as the base for feature and bug fixes (rebased onto `upstream/master` periodically)
- the `release` branch serves as the base for final release testing before merging into `master`
- the `master` branch contains deployments that are ready for release into the development → staging → production pipeline

![Git branching strategy](./images/git-branches.png)

## Syncing Divergence

Sometimes development in one context may supersede or diverge from other contexts (e.g. new feature) 

## Future Plans

- Automate the switching of contexts and Secrets folders in the single `make command`:

    Current method:
    ```sh
    ➜ kubectl config use-context rancher-desktop
    ➜ trash Secrets
    ➜ ln -s Secrets.local Secrets
    ➜ make local
    Deploying local
    Release "local" has been upgraded. Happy Helming!
    ```

    Proposed method:
    ```sh
    ➜ make local # Handles context switch and Secrets folder automatically
    Deploying local
    Release "local" has been upgraded. Happy Helming!
    ```

- Add a `make release` target that would create a new `release` branch off `devlop`, somewhat similar to Funnel's strategy
- Add tests for Helm charts to be invoked during the development/release process (e.g. `make test`)

# 'field is immutable' error blocking deployment 

```
Error: UPGRADE FAILED: cannot patch "useryaml" with kind Job: Job.batch "useryaml" is invalid: spec.template:
...
field is immutable
```

```sh
kc delete jobs --all
make local
```
