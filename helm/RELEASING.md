# Releasing NDP JupyterHub

## Files

| File | What it is |
|---|---|
| `ndp-hub/spawner.py` | The hub config code (spawn form, hooks). One file for all envs. |
| `ndp-hub/values.yaml` | Shared settings for all envs (profiles, images, storage, feature flags). |
| `ndp-hub/config/<env>.yaml` | Per-env settings: URLs, Keycloak, hub image tag, DB, ingress. Layered on top of `values.yaml`. |

Env-specific values live under `jupyterhub.custom.ndp` and are read in `spawner.py` with `cfg("key")`.

## Branches

- `main`: what runs on **prod** (and staging).
- `test`: newest code, ahead of `main`.
- Feature/fix branches: branch off `test`, deploy to `ndp-test` to try them, merge into `test`.
- Release: open a PR `test` → `main`, then deploy staging, then prod.
- Prod-only hotfix: branch off `main`, PR into `main`, then merge `main` back into `test`.

## Deploy

From `helm/`:

```bash
make deploy-test      # ndp-test, any branch
make deploy-staging   # ndp-staging, any branch (normally main)
make deploy-prod      # ndp, only from main in sync with origin/main
make kind-up          # local KinD cluster (see README)
```

Each deploy records `<target> from <branch>@<sha>` in `helm history ndp-hub -n <namespace> --kube-context nautilus`.

## Before every deploy

1. Put the admin emails in `admin_users` in `ndp-hub/config/<env>.yaml`. The repo is public, so **don't commit them**; set it back to `[""]` after the deploy.
2. See what will change on the cluster (needs the [helm-diff](https://github.com/databus23/helm-diff) plugin):

   ```bash
   helm diff upgrade ndp-hub ndp-hub --kube-context nautilus --namespace <namespace> \
     -f ndp-hub/config/<env>.yaml \
     --set-file 'jupyterhub.hub.extraConfig.default\.py=ndp-hub/spawner.py'
   ```

   Changes to the masked Secret and the proxy `auth-token` checksum are expected noise (helm can't read the cluster during a diff).

`proxy.secretToken` stays empty: the chart reuses the token already stored in the cluster, so no need to generate one.

## After a deploy

```bash
kubectl get pods -n <namespace> --context nautilus
kubectl logs deploy/hub -n <namespace> --context nautilus --tail=100
```

Then log in, spawn a server, and check the home and shared folders.

## Rollback

```bash
helm history ndp-hub -n <namespace> --kube-context nautilus
helm rollback ndp-hub [REVISION] -n <namespace> --kube-context nautilus
```
