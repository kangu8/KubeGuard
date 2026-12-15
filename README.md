<h1 align="center">KubeGuard</h1>

<p align="center"><strong>Español</strong> | <a href="README.en.md">English</a></p>

<p align="center"><strong>Kubernetes · Laboratorio DevSecOps y seguridad de contenedores</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Kubernetes-K3s-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes K3s">
  <img src="https://img.shields.io/badge/Docker-Containers-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Containers">
  <img src="https://img.shields.io/badge/FastAPI-Python-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI Python">
  <img src="https://img.shields.io/badge/Trivy-Security-7B42BC?style=flat-square&logo=trivy&logoColor=white" alt="Trivy Security">
  <img src="https://img.shields.io/badge/GitHub_Actions-CI-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub_Actions CI">
</p>

<p align="center">
  <a href="#arquitectura">Arquitectura</a> ·
  <a href="#aplicación">Aplicación</a> ·
  <a href="#devsecops">DevSecOps</a> ·
  <a href="#validación-de-seguridad">Validación de seguridad</a> ·
  <a href="#documentación">Documentación</a>
</p>

## Descripción general

KubeGuard es un laboratorio práctico de Kubernetes en el que he desarrollado, desplegado y securizado una aplicación de gestión de eventos de seguridad. Combina un clúster local K3s, una API FastAPI con persistencia SQLite, automatización de pruebas, análisis de vulnerabilidades y aislamiento de red mediante NetworkPolicies.

| Entorno | Configuración |
| --- | --- |
| Kubernetes | k3d / K3s · 2 nodos (1 servidor, 1 agente) |
| Aplicación | FastAPI · SQLite · Dashboard |
| Carga de referencia | NGINX · 2 réplicas |
| Persistencia | PVC 1 GiB · local-path |
| Pruebas automatizadas | 7 pytest superadas en la validación original |
| Seguridad de imagen | 53 → 0 HIGH · 0 CRITICAL (escaneo histórico) |
| Entrega | GitHub Actions CI · despliegue local manual |

## Arquitectura

```mermaid
flowchart TB
    subgraph HOST["Entorno local"]
        W["Windows 11 / WSL 2"] --> D["Docker Desktop"] --> K["k3d / K3s"]
        B["Navegador"]
    end
    subgraph CLUSTER["Kubernetes · 2 nodos"]
        N["Servidor + agente K3s"]
        subgraph APP["Namespace: kubeguard"]
            WEB["NGINX · 2 Pods"]
            SVC["ClusterIP · TCP 8000"] --> API["FastAPI / Dashboard"]
            API --> PVC[("PVC 1 GiB / SQLite")]
            P["NetworkPolicy"] -.-> API
            H["non-root / read-only / seccomp"] -.-> API
            C["authorized-client"] -->|"Permitido"| SVC
            WEB -. "Denegado" .-> SVC
        end
        subgraph TEST["Namespace: kubeguard-attack"]
            A["Pod de prueba no autorizado"]
        end
        A -. "Denegado" .-> SVC
    end
    K --> N
    B -->|"kubectl port-forward"| SVC
    subgraph CI["GitHub Actions · CI"]
        R["Push / PR"] --> T["pytest"] --> I["Docker build"] --> V["Trivy HIGH / CRITICAL"]
    end
    M["Importación y despliegue manual"] -.-> API
    classDef platform fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef allowed fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef denied fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class K,API,CI platform
    class C allowed
    class A denied
```

Las NetworkPolicies protegen los Pods de la API, no el objeto Service. El clúster es local, con un único nodo de control; no ofrece alta disponibilidad. La CI valida código e imágenes, pero no despliega automáticamente.

## Aplicación

La API recibe y consulta eventos de seguridad simulados, valida los datos mediante Pydantic y los almacena en SQLite. El dashboard permite visualizar eventos, severidades y fuentes.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4b86aff6-0ef6-49aa-af40-6fa4832a82a9" width="950" alt="KubeGuard security events dashboard">
  <br><em>Dashboard de eventos de seguridad simulados.</em>
</p>

| Método | Endpoint | Función |
| --- | --- | --- |
| GET | / | Información de la API |
| GET | /health | Estado de salud |
| GET | /ready | Readiness |
| POST | /events | Registrar evento |
| GET | /events | Consultar eventos |
| GET | /dashboard | Dashboard |

## DevSecOps

### Integración continua

El workflow de GitHub Actions ejecuta las pruebas con pytest, construye la imagen multistage de Docker y analiza vulnerabilidades del sistema operativo y dependencias con Trivy. Los hallazgos HIGH o CRITICAL provocan el fallo del job.

<p align="center">
  <img src="https://github.com/user-attachments/assets/6bc15424-b087-4c6f-96ea-6d1323648318" width="850" alt="GitHub Actions CI successful execution">
  <br><em>Ejecución histórica de la CI.</em>
</p>

