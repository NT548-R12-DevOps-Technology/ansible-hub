# Ansible Hub for Automation Configuration

## 1. Overview

Ansible Hub centralizes playbooks and roles to automate K0s, Observability, OpenVPN, and related components. The goal is to standardize deployment, make it easy to extend, and simplify troubleshooting ^^.

## 2. Configuration Details

### 2.0 WSL Ubuntu SSH Key & Ansible Config Setup
When running from WSL Ubuntu inside `/mnt/c/...`, copy the private key to `~/.ssh/` with `0600` permissions and export `ANSIBLE_CONFIG`:

```bash
mkdir -p ~/.ssh
cp ../key_pair/k0s_key ~/.ssh/k0s_key
chmod 600 ~/.ssh/k0s_key
export ANSIBLE_CONFIG=./ansible.cfg
```

### 2.1 OpenVPN Server (`k0s/shared`)
Provision OpenVPN from `inventories/k0s/shared/openvpn.ini` (automatically pushes routes for `10.19.0.0/16` + peered clusters `10.10/11/12.0.0/16`):

```bash
ansible-playbook -i inventories/k0s/shared/openvpn.ini playbooks/openvpn_setup.yml --private-key ~/.ssh/k0s_key
```

Connect to the infrastructure after the configuration is completed (re-import `./vpn/devops.ovpn` whenever `k0s/shared` OpenVPN is recreated):

```bash
sudo pkill openvpn || true
sudo openvpn --config ./vpn/devops.ovpn --daemon
ping -c 2 10.19.21.10
```

### 2.2 Kubernetes (k0s: `dev`, `stag`, `prod`)
Configure each independent k0s cluster (`dev`, `stag`, or `prod`):

```bash
# Dev cluster (10.10.0.0/16)
ansible-playbook -i inventories/k0s/dev/kubernetes.ini playbooks/k0s_setup.yml --private-key ~/.ssh/k0s_key

# Staging cluster (10.11.0.0/16)
ansible-playbook -i inventories/k0s/stag/kubernetes.ini playbooks/k0s_setup.yml --private-key ~/.ssh/k0s_key

# Production cluster (10.12.0.0/16)
ansible-playbook -i inventories/k0s/prod/kubernetes.ini playbooks/k0s_setup.yml --private-key ~/.ssh/k0s_key
```

Then fetch and save a separate kubeconfig file for each cluster (`~/.kube/config-dev`, `~/.kube/config-staging`, `~/.kube/config-prod`) from its master node:

```bash
mkdir -p ~/.kube

# Dev (10.10.11.10)
ssh -i ~/.ssh/k0s_key ubuntu@10.10.11.10 'sudo cat /var/lib/k0s/pki/admin.conf' > ~/.kube/config-dev
sed -i 's#https://localhost:6443#https://10.10.11.10:6443#' ~/.kube/config-dev

# Staging (10.11.11.10)
ssh -i ~/.ssh/k0s_key ubuntu@10.11.11.10 'sudo cat /var/lib/k0s/pki/admin.conf' > ~/.kube/config-staging
sed -i 's#https://localhost:6443#https://10.11.11.10:6443#' ~/.kube/config-staging

# Production (10.12.11.10)
ssh -i ~/.ssh/k0s_key ubuntu@10.12.11.10 'sudo cat /var/lib/k0s/pki/admin.conf' > ~/.kube/config-prod
sed -i 's#https://localhost:6443#https://10.12.11.10:6443#' ~/.kube/config-prod
```

Switch clusters cleanly by passing `KUBECONFIG=...` (or `export KUBECONFIG=...`):

```bash
export KUBECONFIG=~/.kube/config-dev
kubectl get nodes -o wide

# Or pass inline per command / deploy script:
KUBECONFIG=~/.kube/config-dev SEAL_SECRETS=true ./scripts/platform/deploy-dev.sh
KUBECONFIG=~/.kube/config-staging SEAL_SECRETS=true ./scripts/platform/deploy-staging.sh
KUBECONFIG=~/.kube/config-prod SEAL_SECRETS=true ./scripts/platform/deploy-prod.sh
```

For all k0s environments, the ingress-nginx HTTP NodePort is pinned to `30293` so each cluster's AWS ALB target group can forward traffic consistently without changing Terraform.

