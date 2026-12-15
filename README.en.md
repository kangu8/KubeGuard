<h1 align="center">KubeGuard</h1>

<p align="center"><a href="README.md">Español</a> | <strong>English</strong></p>

<p align="center"><strong>Kubernetes · DevSecOps & Container Security Lab</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Kubernetes-K3s-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes K3s">
  <img src="https://img.shields.io/badge/Docker-Containers-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Containers">
  <img src="https://img.shields.io/badge/FastAPI-Python-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI Python">
  <img src="https://img.shields.io/badge/Trivy-Security-7B42BC?style=flat-square&logo=trivy&logoColor=white" alt="Trivy Security">
  <img src="https://img.shields.io/badge/GitHub_Actions-CI-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub_Actions CI">
</p>

<p align="center">
  <a href="#architecture">Architecture</a> ·
  <a href="#application">Application</a> ·
  <a href="#devsecops">DevSecOps</a> ·
  <a href="#security-validation">Security validation</a> ·
  <a href="#documentation">Documentation</a>
</p>

## Overview

KubeGuard is a hands-on Kubernetes lab in which I developed, deployed and hardened a security-event management application. It combines a local K3s cluster, a FastAPI API with SQLite persistence, automated tests, vulnerability scanning and network isolation using NetworkPolicies.

| Environment | Configuration |
| --- | --- |
| Kubernetes | k3d / K3s · 2 nodes (1 server, 1 agent) |
| Application | FastAPI · SQLite · Dashboard |
| Baseline workload | NGINX · 2 replicas |
| Persistence | PVC 1 GiB · local-path |
| Automated tests | 7 pytest passed during original validation |
| Image security | 53 → 0 HIGH · 0 CRITICAL (historical scan) |
| Delivery | GitHub Actions CI · manual local deployment |

## Architecture

```mermaid
flowchart TB
    subgraph HOST["Local environment"]
        W["Windows 11 / WSL 2"] --> D["Docker Desktop"] --> K["k3d / K3s"]
        B["Browser"]
    end
    subgraph CLUSTER["Kubernetes · 2 nodes"]
        N["K3s server + agent"]
        subgraph APP["Namespace: kubeguard"]
            WEB["NGINX · 2 Pods"]
            SVC["ClusterIP · TCP 8000"] --> API["FastAPI / Dashboard"]
            API --> PVC[("PVC 1 GiB / SQLite")]
            P["NetworkPolicy"] -.-> API
            H["non-root / read-only / seccomp"] -.-> API
            C["authorized-client"] -->|"Allowed"| SVC
            WEB -. "Denied" .-> SVC
        end
        subgraph TEST["Namespace: kubeguard-attack"]
            A["Unauthorized test Pod"]
        end
        A -. "Denied" .-> SVC
    end
    K --> N
    B -->|"kubectl port-forward"| SVC
    subgraph CI["GitHub Actions · CI"]
        R["Push / PR"] --> T["pytest"] --> I["Docker build"] --> V["Trivy HIGH / CRITICAL"]
    end
    M["Manual image import & deployment"] -.-> API
    classDef platform fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef allowed fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef denied fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class K,API,CI platform
    class C allowed
    class A denied
```

NetworkPolicies protect the API Pods, not the Service object. The local cluster has one control-plane node and is not highly available. CI validates code and images but does not deploy automatically.

## Application

The API ingests and retrieves simulated security events, validates input with Pydantic and stores data in SQLite. The dashboard displays events, severity levels and sources.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4b86aff6-0ef6-49aa-af40-6fa4832a82a9" width="950" alt="KubeGuard security events dashboard">
  <br><em>Simulated security events dashboard.</em>
</p>

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | / | API information |
| GET | /health | Health check |
| GET | /ready | Readiness |
| POST | /events | Create event |
| GET | /events | Retrieve events |
| GET | /dashboard | Dashboard |

## DevSecOps

### Continuous integration

The GitHub Actions workflow runs pytest, builds the multistage Docker image and scans OS and library vulnerabilities with Trivy. HIGH or CRITICAL findings fail the job.

<p align="center">
  <img src="https://github.com/user-attachments/assets/6bc15424-b087-4c6f-96ea-6d1323648318" width="850" alt="GitHub Actions CI successful execution">
  <br><em>Historical successful CI execution.</em>
</p>

