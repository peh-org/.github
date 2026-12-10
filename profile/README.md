# Platform Engineering Org

## Repos
### platform_core
- Create Infrastructure via OpenTofu
    - Docker Network
    - Kind Cluster
        - 1 Control Plane, 1 Worker
        - Update API Server to use Keycloak Authentication
    - Set thumbdrive as local-storage-path
    - Create TLS Cert
        - Running cluster on local machine. When using public URL, use cert-manager to manager TLS Certs via Let's Encrypt
    - Creat Namespaces
        - cert-manager, local-storage-path
    - Bootstrap FluxCD and monitor platform_gitops repo

### platform_gitops
- Create and order FluxCD layers
- Points to platform_services repo

### platform_services
- Services to run in Cluster
    - Istio
    - OpenBao
    - External Secrets Operator
    - Gatekeeper
    - Cert-Manager
    - Cloud Native Postgres
    - Keycloak
- Managed by Platform Team, not Dev/App teams

# High-level Process
- Create Network (VNET and Subnets)
- Create Kubernetes Cluster
- Deploy FluxCD into Cluster to track repos & manifests and manage application deployments
- Install Gatekeeper to set constraints on cluster users
- Create Namespaces
- Create `thumbdrive` StorageClass
- Install Istio Service Mesh in cluster to manage Networking, add Security & Observability
- Add OpenBao and store secrets in OpenBao Pods
- Add ExternalSecretsOperator to give ability to inject secrets
- Create ClusterSecretStore and ExternalSecrets (ClusterSecretStore references ESO and ExternalSecrets reference OpenBao)
- Install CloudNative-PG Postgres
- Install Keycloak

# Steps To Create Cluster
0. make sure local storage is clear
    - `sudo rm -rf /mnt/proxmox/dynamic/keycloak/* /mnt/proxmox/dynamic/openbao/*`
1. platform_core
    - `tofu apply`
        - docker network, kind cluster, bootstrap flux
        - make sure namespace `flux-system` is there and all resources are in good shape
        - adds `/platform-gitops/flux-system` repo with Flux config files
    - Flux is bootstrapped and should start monitoring `platform_gitops` repo which updates cluster based on `platform_services`
        - `platform_gitops`
            - `/environments/sandbox/tenants/platform-services` tracks changes in `platform_services` repo via Kustomize files
2. Once `kubectl -n openbao get pods openbao-openbao-0` is ready (`Ready: 0/1, Status: Running`) run the following commands to add secrets
    - Initialize and Unseal (once per fresh cluster)
        - `kubectl -n openbao exec openbao-openbao-0 -- bao operator init -key-shares=1 -key-threshold=1 -format=json > bao-init.json`
            - creates `bao-init.json` on local machine. contains unseal_keys and root_token needed later
        - `kubectl -n openbao exec -it openbao-openbao-0 -- bao operator unseal   # paste the unseal unseal_keys_hex`
    - Log in and enable the engines
        - `kubectl -n openbao exec -it openbao-openbao-0 -- sh`
        - `export BAO_TOKEN=<root token>`
        - `bao secrets enable -path=secret kv-v2`
        - `bao auth enable kubernetes`
        - `bao write auth/kubernetes/config kubernetes_host="https://kubernetes.default.svc"`
    - Policy and role for ESO
        - `bound_service_account_names=external-secrets` and `bound_service_account_namespaces=external-secrets` must match clustersecretstore.yaml values
``` bash
bao policy write eso-read - <<'EOF'
path "secret/data/postgres/*"    { capabilities = ["read"] }
path "secret/data/keycloak/*"    { capabilities = ["read"] }
path "secret/metadata/postgres/*" { capabilities = ["read", "list"] }
path "secret/metadata/keycloak/*" { capabilities = ["read", "list"] }
EOF

bao write auth/kubernetes/role/external-secrets \
  bound_service_account_names=external-secrets \
  bound_service_account_namespaces=external-secrets \
  policies=eso-read ttl=1h
```
2. cont'd
    - Seed the secrets
        - `bao kv put -mount=secret postgres/admin password=<password>`
        - `bao kv put -mount=secret postgres/keycloakuser password=<password>`
        - `bao kv put -mount=secret keycloak/admin password=`
        - `bao kv get -mount=secret postgres/keycloakuser    # verify`
    - Let ESO pick it up
        - `flux reconcile kustomization platform-services-secrets --with-source`
        - `kubectl get clustersecretstore openbao-secret-store    # READY True`
        - `kubectl -n keycloak get externalsecret                  # SecretSynced`