### 2.3 Observability (`k0s/shared`)
Observability is deployed via `playbooks/observability_setup.yml` on `inventories/k0s/shared/observability.ini` (`10.19.21.10`).

These playbooks also use the `kubeconfig` role, so you pass both:
- The shared observability inventory (`inventories/k0s/shared/observability.ini`)
- The target k0s cluster inventory (`inventories/k0s/<env>/kubernetes.ini`, e.g. `stag`)

To deploy Grafana, Prometheus, and Loki on the single `k0s/shared` observability node (Tempo disabled):

```bash
ansible-playbook \
  -i inventories/k0s/shared/observability.ini \
  -i inventories/k0s/stag/kubernetes.ini \
  playbooks/observability_setup.yml \
  --private-key ~/.ssh/k0s_key
```

**Access Observability UIs via VPN** (no ALB needed — connect directly to the observability node IP `10.19.21.10`):
- **Grafana**: `http://10.19.21.10:3000` (default credentials: `admin` / `admin`)
- **Prometheus**: `http://10.19.21.10:9090`

> **Windows + WSL note**: If you run `sudo openvpn` inside WSL and your Windows browser cannot reach `10.19.21.10:3000`, either import `./vpn/devops.ovpn` in **OpenVPN GUI on Windows** or forward port `3000` from WSL and open `http://localhost:3000`:
> ```bash
> ssh -i ~/.ssh/k0s_key -L 3000:127.0.0.1:3000 ubuntu@10.19.21.10 -N
> ```

Or just apply monitoring (Prometheus and Grafana only):

```bash
ansible-playbook \
  -i inventories/k0s/shared/observability.ini \
  -i inventories/k0s/stag/kubernetes.ini \
  playbooks/monitoring_setup.yml \
  --private-key ~/.ssh/k0s_key
```

For Alertmanager config, run:

```bash
cp roles/observability/alertmanager/defaults/main.yml.example \
   roles/observability/alertmanager/defaults/main.yml
```

Then fill in the Telegram token and chat ID locally.

#### 2.3.1 Grafana
Dashboards are provisioned automatically from `roles/observability/grafana/files/dashboards`.

**Grafana Login**

![Grafana Login](images/grafana_console_login.png)

**Grafana Console**

![Grafana Console](images/grafana_console.png)

#### 2.3.2 Prometheus
Prometheus system metrics dashboard screenshot:

![Prometheus System Metrics Dashboard](images/prometheus_system_metrics_dashboard.png)

#### 2.3.3 Loki
Loki collects and queries both system logs and application logs.

**Loki Dashboard for System**
System logging dashboard screenshots are stored in `images/`:

![Loki System Dashboard](images/loki_system_dashboard.png)

