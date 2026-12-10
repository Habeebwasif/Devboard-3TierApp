## DevBoard: 3-Tier App with a DevSecOps Pipeline

DevBoard is a task board application with a React (Vite) frontend, a Go backend and a PostgreSQL database, containerised with Docker. I started from an existing project and templates, then configured and debugged the CI/CD pipeline. I also deployed it to Amazon EKS using GitOps with Argo CD.

## Architecture

### Application (runtime)

```mermaid
flowchart LR
    U[Browser] -->|localhost:8080| F
    subgraph D[Docker Compose]
        F[Frontend<br/>React + Vite :4173] -->|/api| B[Backend<br/>Go]
        B --> P[(PostgreSQL :5432)]
        P --- V[(pgdata volume)]
    end
```

### CI/CD pipeline

```mermaid
flowchart TD
    Dev[Developer] -->|push or merge to main| GH[GitHub Actions]

    subgraph CI[CI: GitHub-hosted runners]
        Q[Code quality]
        T[Tests]
        S[Secret scan]
        DS[Dependency scan]
        DC[Hadolint + Trivy]
        SQ[SonarQube Cloud]
    end

    GH --> Q & T & S & DS & DC & SQ
    Q & T & S & DS & DC & SQ --> PUSH[Build and push images]
    PUSH --> HUB[(Docker Hub)]
    PUSH --> DEP

    subgraph CD[CD: self-hosted runner on my laptop]
        DEP[Deploy with Docker Compose] --> ZAP[OWASP ZAP scan]
    end

    HUB -->|pull images| DEP
```

### Kubernetes on Amazon EKS (GitOps)

```mermaid
flowchart LR
    Git[(GitHub: main<br/>k8s/eks)] -->|auto sync| Argo[Argo CD]
    User[Browser] --> NLB[AWS Network<br/>Load Balancer]

    subgraph EKS[EKS cluster: devboard-eks, us-west-1, 2 nodes]
        Argo
        subgraph NS[Namespace: devboard-ns]
            GW[Envoy Gateway<br/>HTTPRoute :80] --> FS[frontend-service :80]
            FS --> FE[Frontend Deployment :4173]
            FE -->|/api| BS[backend Service :8080]
            BS --> BE[Backend Deployment]
            BE --> PS[postgres headless Service :5432]
            PS --> PG[(Postgres StatefulSet)]
        end
    end

    NLB --> GW
    Argo -->|applies manifests| NS
    PG --- EBS[(EBS gp3 volume)]
    Hub[(Docker Hub)] -.->|image pull| FE & BE
```

The GitHub Actions pipeline and the Argo CD deployment are currently separate. The manifests use the `latest` image tag, so a new image push does not change Git and does not trigger a rollout.

### Pipeline stages

Runs on every push to `main` using GitHub Actions.

| Stage | What it does |
|---|---|
| Code quality and tests | Checks the code and runs tests |
| Secret scanning | Gitleaks looks for leaked credentials |
| Dependency scanning | Finds vulnerable packages |
| Docker checks | Hadolint lints Dockerfiles, Trivy scans for vulnerabilities |
| SonarQube Cloud | Static code analysis |
| Docker push | Publishes images to Docker Hub |
| Deploy | Runs Docker Compose on a self-hosted runner |
| DAST | OWASP ZAP baseline scan of the running app |

### Run locally

Requires Git and Docker Desktop.

```bash
git clone https://github.com/Habeebwasif/Devboard-3TierApp.git
cd Devboard-3TierApp
cp .env.example .env
docker compose up --build -d
```

Open http://localhost:8080. To stop it, run `docker compose down`.

### Deploy to EKS

Requires an AWS account, AWS CLI, `eksctl`, `kubectl` and Helm. **These resources cost money while they run.**

| Component | Purpose |
|---|---|
| EKS 1.36, 2 to 3 `m7i-flex.large` nodes | Kubernetes cluster |
| EBS CSI driver | Persistent storage for Postgres |
| AWS Load Balancer Controller | Creates the Network Load Balancer |
| Envoy Gateway v1.9.1 | Gateway API routing |
| Argo CD | Syncs the manifests from Git |

1. Create the cluster:

```bash
eksctl create cluster --name devboard-eks --region us-west-1 --version 1.36 \
  --nodegroup-name devboard-workers --node-type m7i-flex.large \
  --nodes 2 --nodes-min 2 --nodes-max 3 --managed
eksctl utils associate-iam-oidc-provider --cluster devboard-eks --region us-west-1 --approve
```

2. Add the EBS CSI driver:

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
eksctl create iamserviceaccount --cluster devboard-eks --region us-west-1 \
  --namespace kube-system --name ebs-csi-controller-sa --role-only \
  --role-name AmazonEKS_EBS_CSI_DriverRole --approve \
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy
eksctl create addon --cluster devboard-eks --region us-west-1 --name aws-ebs-csi-driver \
  --service-account-role-arn arn:aws:iam::${ACCOUNT_ID}:role/AmazonEKS_EBS_CSI_DriverRole
```

3. Install the AWS Load Balancer Controller:

```bash
curl -o /tmp/iam-policy.json https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/main/docs/install/iam_policy.json
aws iam create-policy --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file:///tmp/iam-policy.json
eksctl create iamserviceaccount --cluster devboard-eks --region us-west-1 \
  --namespace kube-system --name aws-load-balancer-controller --approve \
  --attach-policy-arn arn:aws:iam::${ACCOUNT_ID}:policy/AWSLoadBalancerControllerIAMPolicy
helm repo add eks https://aws.github.io/eks-charts && helm repo update
helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system \
  --set clusterName=devboard-eks --set region=us-west-1 \
  --set serviceAccount.create=false --set serviceAccount.name=aws-load-balancer-controller
```

4. Install Envoy Gateway and Argo CD:

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm --version v1.9.1 \
  -n envoy-gateway-system --create-namespace
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd port-forward svc/argocd-server 8082:443
```

5. In Argo CD (https://localhost:8082), connect this repository and create an app with revision `main`, path `k8s/eks` and auto sync enabled. If the CLI runs on a remote server, reach the port through an SSH tunnel.

6. Get the public address:

```bash
kubectl -n devboard-ns get gateway devboard-gateway
```

**Clean up:** delete the app in Argo CD, then run:

```bash
kubectl delete namespace devboard-ns
eksctl delete cluster --name devboard-eks --region us-west-1
```

### Problems I solved

- **Empty secrets:** secret names did not match the names used in the workflows.
- **Vulnerable dependencies:** reduced npm audit findings from 15 to 0, resolving a Vite plugin conflict.
- **Port conflicts:** other local containers were using ports 8080 and 8081.
- **Wrong images:** the deployment was pulling another account's images.
- **DAST failure:** moved the scan to the self-hosted runner so it could reach the app.