# spec.md — Especificación Técnica: cenace-mtr-ml

## 1. Visión General y Alcance
`cenace-mtr-ml` es una plataforma MLOps *end-to-end* desplegada en AWS para el pronóstico horario del Precio Marginal Local (PML) / consumo eléctrico del Mercado en Tiempo Real (**CENACE**) en México, incorporando variables meteorológicas de APIs externas (**NASA / Clima**).

### Objetivos Principales
- **Predicción a 24 horas:** Generar pronósticos horarios independientes ($t+1 \dots t+24$) para evitar la acumulación de error típica de esquemas autorregresivos.
- **Operación de bajo costo en AWS:** Ejecutar toda la carga privada **sin NAT Gateway**, usando **AWS Lambda fuera de la VPC** para egreso a internet y **VPC Endpoints** para servicios internos.
- **Observabilidad profesional:** Separar el consumo público (frontend) del monitoreo interno (Grafana OSS privado en EC2 vía túnel SSM).

---

## 2. Estrategia de Modelado y Evaluación
- **Enfoque:** **Direct Multi-Step Forecasting** con **24 modelos independientes** (uno por cada hora del horizonte $h \in \{1, \dots, 24\}$), lo que permite especializar hiperparámetros para horas pico vs. horas valle y habilitar inferencia paralela.
- **Modelos evaluados:**
  - *Baseline:* **ElasticNet**
  - *Principal:* **XGBoost** (24 instancias independientes)
- **Validación:** Esquema temporal (*rolling / expanding window*) sin fuga de datos (*data leakage*).
- **Métricas y pruebas estadísticas:**
  - Error principal: **SMAPE**
  - Comparación estadística frente al baseline: **Prueba de Diebold-Mariano**
- **Detección de Drift:** Evaluación periódica con **Evidently**, generando reportes en S3 (`monitoring/`) y métricas hacia CloudWatch.

---

## 3. Arquitectura de Infraestructura (AWS v4 — Sin NAT Gateway)

### 3.1 Entorno Local y CI/CD
- **Desarrollo local:** Linux Mint, gestión de dependencias con `uv` (`pyproject.toml`), pruebas unitarias con `pytest`, despliegue de infraestructura con **AWS CDK** e inicio de sesión vía **IAM Identity Center (SSO / `AWS_PROFILE`)**.
- **CI/CD:** **GitHub Actions** con autenticación **OIDC** (sin llaves estáticas) para *build & push* de imágenes Docker hacia **Amazon ECR**.

### 3.2 Capa de Ingesta (Fuera de la VPC)
- **Amazon EventBridge:** Reglas programadas (*cron*) para ingesta diaria y evaluación de *drift*.
- **AWS Lambda (`Ingestion Function`):** Desplegada **fuera de la VPC** para acceso HTTPS directo a CENACE y APIs de clima sin requerir NAT Gateway.
  - Persiste datos en `s3://cenace-mtr-ml/raw/` y `s3://cenace-mtr-ml/features/`.
  - Dispara el entrenamiento en ECS cuando el conjunto `features/` se actualiza correctamente.

### 3.3 Red Privada y VPC Endpoints
- **Subred Pública:** Contiene únicamente el **Application Load Balancer (ALB)** con HTTPS (443) y CORS habilitado.
- **Subred Privada (sin NAT Gateway):** Contiene las tareas/servicios de ECS Fargate y el plano de administración.
- **Endpoints obligatorios:**
  - **S3 Gateway Endpoint** (acceso privado y gratuito al bucket `cenace-mtr-ml`).
  - **Interface Endpoints (PrivateLink):** `ecr.api`, `ecr.dkr` y **Secrets Manager / Parameter Store**.

### 3.4 Cómputo Privado (ECS Fargate — CPU Multinúcleo)
- **`Training Task`:** Entrena y compara los 24 horizontes directos (ElasticNet vs. XGBoost), registra experimentos en MLflow y guarda artefactos en `artifacts/`.
- **`Monitoring Task`:** Ejecuta **Evidently** para evaluar *data drift* y degradación de métricas. Si se cumplen criterios, dispara reentrenamiento con *cooldown* o envía alerta a SNS.
- **`MLflow Server`:** Servidor privado bajo demanda con almacenamiento de artefactos en S3.
- **`Serving Service`:** API en **FastAPI** que carga los 24 modelos desde `s3://cenace-mtr-ml/artifacts/` y expone endpoints JSON detrás del ALB.

### 3.5 Exposición Pública (Frontend)
- **AWS Amplify:** Hosting y CI/CD conectado a Git para el frontend (React / Next.js).
- **Flujo público:** `Usuarios -> Amplify -> ALB (HTTPS/443 + CORS) -> FastAPI (ECS Fargate)`.
- **Alcance v1:** Sin Amazon Cognito en esta primera versión.

### 3.6 Plano de Administración y Observabilidad (Privado)
- **CloudWatch Logs & Alarms -> Amazon SNS:** Alertas automáticas por correo ante fallos de ejecución, *drift* o no mejora de métricas.
- **Amazon EC2 (instancia pequeña):** Aloja **Grafana OSS** (self-hosted, gratuito) de forma aislada respecto al *stack* de inferencia.
- **Acceso administrativo:** Exclusivamente mediante **AWS Systems Manager (SSM Session Manager)** con *port forwarding* desde la CLI local (**sin puerto 22 abierto, sin IP pública, sin ALB público**).
- **Fuentes de datos en Grafana:**
  - **CloudWatch:** Métricas de infraestructura, logs y salud de tareas.
  - **Amazon Athena:** Consultas SQL sobre los reportes generados por Evidently en `s3://cenace-mtr-ml/monitoring/`.

---

## 4. Estructura de Almacenamiento en S3 (`cenace-mtr-ml`)
| Prefijo | Contenido | Productor | Consumidor |
|---|---|---|---|
| `raw/` | Respuestas crudas de CENACE y APIs de clima | Lambda (Ingesta) | Pipeline de features / Training |
| `features/` | Datasets procesados (`hourly_direct`) | Lambda / Pipeline | Training Task / Monitoring Task |
| `artifacts/` | 24 modelos serializados + metadatos/selector | Training Task / MLflow | Serving Service (FastAPI) |
| `monitoring/` | Reportes de *data drift* (Evidently) | Monitoring Task | Athena -> Grafana OSS |

---

## 5. Requisitos No Funcionales y Restricciones
1. **Seguridad:** Cero puertos SSH (22) expuestos; credenciales y *tokens* únicamente en **Secrets Manager / Parameter Store**R