# CloudCart

<div align="center">

### Full-Stack E-Commerce Microservices on Kubernetes

[![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=0D1117)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![AWS](https://img.shields.io/badge/AWS-kOps-FF9900?logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**A hands-on cloud-native e-commerce platform with React, Express microservices, MySQL, Redis, Docker, Kubernetes, and AWS.**

[Architecture](#-architecture) · [Quick Start](#-quick-start) · [Deployment](#-kubernetes-deployment) · [Monitoring](#-monitoring) · [Screenshots](#-screenshots) · [Documentation](Documentation-microservices-project.txt)

</div>

---

## Overview

**CloudCart** demonstrates how a browser application can be decomposed into independently deployable services and operated on Kubernetes. The repository is intentionally designed as a **project generator**: a Bash script creates the application source, Dockerfiles, Kubernetes manifests, and deployment helpers outside the repository.

The platform provides a catalog-based storefront, cart and checkout flow, mock payment processing, inventory validation, shipment records, notifications, reviews, and administrative product creation.

> [!IMPORTANT]
> CloudCart is a DevOps and microservices learning project, not a production payment or commerce system. Before using real users or data, replace the development secrets, harden authentication, add TLS, configure durable backups, and review Kubernetes and database security.

---

## Key Features

| Category | Included capabilities |
| --- | --- |
| Storefront | Category filtering, search, product cards, responsive navigation, and product details |
| Customer flow | Registration, login, Redis-backed cart, order placement, and mock checkout |
| Domain operations | Inventory validation, shipment creation, notifications, and product reviews |
| Administration | Add-product interface with inventory initialization |
| Containers | Multi-stage React/NGINX frontend and independently built Node.js services |
| Kubernetes | Namespace, Deployments, Services, StatefulSet, ConfigMaps, Secret, PVC, probes, and Ingress |
| Resilience | Readiness and liveness probes plus CPU/memory requests and limits |
| Observability | Service `/metrics` endpoints and an optional Prometheus `ServiceMonitor` |
| Cloud provisioning | kOps cluster creation, AWS state-store bucket, EC2 nodes, and load balancer support |

---

## Architecture

![CloudCart architecture](architecture.png)

```mermaid
flowchart LR
    User([Browser]) --> LB[AWS Load Balancer]
    LB --> Ingress[NGINX Ingress]

    Ingress -->|/| Frontend[React Frontend]
    Ingress -->|/api| Gateway[API Gateway]

    Gateway --> Auth[Auth]
    Gateway --> UserSvc[User]
    Gateway --> Product[Product]
    Gateway --> Inventory[Inventory]
    Gateway --> Cart[Cart]
    Gateway --> Order[Order]
    Gateway --> Payment[Payment]
    Gateway --> Shipping[Shipping]
    Gateway --> Notification[Notification]
    Gateway --> Review[Review]

    Product --> MySQL[(MySQL)]
    Auth --> MySQL
    UserSvc --> MySQL
    Inventory --> MySQL
    Order --> MySQL
    Payment --> MySQL
    Shipping --> MySQL
    Notification --> MySQL
    Review --> MySQL
    Cart --> Redis[(Redis)]
    Product -. cache .-> Redis

    Prometheus[Prometheus] -->|scrape /metrics| Gateway
    Prometheus -->|scrape /metrics| Product
    Grafana[Grafana] --> Prometheus
```

### Service Responsibilities

| Component | Responsibility | Primary data store |
| --- | --- | --- |
| Frontend | Product catalog UI and customer/admin workflows | — |
| API Gateway | Routes `/api` requests to domain services | — |
| Auth Service | Registration and login | `auth_db` |
| User Service | User profile data | `user_db` |
| Product Service | Catalog and product creation | `product_db` / Redis |
| Inventory Service | Stock lookup and updates | `inventory_db` |
| Cart Service | Cart operations | Redis |
| Order Service | Coordinates checkout and order creation | `order_db` |
| Payment Service | Demonstration payment workflow | `payment_db` |
| Shipping Service | Shipment and tracking records | `shipping_db` |
| Notification Service | Order notifications | `notification_db` |
| Review Service | Product reviews | `review_db` |
| MySQL | Persistent application data | StatefulSet + PVC |
| Redis | Cart storage and product caching | Deployment |

---

## Technology Stack

| Layer | Technology |
| --- | --- |
| Frontend | React, NGINX |
| Backend | Node.js 20, Express.js |
| Databases | MySQL 8, Redis 7 |
| Containers | Docker |
| Orchestration | Kubernetes, kOps |
| Networking | NGINX Ingress Controller, AWS Load Balancer |
| Cloud | AWS EC2, EBS, S3, Route 53 |
| Observability | Prometheus Operator, ServiceMonitor, Grafana |

---

## Repository Layout

```text
.
├── README.md                              # Project overview and operations guide
├── Documentation-microservices-project.txt # Detailed architecture and interview guide
├── architecture.png                       # Architecture diagram
├── create_cloudcart_fixed.sh              # Generates the complete application
├── kops.sh                                # Creates or deletes the kOps cluster
├── LICENSE
└── Screenshoots/
    ├── Application-UI.png
    ├── Application-load-balancer.png
    ├── cluster-nodes.png
    ├── docker-hub-images.png
    ├── ec2-instances.png
    ├── Grafana-dashboard.png
    ├── prometheus.png
    ├── route53.png
    └── s3-bucket.png
```

The application source is generated into a separate directory. It is not committed to this repository.

---

## Prerequisites

### Local tools

- Linux environment or Linux-compatible shell
- Bash, `curl`, `wget`, and Python 3
- Docker and an accessible container registry
- `kubectl`, kOps, and Helm
- AWS CLI configured with sufficient permissions

### AWS provisioning

The included `kops.sh` is configured for:

| Setting | Default |
| --- | --- |
| Region | `ap-south-1` |
| Availability zones | `ap-south-1a`, `ap-south-1b` |
| Cluster name | `micro-k8s.local` |
| kOps state bucket | `micro-k8s-bkt` |
| Control plane | 1 × `m7i-flex.large` |
| Worker nodes | 2 × `m7i-flex.large` |
| Networking | Calico |
| Disk size | 40 GB for control plane and nodes |

Review these values before provisioning resources. AWS usage can incur charges.

---

## Quick Start

### 1. Configure and generate the project

The generator deletes the directory selected by `PROJECT` before it creates new files. Use a disposable path and back up any existing content first.

```bash
export PROJECT=cloudcart-ecommerce-microservices
export DOCKER_USER=your-dockerhub-username
export IMAGE_TAG=v1
export NAMESPACE=ecommerce
export MYSQL_ROOT_PASSWORD='replace-with-a-strong-unique-password'
export JWT_SECRET='replace-with-a-long-random-secret'

bash create_cloudcart_fixed.sh
cd "$PROJECT"
```

The script generates 11 Node.js containers (API Gateway plus 10 domain services), a React/NGINX frontend, MySQL initialization SQL, Kubernetes YAML, and helper scripts.

### 2. Build and publish images

```bash
docker login
export DOCKER_USER=your-dockerhub-username
export IMAGE_TAG=v1

./scripts/build-push.sh
```

The helper creates and pushes:

- `cloudcart-api-gateway:$IMAGE_TAG`
- `cloudcart-auth-service:$IMAGE_TAG`
- `cloudcart-user-service:$IMAGE_TAG`
- `cloudcart-product-service:$IMAGE_TAG`
- `cloudcart-inventory-service:$IMAGE_TAG`
- `cloudcart-cart-service:$IMAGE_TAG`
- `cloudcart-order-service:$IMAGE_TAG`
- `cloudcart-payment-service:$IMAGE_TAG`
- `cloudcart-shipping-service:$IMAGE_TAG`
- `cloudcart-notification-service:$IMAGE_TAG`
- `cloudcart-review-service:$IMAGE_TAG`
- `cloudcart-frontend:$IMAGE_TAG`

For a private registry, configure image pull secrets and update the generated Kubernetes manifests before deployment.

---

## Provision the AWS Cluster

Inspect `kops.sh`, then create the cluster from a Linux/AWS environment:

```bash
bash kops.sh create
kubectl get nodes
kubectl get pods -A
```

The script:

1. Creates or locates an SSH key.
2. Installs `kubectl` and kOps when missing.
3. Creates and versions the kOps S3 state bucket.
4. Creates a public-topology Calico cluster.
5. Waits up to 15 minutes for cluster validation.

> [!CAUTION]
> `bash kops.sh delete` is destructive. It requires typing `DELETE`, removes the kOps cluster and AWS infrastructure, deletes every S3 object version and delete marker, and deletes the configured state bucket.

---

## Kubernetes Deployment

Install the NGINX Ingress Controller:

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace
```

Deploy CloudCart from the generated project directory:

```bash
./scripts/deploy.sh
```

The deployment script applies:

1. `ecommerce` namespace
2. MySQL Secret and ConfigMap
3. MySQL StatefulSet
4. Redis Deployment/Service
5. Backend Deployments and Services
6. Frontend Deployment/Service
7. NGINX Ingress

Verify the workload:

```bash
kubectl get all -n ecommerce
kubectl get ingress -n ecommerce
kubectl get svc -n ingress-nginx ingress-nginx-controller
```

Open the hostname or AWS load balancer address returned for the Ingress or ingress-nginx controller. `/` serves the React application; `/api` sends requests to the API Gateway.

---

## Monitoring

Install the Prometheus Operator stack:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm upgrade --install kube-prometheus-stack \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false \
  --set prometheus.prometheusSpec.serviceMonitorNamespaceSelector.any=true
```

Apply the generated `ServiceMonitor`:

```bash
kubectl apply -f k8s/monitoring-optional.yaml
kubectl get servicemonitor -n ecommerce
```

The monitor selects services carrying `cloudcart-monitor: "true"` and scrapes `/metrics`.

For local Grafana access:

```bash
kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80
```

Then open `http://localhost:3000`. Retrieve the chart-provided Grafana credentials from the Helm secret rather than using default values in documentation or logs.

---

## Verification

The generated verification helper checks core resources and recent API Gateway logs:

```bash
./scripts/verify.sh
```

Useful manual checks:

```bash
kubectl get pods -n ecommerce -o wide
kubectl get endpoints -n ecommerce
kubectl get ingress -n ecommerce
kubectl logs -n ecommerce deploy/api-gateway --tail=100
kubectl logs -n ecommerce deploy/product-service --tail=100
kubectl describe pod -n ecommerce <pod-name>
kubectl rollout status deployment/product-service -n ecommerce
```

`verify.sh` also deletes the Redis key `products:list`. This is intentional cache invalidation, but it is not a read-only verification command.

### Troubleshooting

| Symptom | Check |
| --- | --- |
| Pod is `Pending` | `kubectl describe pod`; inspect schedulable CPU, memory, node capacity, and PVC events |
| Pod is `ImagePullBackOff` | Registry name, registry visibility, image tag, and image pull credentials |
| Service has no endpoints | Pod readiness, labels, container port, and Deployment selector |
| Database does not become ready | StatefulSet logs, secret values, storage provisioning, and PVC status |
| Ingress has no address | Ingress Controller pods, AWS Load Balancer events, and security groups |
| API returns upstream errors | API Gateway logs and the target service endpoint/logs |
| No monitoring targets | Prometheus Operator installation and `ServiceMonitor` namespace/label selection |

---

## AWS Cleanup

To remove a cluster provisioned with `kops.sh`:

```bash
bash kops.sh delete
```

Confirm only after:

- Backing up required configuration and data
- Confirming the region, bucket, and cluster names
- Checking for resources outside kOps, such as manually created load balancers or DNS records
- Reviewing the AWS billing console for remaining billable resources

---

## Screenshots

### Application

<p align="center">
  <img src="Screenshoots/Application-UI.png" alt="CloudCart application UI" width="90%">
</p>

### Infrastructure and Monitoring

<p align="center">
  <img src="Screenshoots/cluster-nodes.png" alt="Kubernetes cluster nodes" width="32%">
  <img src="Screenshoots/prometheus.png" alt="Prometheus dashboard" width="32%">
  <img src="Screenshoots/Grafana-dashboard.png" alt="Grafana dashboard" width="32%">
</p>

<p align="center">
  <img src="Screenshoots/Application-load-balancer.png" alt="AWS load balancer" width="32%">
  <img src="Screenshoots/docker-hub-images.png" alt="Docker images" width="32%">
  <img src="Screenshoots/ec2-instances.png" alt="EC2 instances" width="32%">
</p>

Additional evidence is available in [`Screenshoots/`](Screenshoots/). These captures document a previous deployment and do not imply that an AWS environment is currently running.

---

## Project Notes

Read [Documentation-microservices-project.txt](Documentation-microservices-project.txt) for:

- Detailed component and request flow
- Manual deployment procedures
- Troubleshooting and Kubernetes commands
- Resume and interview talking points
- Project strengths and known limitations

---

## Author

**Kunal Jadhav**

- Portfolio: [kunalcloud.shop](https://kunalcloud.shop/)
- GitHub: [@devkunaljadhav](https://github.com/devkunaljadhav)
- LinkedIn: [Kunal Jadhav](https://www.linkedin.com/in/devkunaljadhav)
- Email: [kunaljadhav1625@gmail.com](mailto:kunaljadhav1625@gmail.com)

---

## License

This project is licensed under the [MIT License](LICENSE).
