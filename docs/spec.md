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

## 3. Arquitectura de Infraestructura (AWS v5 — Sin NAT Gateway)

### 3.1 Entorno Local y CI/CD
- **Desarrollo local:** Linux Mint, gestión de dependencias con `uv` (`pyproject.toml`), pruebas unitarias con `pytest`, despliegue de infraestructura con **AWS CDK** e inicio de sesión vía **IAM Identity Center (SSO / `AWS_PROFILE`)**.
- **CI/CD:** **GitHub Actions** con autenticación **OIDC** (sin llaves estáticas) para *build & push* de imágenes Docker hacia **Amazon ECR**.
- **Organización CDK:** Stacks independientes `core/state` (S3, IAM, Lambda/EventBridge), `private network/compute` y `public-demo` (ALB + Serving), que permiten destruir el demo sin afectar datos ni otros stacks.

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

### 3.4 Cómputo Privado (ECS Fargate + EC2 On-Demand)
- **ECS Fargate (CPU multinúcleo):**
  - **`Training Task`:** Entrena y compara los 24 horizontes directos (ElasticNet vs. XGBoost), registra experimentos en MLflow y guarda artefactos en `artifacts/`.
  - **`Monitoring Task`:** Ejecuta **Evidently** para evaluar *data drift* y degradación de métricas. Si se cumplen criterios, dispara reentrenamiento con *cooldown* o envía alerta a SNS.
  - **`Serving Service`:** API en **FastAPI** que carga los 24 modelos desde `s3://cenace-mtr-ml/artifacts/` y expone endpoints JSON detrás del ALB.
- **`MLflow Server` (EC2 privada on-demand):** Instancia **EC2 pequeña** en subred privada, sin IP pública, bajo demanda, con volumen **EBS de 10–20 GB**. Usa **SQLite** como *backend store* sobre el volumen EBS (escritor único, *rollback journal*) y mantiene los artefactos en `s3://cenace-mtr-ml/artifacts/`; respaldo mediante *snapshots* de EBS. No forma parte de ECS Fargate.

### 3.5 Exposición Pública (Frontend)
- **AWS Amplify:** Hosting y CI/CD conectado a Git para el frontend (React / Next.js).
- **Flujo público:** `Usuarios -> Amplify -> ALB (HTTPS/443 + CORS) -> FastAPI (ECS Fargate)`.
- **Solo para demos:** El **ALB + `Serving Service`** se despliegan únicamente durante demos y se destruyen al terminar. Al recrear el ALB cambia su DNS, por lo que Amplify debe actualizar la variable de entorno con la URL de la API o usarse un dominio estable (p. ej., Route53 alias).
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
1. **Seguridad:** Cero puertos SSH (22) expuestos; credenciales y *tokens* únicamente en **Secrets Manager / Parameter Store**; OIDC en GitHub Actions.
2. **Control de costos:** Prohibido añadir NAT Gateway; el *stack* público de demo (ALB + Serving) se destruye fuera de demos (el ALB no tiene estado "apagado" y factura por hora; su cambio de DNS se maneja en Amplify o con dominio estable). El `MLflow Server` usa una EC2 on-demand. Como los VPC Interface Endpoints facturan por hora mientras existen, destruir el stack de red/cómputo privado (junto con sus endpoints) permite un costo casi nulo en reposo; el **S3 Gateway Endpoint** es gratuito.
3. **Calidad de código:** Cobertura con `pytest` para transformaciones de features, contratos de la API y lógica de selección/entrenamiento de modelos.
4. **Portabilidad local:** Todo el desarrollo, *testing* y *linting* debe ejecutarse en CPU mediante `uv run` (sin requerir GPU/CUDA).