3. Create Keycloak Realm
    - `https://keycloak.localtest.me:30443/auth/`
    - username: admin
    - password: same value used in command `bao kv put -mount=secret keycloak/admin password`
    - use realm template `platform_services/environments/sandbox/keycloak/keycloak_resources/kubernetes-realm.yaml`
4. Create new users in Keycloak Groups
5. Authenticate to cluster via CLI
    - `kubectl --user=oidc auth whoami`
    - log in with created user


# ToDo

### platform_admin (repos and users)
- bootstrap repos and add users to Github Org
- TODO
    - move code to `platform_team_admin`?
    - environment-based deployments (sandbox, app-dev, app-prod)
    - circleci

### platform_core (Infrastructure & FluxCD)
- Create Docker Network
- Create Kind Cluster using Docker Network
- Install Flux inside of Kind Cluster (using OpenTofu)
- TODO
    - environment-based deployments (sandbox, app-dev, app-prod)
    - circleci

### platform_services (App of Apps. Manage application deployments)
- Install Istio in cluster. Manage version per environment (sandbox, app-dev, app-prod)
- Must be enabled for each namespace
    - `kubectl label namespace <namespace> istio-injection=enabled`
- TODO
    - integrate `flux.rego` into `.circleci/config.yml`
    - federate Keycloak to an external IdP (free github or google login). ask claude
    - replace manual kubeconfig with distributed one

### platform_gitops
- flux deployment configs live here
- watch `platform_services` repo for changes to kustomization or k8s manifests and update cluster as needed



## Config

### Terraform Integration
- Github Fine-grained PAT Permissions
    - Organization Permissions
        - Members: Read & Write
    - Repository
        - Administration: Read & Write
        - Commit Statuses: Read & Write
        - Contents: Read & Write
        - Custom Properties: Read & Write
        - Metadata: Read-only


### Git Commit Conventions
- There is no straightforward way to enforce a team member installing pre-commit hooks on their local machine. Still, you can simplify the process by including hook definitions in the source repository along with a script to make the installation seamless
    - Copy git hook file from repo and add to local machine. make file executable
    - `cp /app_code/platform-team-administration/.git-hooks/commit-msg /app_code/platform-team-administration/.git/hooks/commit-msg`
    - `chmod +x /app_code/platform-team-administration/.git/hooks/commit-msg`
    - `mv /app_code/platform-team-administration/.git/hooks/commit-msg /app_code/platform-team-administration/.git/hooks/commit-msg-ch01.sample` so I don't have to follow the rules



# Progress

## Chapter 2
### platform_admin
- create repos
    - platform-gitops
    - platform-services
- circleci issues
### platform_core
- create docker network
- create kind cluster
- bootstrap flux
- circleci issues
### platform_services
- bootstrap Istio in cluster. make it available for all applications
    - must be enabled for each namespace
        - `kubectl label namespace <namespace> istio-injection=enabled`

## Chapter 3
### platform_gitops (might not be correct repo for these test scripts)
- created test scripts
    - `security-audit.sh`: checks overly permissive rolebindings, service accounts using secrets, pods running as root
- Install Keycloak via Helm Charts in `platform_services`
    - mount thumb drive into Kind Cluster
        - local: `/mnt/proxmox`
        - kind cluster: `/mnt/thumbdrive`
        - `sudo mkfs.ext4 -L thumbdrive /dev/sda1`
        - `sudo mount /dev/sda1 /mnt/proxmox`
        - `sudo chown 1001:1001 /mnt/proxmox`
        - `sudo chmod 700 /mnt/proxmox`
    - add `resource.kind_cluster.dev.kind_config.node.extra_mounts.container_path = '/mnt/thumbdrive'`
    - install postgresql via Helm Chart
        - create PV,PVC for thumb drive in `platform_services/environments/base/postgres-pv.yaml`