**Loki Dashboard for Microservices**
Microservices ([mini-ecommerce](https://github.com/NT114-Q21-Specialized-Project/mini-ecommerce-microservices)) logging dashboard:

![Loki Microservices Dashboard](images/loki_mini_ecommerce_dashboard.png)

### 2.4 MinIO
MinIO is deployed via `playbooks/minio_setup.yml` and role `roles/minio`.

Use inventory generated by Terraform stack `jenkins-kvm-hub/terraform/stacks/minio`:

```bash
ansible-playbook -i inventories/dev/minio.ini playbooks/minio_setup.yml
```

Default endpoints:

- API: `http://192.168.201.30:9000`
- Console: `http://192.168.201.30:9001`

**MinIO Console Login**

![MinIO Login](images/minio_login.png)

Default credentials are defined in `roles/minio/defaults/main.yml` and should be changed before production use.

### 2.6 SonarQube (Temporarily Disabled)
> **Note:** The SonarQube node is currently commented out and not provisioned in Terraform/Ansible.

<!-- Temporarily disabled: SonarQube node is not used.
Terraform generates `inventories/staging/sonarqube.ini` with the private IP of
the SonarQube EC2 instance. Connect to the staging VPN first, then verify the
host is reachable:

```bash
ansible -i inventories/staging/sonarqube.ini sonarqube -m ping
```

Install SonarQube:

```bash
ansible-playbook \
  -i inventories/staging/sonarqube.ini \
  playbooks/sonarqube_install.yml
```

The playbook installs SonarQube Community Build natively on the EC2 instance
with Java 21 and PostgreSQL. It also configures the required Linux kernel
settings, creates a dedicated service user, and runs SonarQube with systemd.

After installation, access the web interface through the VPN:

```text
http://10.0.23.10:9000
```

**SonarQube Login**

![SonarQube Login](images/sonarqube_login.png)
**SonarQube Projects Dashboard**

![SonarQube Projects Dashboard](images/sonarqube_projects_dashboard.png)

The initial administrator credentials are `admin/admin`. SonarQube requires
the password to be changed after the first login.

**Create a SonarQube Project**

![Create a SonarQube Project](images/sonarqube_create_project.png)

**Create a SonarQube Analysis Token**

Open **My Account > Security** and generate a Global Analysis Token for
Jenkins. Store the token in Ansible Vault as `sonarqube_token`.

![Create a SonarQube Analysis Token](images/sonarqube_analysis_token.png)

To check the service and startup logs:

```bash
ssh -i ../key_pair/k0s_key ubuntu@10.0.23.10
sudo systemctl status sonarqube --no-pager
sudo journalctl -u sonarqube -n 100 --no-pager
```
-->

### 2.7 Jenkins

Terraform generates `inventories/staging/jenkins.ini` with the private IPs of
the Jenkins controller and worker. Connect to the staging VPN first, then run:

```bash
ansible-playbook \
  -i inventories/staging/jenkins.ini \
  playbooks/jenkins_install.yml
```

The playbook installs Jenkins on the controller, prepares the worker with
Docker and CI tools, and configures controller-to-worker SSH automatically.

After Jenkins starts, open `http://10.0.22.10:8080`. Retrieve the initial
administrator password from the controller with:

```bash
ansible \
  -i inventories/staging/jenkins.ini \
  jenkins_master \
  --become \
  -m command \
  -a "cat /var/lib/jenkins/secrets/initialAdminPassword"
```

Credentials are optional (GitHub, Docker Hub, SonarQube, Snyk, and others). To provide them through
Ansible Vault:

```bash
cp secrets.yml.example secrets.yml
ansible-vault encrypt secrets.yml
ansible-playbook \
  -i inventories/staging/jenkins.ini \
  playbooks/jenkins_install.yml \
  --ask-vault-pass \
  --extra-vars @secrets.yml
```

### 2.8 Snyk

Snyk CLI runs on the Jenkins worker. The Snyk API token is stored in the
encrypted `secrets.yml` file and provisioned on the Jenkins controller as a
Secret text credential with the ID `snyk-token`.

Create an API token in Snyk, then add it to the existing Vault file:

```bash
EDITOR=nano ansible-vault edit secrets.yml
```

```yaml
snyk_token: "<SNYK_API_TOKEN>"
trivy_telegram_bot_token: "<TRIVY_BOT_TOKEN>"
trivy_telegram_chat_id: "<TRIVY_CHAT_ID>"
snyk_telegram_bot_token: "<SNYK_BOT_TOKEN>"
snyk_telegram_chat_id: "<SNYK_CHAT_ID>"
```

Trivy and Snyk use separate Telegram bots. Jenkins stores them as four Secret
text credentials: `trivy-telegram-bot-token`, `trivy-telegram-chat-id`,
`snyk-telegram-bot-token`, and `snyk-telegram-chat-id`.

Apply the Jenkins playbook to install Snyk CLI on the worker and update the
Jenkins credential:

```bash
ansible-playbook \
  -i inventories/staging/jenkins.ini \
  playbooks/jenkins_install.yml \
  --ask-vault-pass \
  --extra-vars @secrets.yml
```

Verify the CLI installation on the Jenkins worker:

```bash
ansible \
  -i inventories/staging/jenkins.ini \
  jenkins_workers \
  --become \
  -a "snyk --version"
```

The application `Jenkinsfile` injects `snyk-token` only while the Snyk
dependency stage is running. It scans each service dependency manifest before
the image is built. High or Critical findings mark the Snyk stage unstable,
`snyk monitor` publishes the latest result to Snyk.io, and Jenkins sends the
combined CSV report through the dedicated Snyk Telegram bot. Trivy scans the
built container image and sends its HTML report through the separate Trivy bot.