[CI workflow](.github/workflows/ci.yml) · [GitHub Actions runs](https://github.com/kangu8/KubeGuard/actions)

### Image optimization and hardening

| Image | Disk usage | HIGH | CRITICAL |
| --- | ---: | ---: | ---: |
| Debian Slim | 204 MB | 53 | 0 |
| Alpine | 100 MB | 5 | 0 |
| Alpine Hardened | 100 MB | 0 | 0 |
| **Alpine Multistage** | **100 MB** | **0** | **0** |

Approximately 51% lower disk usage and a reduction from 53 to 0 HIGH findings detected by Trivy during validation on November 19, 2026. These results do not guarantee the absence of current vulnerabilities.

[Debian report](evidence/phase-03/debian-trivy.json) · [Hardened Alpine report](evidence/phase-03/alpine-hardened-trivy.json)

### Container security

| Control | Configuration |
| --- | --- |
| Non-root user | UID/GID 10001 |
| Root filesystem | readOnlyRootFilesystem |
| Privilege escalation | allowPrivilegeEscalation: false |
| Linux capabilities | drop: ALL |
| seccomp | RuntimeDefault |
| Resources | CPU 50m–500m · RAM 64–256 MiB |
| Health probes | /health · /ready |

[API manifest](k8s/base/api.yaml)

### Controlled upgrade and persistence

| Check | Historical result |
| --- | --- |
| Deployed image | kubeguard-api:0.3.0-final |
| PVC | Same 1 GiB volume |
| SQLite integrity | ok |
| Events before / after | 3 → 4 |
| Original records preserved | 3/3 |
| Strategy | Recreate |

A consistent SQLite backup was created and checked before upgrading. Afterward, the three original UUIDs were verified and a fourth event was inserted. [Persistence evidence](evidence/phase-04/sqlite-persistence.txt).

## Security validation

### Red Team vs Blue Team · NetworkPolicies

In the local scenario, a Pod in another namespace initially accessed four events without authentication. Namespace isolation was applied first, followed by ingress restricted to TCP 8000 from Pods in the same namespace with the label access=kubeguard-api.

| Test | Observed result |
| --- | --- |
| Initial unauthorized access | HTTP 200 OK |
| External Pod after mitigation | Blocked |
| Unauthorized NGINX Pod | Blocked |
| Authorized client | HTTP 200 OK |
| FastAPI health | Healthy |

<table>
  <tr><th width="50%">Unauthorized access blocked</th><th width="50%">Authorized client</th></tr>
  <tr>
    <td><img src="evidence/scenario-01-network-isolation/attacker-blocked.png" alt="Blocked test Pod"></td>
    <td><img src="evidence/scenario-01-network-isolation/authorized-access.png" alt="Authorized test client"></td>
  </tr>
</table>

Pod labels are not credentials. NetworkPolicies do not replace API authentication, RBAC or admission controls.

[Full lab and reproduction guide](k8s/scenarios/README.md)

## Local reproduction

Prerequisites: Docker Desktop with WSL 2, k3d and kubectl. Run from the repository root. Reuse an existing cluster instead of creating a duplicate.

```powershell
k3d cluster create kubeguard --servers 1 --agents 1 --wait --timeout 180s
kubectl config use-context k3d-kubeguard
docker build -t kubeguard-api:0.3.0-final .
k3d image import kubeguard-api:0.3.0-final -c kubeguard
kubectl apply -k k8s/base
kubectl rollout status deployment/kubeguard-api -n kubeguard
kubectl port-forward -n kubeguard svc/kubeguard-api 8002:8000
```

Dashboard: http://127.0.0.1:8002/dashboard

## Documentation

| Resource | Contents |
| --- | --- |
| [Full technical guide](README.technical.md) | Original phase-by-phase history, commands and results |
| [Cluster foundation](evidence/phase-01/) | Nodes, Pods and NGINX |
| [API](evidence/phase-02/) | Deployment evidence |
| [Trivy](evidence/phase-03/) | Vulnerability reports |
| [SQLite](evidence/phase-04/) | Upgrade and persistence |
| [Network isolation](k8s/scenarios/) | Security scenario and manifests |

```text
KubeGuard/
├── .github/workflows/
├── app/
├── k8s/
├── tests/
├── evidence/
├── Dockerfile
├── README.md
├── README.en.md
└── README.technical.md
```

## Status and roadmap

| Area | Status |
| --- | --- |
| Cluster, NGINX and API | Implemented |
| CI, Trivy and hardening | Implemented |
| PVC and controlled upgrade | Validated |
| NetworkPolicies | Lab validated |
| Helm / Argo CD | Planned |
| RBAC / Kyverno | Planned |
| Prometheus / Grafana / Falco | Planned |

Learning lab, not a production SOC platform. The API lacks authentication, SQLite uses a single replica with local storage, and the deployment is not highly available. Results represent historical tests rather than ongoing monitoring.

---

<p align="center"><strong>KubeGuard</strong> · Kubernetes · DevSecOps · Container Security</p>