[Workflow de CI](.github/workflows/ci.yml) · [Ejecuciones en GitHub Actions](https://github.com/kangu8/KubeGuard/actions)

### Optimización y hardening de imágenes

| Imagen | Uso de disco | HIGH | CRITICAL |
| --- | ---: | ---: | ---: |
| Debian Slim | 204 MB | 53 | 0 |
| Alpine | 100 MB | 5 | 0 |
| Alpine Hardened | 100 MB | 0 | 0 |
| **Alpine Multistage** | **100 MB** | **0** | **0** |

Reducción aproximada del 51 % en uso de disco y de 53 a 0 hallazgos HIGH detectados por Trivy durante la validación del 19/11/2026. Estos datos no garantizan la ausencia de vulnerabilidades actuales.

[Informe Debian](evidence/phase-03/debian-trivy.json) · [Informe Alpine Hardened](evidence/phase-03/alpine-hardened-trivy.json)

### Seguridad del contenedor

| Control | Configuración |
| --- | --- |
| Usuario sin privilegios | UID/GID 10001 |
| Sistema de archivos raíz | readOnlyRootFilesystem |
| Escalada de privilegios | allowPrivilegeEscalation: false |
| Linux capabilities | drop: ALL |
| seccomp | RuntimeDefault |
| Recursos | CPU 50m–500m · RAM 64–256 MiB |
| Sondas de salud | /health · /ready |

[Manifiesto de la API](k8s/base/api.yaml)

### Actualización controlada y persistencia

| Comprobación | Resultado histórico |
| --- | --- |
| Imagen desplegada | kubeguard-api:0.3.0-final |
| PVC | Mismo volumen de 1 GiB |
| Integridad SQLite | ok |
| Eventos antes / después | 3 → 4 |
| Registros originales conservados | 3/3 |
| Estrategia | Recreate |

Antes de actualizar se creó una copia consistente de SQLite y se comprobó su integridad. Después se verificaron los tres UUID originales y se registró un cuarto evento. [Evidencias de persistencia](evidence/phase-04/sqlite-persistence.txt).

## Validación de seguridad

### Red Team vs Blue Team · NetworkPolicies

En el escenario local, un Pod de otro namespace accedía inicialmente a cuatro eventos sin autenticación. Primero se aplicó aislamiento por namespace y después se restringió la entrada a TCP 8000 a Pods del mismo namespace con la etiqueta access=kubeguard-api.

| Prueba | Resultado observado |
| --- | --- |
| Acceso no autorizado inicial | HTTP 200 OK |
| Pod externo tras mitigación | Bloqueado |
| Pod NGINX no autorizado | Bloqueado |
| Cliente autorizado | HTTP 200 OK |
| Salud de FastAPI | Correcta |

<table>
  <tr><th width="50%">Acceso no autorizado bloqueado</th><th width="50%">Cliente autorizado</th></tr>
  <tr>
    <td><img src="evidence/scenario-01-network-isolation/attacker-blocked.png" alt="Blocked test Pod"></td>
    <td><img src="evidence/scenario-01-network-isolation/authorized-access.png" alt="Authorized test client"></td>
  </tr>
</table>

Las etiquetas de Pods no son credenciales. NetworkPolicies no sustituyen la autenticación de la API, RBAC ni controles de admisión.

[Laboratorio completo y reproducción](k8s/scenarios/README.md)

## Reproducción local

Requisitos: Docker Desktop con WSL 2, k3d y kubectl. Ejecutar desde la raíz del repositorio. Reutiliza el clúster si ya existe; no es necesario duplicarlo.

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

## Documentación

| Recurso | Contenido |
| --- | --- |
| [Guía técnica completa](README.technical.md) | Historial por fases, comandos y resultados originales (inglés) |
| [Fundación del clúster](evidence/phase-01/) | Nodos, Pods y NGINX |
| [API](evidence/phase-02/) | Evidencias del despliegue |
| [Trivy](evidence/phase-03/) | Informes de vulnerabilidades |
| [SQLite](evidence/phase-04/) | Actualización y persistencia |
| [Network isolation](k8s/scenarios/) | Manifiestos y escenario de seguridad |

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

## Estado y próximos pasos

| Área | Estado |
| --- | --- |
| Clúster, NGINX y API | Implementado |
| CI, Trivy y hardening | Implementado |
| PVC y actualización controlada | Validado |
| NetworkPolicies | Validado en laboratorio |
| Helm / Argo CD | Pendiente |
| RBAC / Kyverno | Pendiente |
| Prometheus / Grafana / Falco | Pendiente |

Laboratorio de aprendizaje, no plataforma SOC de producción. La API no cuenta con autenticación, SQLite utiliza una sola réplica y almacenamiento local, y el despliegue no es de alta disponibilidad. Los resultados corresponden a pruebas históricas, no a monitorización continua.

---

<p align="center"><strong>KubeGuard</strong> · Kubernetes · DevSecOps · Container Security</p>
