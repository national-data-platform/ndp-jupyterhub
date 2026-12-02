# NDP JupyterHub
## Core Documentation
- JupyterHub Deployment documentation on [Nautilus](https://docs.nationalresearchplatform.org/userdocs/jupyter/jupyterhub/)
- JupyterHub with z2jh can be found at https://z2jh.jupyter.org/

## Basic Set Up for NDP JupyterHub Customization

### Prepare Nautilus Namespace and Local Configuration

Use this [documentation](https://nrp.ai/documentation/) for comprehensive Nautilus setup:

1. Create a namespace using the Nautilus portal or use one of the NDP official namespaces (`ndp` / `ndp-staging` / `ndp-test`).
2. Ask NRP support to make you an admin in that namespace
3. Download `kubeconfig` file from the Nautilus portal

### Set up helm in your namespace

1. Download and install [`helm`](https://helm.sh/) locally:
   (source: https://z2jh.jupyter.org/en/stable/kubernetes/setup-helm.html)
   
   ```bash
   curl https://raw.githubusercontent.com/helm/helm/HEAD/scripts/get-helm-3 | bash
   helm version
   ```

### Install JupyterHub
1. Make Helm aware of the JupyterHub Helm chart repository so you can install the JupyterHub chart from it without having to use a long URL name.
   (source: https://z2jh.jupyter.org/en/stable/jupyterhub/installation.html#install-jupyterhub)
    ```bash
    helm repo add jupyterhub https://hub.jupyter.org/helm-chart/
    helm repo update
    ```
2. Fetch the version of JupyterHub chart mentioned in `helm/ndp-hub/requirements.yaml`.

   ```bash
   cd helm/ndp-hub
   helm dependency build
   helm dep up
   cd ..
   ```

3. Proxy token: nothing to do. `proxy.secretToken` is left empty in `ndp-hub/values.yaml`; the chart generates a token on the first install and reuses the stored one on every upgrade.

4. Create kubernetes secret
- In `jhub/helm/ndp-hub/jupyterhub_secret.yaml`, insert the client/secret values obtained from NDP admins
- Execute:
   ```bash
   kubectl create secret generic jupyterhub-secret --from-file=values.yaml=jhub/helm/ndp-hub/jupyterhub_secret.yaml --namespace <namespace>
   ```

5. Install the hub (from `helm/`). First put the admin emails in `admin_users` in `ndp-hub/config/<env>.yaml`; the repo is public, so don't commit them. See [helm/RELEASING.md](helm/RELEASING.md) for branches, the pre-deploy diff, and rollback.
- TEST
   ```bash
   make deploy-test
   ```
- STAGING
   ```bash
   make deploy-staging
   ```
- PRODUCTION (only from `main`, in sync with `origin/main`)
   ```bash
   make deploy-prod
   ```

6. Wait for the pods to be ready, and go to the URL specified in `helm/ndp-hub/config/<env>.yaml`:
   - https://ndp-test-jupyterhub.nrp-nautilus.io/
   - https://ndp-staging-jupyterhub.nrp-nautilus.io/
   - https://ndp-jupyterhub.nrp-nautilus.io/

7. To uninstall the deployment:
   
   ```bash
   helm uninstall ndp-hub --kube-context nautilus --namespace <namespace>
   ```
   
### Run locally in KinD

Runs the chart with `ndp-hub/config/local.yaml` in a local [KinD](https://kind.sigs.k8s.io/) cluster (context `kind-jhub-local`, namespace `ndp-test-local`).
The KinD targets keep the cluster credentials in `helm/config-kind` (git-ignored) instead of `~/.kube/config`; to use `kubectl`/`helm` against the cluster yourself, run `export KUBECONFIG=$PWD/config-kind` from `helm/`.

Prerequisites: Docker, `kind`, `kubectl`, `helm`, and a Keycloak client on `idp-test.nationaldataplatform.org` that allows the redirect URI `http://localhost:8082/hub/oauth_callback` (ask NDP admins).

For the case, to test this with a local instance of Keycloak ([ndp-keycloak-aai](https://github.com/sci-ndp/ndp-keycloak-aai) and already configured), the user will need to modify [config/local.yaml](helm/ndp-hub/config/local.yaml):
   ```
   jupyterhub:
     custom:
       ndp:
         keycloakUrl: http://host.docker.internal:8080
     hub:
       config:
         GenericOAuthenticator:
           oauth_callback_url: http://localhost:8082/hub/oauth_callback  # <-- LOCAL callback URL
           authorize_url: http://localhost:8080/realms/NDP/protocol/openid-connect/auth
           token_url: http://host.docker.internal:8080/realms/NDP/protocol/openid-connect/token
           userdata_url: http://host.docker.internal:8080/realms/NDP/protocol/openid-connect/userinfo
           logout_redirect_url: http://localhost:8080/realms/NDP/protocol/openid-connect/logout?redirect_uri=http://localhost:8081
   ```

1. Fill out the Keycloak client credentials:

   ```bash
   cd helm
   cp ndp-hub/jupyterhub_secret.yaml ndp-hub/jupyterhub_secret_local.yaml
   ```

2. Create the cluster, the secrets, and the release (safe to re-run):

   ```bash
   helm dependency build ndp-hub
   make kind-up
   ```

3. Open http://localhost:8082. To become hub admin, add your username to `admin_users` in `ndp-hub/config/local.yaml`.

- After editing `config/local.yaml`, `values.yaml` or `spawner.py`: `make deploy-local`
- After changing the credentials: `make kind-secrets`, then `kubectl --kubeconfig config-kind rollout restart deploy/hub`
- Delete the cluster: `make kind-down`

Notes:
- The spawn form requests 16 GB RAM by default; lower it if your Docker VM has less memory, or the server pod will stay `Pending`.

### Important Notes
1. Before making deployment to any environment, make sure to deploy the `helm/ndp-hub/jupyterhub_secret.yaml` with Keycloak secrets.

2. The `helm/ndp-hub` folder has one config shared by all environments, plus a small file per environment:
   - `spawner.py`: the hub's Python/HTML code (spawn form, hooks). Passed to the chart with `--set-file` by the Makefile.
   - `values.yaml`: shared Helm values (profile list, images, storage, feature flags).
   - `config/<env>.yaml` (`local`, `test`, `staging`, `prod`): per-environment settings (URLs, Keycloak, hub image tag, hub DB, ingress), layered on top of `values.yaml`.

   Environment-specific settings that the spawner needs live under `jupyterhub.custom.ndp` and are read in `spawner.py` with `cfg("key")`.
3. The pre-built images that appear in the profile list in `values.yaml` can be modified and built using Dockerfiles inside `images` folder. Each image corresponds to NDP use case such as:
   - NAIRR
   - PGML
   - Earthscope
   - Others

   Note: the content notebooks and other files inside the image typically is downloaded from separate repo:
   - https://github.com/national-data-platform/jupyter-notebooks
4. There are few other Jupyter dependencies in the following GIT repos:
 - ~~https://github.com/national-data-platform/jupyter-templates - this is to override few UI web pages, based on this guide: https://jupyterhub.readthedocs.io/en/stable/howto/templates.html#extending-templates.~~ Note: this is not needed anymore as pics and templates are hardcoded into hub image (helm/k8s_hub_docker_image/Dockerfile).
 - https://github.com/national-data-platform/ndp-jupyterlab-extension - NDP extension for JupyterLab. It is being installed on single-user server instance each time while spawning. Defined in `spawner.py`; the version is set per environment with `extVersion` in `config/<env>.yaml`.
 - https://github.com/national-data-platform/jupyterlab-git - Special version of JupyterLab GIT extension. It was created to allow passing GIT link into GIT Clone dialog for NDP needs. It is being installed on single-user server instance each time while spawning. Defined in `spawner.py`.
5. The main JupyterHub image is customized as well to be able to serve NDP logo images. It can be modified and built from `helm/k8s_hub_docker_image/Dockerfile`. The image name is in `helm/ndp-hub/values.yaml`; in case of creating new image version, change the tag in `helm/ndp-hub/config/<env>.yaml`:
   ```
   hub:
     image:
       tag: "2.0.15"
   ```
   
6. All NDP docker images and Python packages(PyPi) are stored in NRP Gitlab (https://gitlab.nrp-nautilus.io/).
- **Gitlab Container Registry (for Docker images)**. Enter your Gitlab username and personal access token:
``
docker login gitlab-registry.nrp-nautilus.io
``
Now, you should be able to push images to our Gitlab registry. For example: 
```
docker push gitlab-registry.nrp-nautilus.io/ndp/ndp-docker-images/jh:2.0.10
```

Our images are located at: https://gitlab.nrp-nautilus.io/ndp/ndp-docker-images/container_registry

- **GitLab Package Registry (for PyPi packages)**.
To be able to push or pull private Python packages, the local machine should be set up according to the instructions at https://gitlab.nrp-nautilus.io/help/user/packages/package_registry/index.
Add authentication (https://gitlab.nrp-nautilus.io/help/user/packages/pypi_repository/index.md#authenticate-with-a-deploy-token).

Create file: ~/.pypirc
```
[distutils]
index-servers =
    gitlab

[gitlab]
repository = https://gitlab.nrp-nautilus.io/api/v4/projects/ndp%2Fndp-docker-images/packages/pypi
username = <your_personal_access_token_name>
password = <your_personal_access_token>
```
After that, you'll be able to push PyPi packages, so they can be installed later by standard pip command:
```
pip install jupyterlab-git ndp-jupyterlab-extension --index-url https://gitlab.nrp-nautilus.io/api/v4/projects/3930/packages/pypi/simple
```

Our packages are located at: https://gitlab.nrp-nautilus.io/ndp/ndp-docker-images/-/packages 

