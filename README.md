# K8s NGINX Ingress Controller & IP-Based Routing (RWO Profile)

Standalone **NGINX Ingress Controller** installation and hostless IP-based routing manifest designed for bare-metal / self-managed Kubernetes clusters without external cloud load balancers.

Built as a modular companion to the **RWO (Ceph RBD)** deployment profile of [nextgen-v2-devops-platform-argocd-gitops-cephfs](https://github.com/lukmy10/nextgen-v2-devops-platform-argocd-gitops-cephfs).

---

## 🏗 Traffic Flow Architecture

```text
Client (Browser / curl)
   │
   ▼  HTTP (Port 80) via Node Public IP
[ AWS Security Group (Port 80) + Host UFW ]
   │
   ▼  hostNetwork: true
[ NGINX Ingress Controller (DaemonSet) ]
   │
   ▼  Calico Overlay Network
[ Nginx Service (jenkins namespace) ] ──▶ [ Nginx Pod (Ceph RBD RWO) ]
```

---

## 📂 Repository Structure

```text
k8s-nginx-ingress-ip-routing/
├── manifests/
│   └── ingress.yaml               # Hostless Ingress routing "/" traffic to Nginx in the jenkins namespace
├── scripts/
│   └── install_ingress_nginx.sh   # Helm installation script (DaemonSet + hostNetwork: true)
└── README.md
```

---

## 🛡 Prerequisites (Firewall Configuration)

Because the ingress controller runs with `hostNetwork: true`, TCP port **80** must be open on cluster nodes (and **8443** if admission webhooks remain enabled).

### 1. Host Firewall (UFW)
Run on both control-plane (`kserver01r01`) and worker (`knode01r01`) nodes:
```bash
sudo ufw allow 80/tcp
sudo ufw allow 8443/tcp
```

### 2. AWS Security Groups (AWS Only — Allow TCP Port 80)

> **Note for DigitalOcean users:** This step applies **only to AWS**. DigitalOcean Droplets do not enforce a VPC Security Group by default—configuring the host-level **UFW** firewall in Step 1 is sufficient.

#### Option A: Via AWS CLI
Run from your local machine to open port `80` on both `kserver-sg` and `knode-sg`:
```bash
for SG_NAME in kserver-sg knode-sg; do
  SG_ID=$(aws ec2 describe-security-groups \
    --filters "Name=group-name,Values=$SG_NAME" \
    --query "SecurityGroups[0].GroupId" \
    --output text)
  aws ec2 authorize-security-group-ingress \
    --group-id "$SG_ID" \
    --protocol tcp \
    --port 80 \
    --cidr 0.0.0.0/0
done
```

#### Option B: Via AWS Console (Web UI)
1. Open **EC2** -> **Security Groups**.
2. Select **`kserver-sg`** (and repeat for **`knode-sg`**).
3. Click **Edit inbound rules** -> **Add rule**:
   - **Type:** `HTTP` (TCP, Port `80`)
   - **Source:** `Anywhere-IPv4` (`0.0.0.0/0`)
4. Click **Save rules**.

#### Option C: Permanently in Terraform (`terraform_aws/main.tf`)
Add the following ingress block to `kserver-sg` and `knode-sg`:
```hcl
ingress {
  description = "HTTP Ingress"
  from_port   = 80
  to_port     = 80
  protocol    = "tcp"
  cidr_blocks = ["0.0.0.0/0"]
}
```

---

## 🚀 Usage

### 1. Install NGINX Ingress Controller
```bash
chmod +x scripts/install_ingress_nginx.sh
./scripts/install_ingress_nginx.sh
```

### 2. Apply Ingress Routing (`jenkins` Namespace)
```bash
kubectl apply -f manifests/ingress.yaml
```

### 3. Verify Deployment
```bash
kubectl get pods -n ingress-nginx -o wide
kubectl get ingress -n jenkins
curl -I http://<NODE_PUBLIC_IP>/
```

---

## 📄 License
Open-source under the **Apache-2.0** license.
