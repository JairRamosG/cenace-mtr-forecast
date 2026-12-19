# backlog.md — Plan de Ejecución e Issues: cenace-mtr-ml

Este backlog organiza la implementación de **`cenace-mtr-ml`** en fases incrementales, siguiendo la arquitectura final **`v5`** (`cenace-mtr-ml-architecture-v5.xml` — sin NAT Gateway, 24 modelos directos, Amplify, y Grafana OSS en EC2 vía túnel SSM).

---

## Convenciones de Trabajo
- **Ramas y PRs:** Una rama `feat/<issue>-<nombre>` por issue, Pull Request mediante `gh`.
- **Calidad:** Cada issue de código debe pasar `uv run pytest` y linters antes de fusionarse.
- **Trazabilidad:** Actualizar `docs/adr.md`, `docs/architecture.md` o `docs/spec.md` solo si una decisión cambia respecto a `v5`.

---

## Fase 1: Base del Repositorio y Herramientas Locales

### ISSUE-01 — Bootstrap del repositorio y entorno `uv`
- **Objetivo:** Configurar la estructura del proyecto Python en CPU (Linux Mint) sin GPU.
- **Entregables:**
  - `pyproject.toml` con `uv` (dependencias: `pandas`, `numpy`, `scikit-learn`, `xgboost`, `evidently`, `mlflow`, `fastapi`, `uvicorn`, `boto3`, `pytest`).
  - Estructura de carpetas: `src/cenace_mtr/`, `tests/`, `infra/`, `docs/`, `scripts/`.
  - Configuración inicial de linters/formateadores y `Makefile` o scripts de verificación.
- **Criterio de aceptación:** `uv sync --locked` y `uv run pytest` ejecutan sin errores en entorno limpio.

### ISSUE-02 — Documentación base y contratos
- **Objetivo:** Versionar la documentación cerrada del proyecto en la raíz/carpeta `docs/`.
- **Entregables:**
  - `AGENTS.md`, `docs/spec.md`, `docs/architecture.md`, `docs/adr.md` y `docs/cenace-mtr-ml-architecture-v5.xml`.
  - `README.md` inicial con visión general del problema, arquitectura y guía rápida de entorno local.
- **Criterio de aceptación:** Todos los documentos referencian de forma consistente la arquitectura `v5` sin contradicciones.

---

## Fase 2: Datos, EDA y Modelado Directo (Local)

### ISSUE-03 — Clientes de ingesta (CENACE y API Clima / NASA)
- **Objetivo:** Construir conectores desacoplados para descargar datos horarios de precios/consumo y variables meteorológicas.
- **Entregables:**
  - Módulo `src/cenace_mtr/ingestion/` con manejo de reintentos, timeouts y lectura de credenciales desde variables de entorno (compatibles con Secrets Manager).
  - Esquema de salida normalizado para escritura en `raw/`.
  - Pruebas unitarias con *mocks* de respuestas HTTP en `tests/test_ingestion.py`.
- **Criterio de aceptación:** Descarga válida en local o mediante *fixtures*, con pruebas unitarias pasando en `pytest`.

### ISSUE-04 — Ingeniería de características (`hourly_direct`) y EDA
- **Objetivo:** Generar el dataset tabular sin fuga de datos (*data leakage*) para los 24 horizontes ($t+1 \dots t+24$).
- **Entregables:**
  - Notebook o script de EDA (estacionalidad, correlación de Spearman, Información Mutua, matriz de dispercion, graficos estacionales).
  - Pipeline de features (`lags`, variables calendario, clima exógeno, horizonte objetivo).
  - Escritura del dataset procesado en formato Parquet bajo la convención `features/hourly_direct/`.
- **Criterio de aceptación:** Pruebas en `pytest` verificando ausencia de *leakage* temporal y dimensiones consistentes por horizonte.

### ISSUE-05 — Entrenamiento y evaluación de los 24 modelos directos
- **Objetivo:** Entrenar y comparar **ElasticNet** (baseline) frente a **XGBoost** en validación temporal (*rolling / expanding window*).
- **Entregables:**
  - Módulo `src/cenace_mtr/training/` entrenando 24 modelos independientes ($h=1 \dots 24$).
  - Evaluación con **SMAPE** y prueba estadística de **Diebold-Mariano** frente al baseline.
  - Serialización de artefactos ganadores y selector de modelos bajo `artifacts/`.
- **Criterio de aceptación:** Ejecución reproducible de punta a punta en CPU generando los 24 artefactos y tabla comparativa de métricas.

### ISSUE-06 — Integración de tracking con MLflow
- **Objetivo:** Registrar hiperparámetros, métricas por horizonte, comparativas y artefactos en MLflow.
- **Entregables:**
  - Wrapper de tracking en `src/cenace_mtr/tracking.py` configurable vía URI: *backend store* SQLite local en desarrollo o SQLite sobre EBS en la EC2 privada de AWS, y *artifact store* en S3 (`artifacts/`).
- **Criterio de aceptación:** Una corrida de entrenamiento registra correctamente los 24 horizontes, sus métricas SMAPE y el artefacto final.

---

## Fase 3: API de Inferencia y Monitoreo de Drift (Local / Docker)

### ISSUE-07 — Servicio de inferencia con FastAPI (`Serving Service`)
- **Objetivo:** Exponer un backend HTTP que cargue los 24 modelos desde `artifacts/` y responda pronósticos en JSON.
- **Entregables:**
  - Endpoints `/health` y `/predict` (con validación estricta mediante Pydantic).
  - Configuración de CORS preparada para el dominio de **AWS Amplify**.
  - Pruebas de integración en `tests/test_api.py`.
- **Criterio de aceptación:** Respuesta JSON válida con los 24 horizontes y pruebas de contrato pasando.

### ISSUE-08 — Detección de *Data Drift* con Evidently (`Monitoring Task`)
- **Objetivo:** Evaluar periódicamente la distribución de datos entrantes y degradación de desempeño.
- **Entregables:**
  - Script `src/cenace_mtr/monitoring/drift.py` generando reportes estructurados en `monitoring/`.
  - Lógica de decisión para disparar *retrain* (respetando *cooldown*) o emitir alerta.
- **Criterio de aceptación:** Reporte generado correctamente con datos de prueba y pruebas unitarias sobre las reglas de umbral/*cooldown*.

### ISSUE-09 — Contenerización Docker modular
- **Objetivo:** Empaquetar los componentes para ejecución en ECS Fargate y en la EC2 privada de MLflow (CPU).
- **Entregables:**
  - Dockerfiles optimizados (o *multi-stage*) para `training`, `monitoring`, `mlflow` y `serving`.
  - Pruebas locales levantando `serving` y `mlflow` con Docker Compose.
- **Criterio de aceptación:** Imágenes construyen limpiamente y pasan *healthchecks* locales.

---

## Fase 4: Infraestructura como Código en AWS (CDK — v5 Sin NAT Gateway)

### ISSUE-10 — Stack Base: VPC, VPC Endpoints, S3 y Secrets
- **Objetivo:** Crear la red privada sin NAT Gateway y el almacenamiento central.
- **Entregables:**
  - VPC con subred pública (ALB) y subredes privadas (Fargate / Admin).
  - **S3 Gateway Endpoint** y bucket `cenace-mtr-ml` (`raw/`, `features/`, `artifacts/`, `monitoring/`).
  - **Interface Endpoints (PrivateLink):** `ecr.api`, `ecr.dkr` y **Secrets Manager / Parameter Store**.
  - CDK organizado en stacks independientes: `core/state` (S3, IAM, Lambda/EventBridge), `private network/compute` y `public-demo` (ALB + Serving), de modo que el stack público de demo pueda destruirse de forma independiente.
- **Criterio de aceptación:** `cdk synth` y `cdk diff` limpios sin ningún NAT Gateway ni IPs públicas en subredes privadas.

### ISSUE-11 — Stack de Ingesta (Lambda fuera de VPC + EventBridge)
- **Objetivo:** Automatizar la ingesta diaria con salida directa a internet sin NAT Gateway.
- **Entregables:**
  - `Ingestion Function` (Lambda fuera de VPC) con permisos mínimos IAM hacia S3 y Secrets Manager.
  - Reglas de **EventBridge** para cron de ingesta y cron de monitoreo de *drift*.
- **Criterio de aceptación:** Invocación manual/programada escribe datos reales en `s3://cenace-mtr-ml/raw/` y `features/`.

### ISSUE-12 — Stack de Cómputo Privado (ECR + ECS Fargate + EC2 MLflow)
- **Objetivo:** Desplegar repositorios ECR y definiciones de tareas/servicios en Fargate, además del host EC2 de MLflow.
- **Entregables:**
  - Repositorios ECR para `training`, `monitoring` y `serving` (imagen opcional de `mlflow` si se containeriza).
  - ECS Fargate con `Training Task`, `Monitoring Task` (on-demand/cron) y `Serving Service` detrás del **ALB público (HTTPS/443 + CORS)**.
  - `MLflow Server` en una **EC2 pequeña privada on-demand** (sin IP pública) con volumen **EBS de 10–20 GB**, **SQLite** como *backend store* (escritor único), artefactos en S3 (`artifacts/`) y respaldos por *snapshots* de EBS.
- **Criterio de aceptación:** `Serving Service` responde `/health` y `/predict` a través del ALB y las tareas descargan imágenes usando los VPC Endpoints; MLflow conserva el historial de corridas tras detener/iniciar la EC2 y los artefactos permanecen en S3.

### ISSUE-13 — Stack de Observabilidad y Alertas (CloudWatch + SNS)
- **Objetivo:** Centralizar logs, alarmas y notificaciones por correo.
- **Entregables:**
  - Grupos de logs de CloudWatch por servicio/tarea y alarmas de fallo/latencia.
  - Tópico **Amazon SNS** con suscripción de correo para alertas de error o *drift* severo.
- **Criterio de aceptación:** Prueba de alarma simulada entrega correo electrónico vía SNS.

### ISSUE-14 — Plano de Administración Privado (EC2 Grafana OSS + SSM + Athena)
- **Objetivo:** Desplegar el panel interno de observabilidad a nivel profesional sin puerto 22 ni ALB público.
- **Entregables:**
  - Instancia EC2 pequeña con **Grafana OSS** (self-hosted) y rol IAM con permisos mínimos hacia **CloudWatch** y **Athena / S3 (`monitoring/`)**.
  - Acceso exclusivo mediante **AWS Systems Manager (SSM Session Manager)** y script local `scripts/ssm-grafana.sh` para *port forwarding*.
  - Configuración de tablas en **Amazon Athena** sobre `s3://cenace-mtr-ml/monitoring/`.
- **Criterio de aceptación:** Acceso exitoso al panel de Grafana en `localhost` a través del túnel SSM visualizando métricas de CloudWatch y datos de Evidently vía Athena.

---

## Fase 5: CI/CD y Frontend Público

### ISSUE-15 — Pipeline CI/CD con GitHub Actions y OIDC
- **Objetivo:** Automatizar pruebas y publicación de imágenes Docker hacia ECR sin llaves estáticas.
- **Entregables:**
  - Stack o rol IAM con proveedor **OIDC** de GitHub.
  - Workflow `.github/workflows/ci.yml` (tests con `pytest` y linters en Pull Requests) y workflow de *build & push* (al integrar en `main`) con tag SHA inmutable hacia ECR.
- **Criterio de aceptación:** Pull Requests ejecutan pruebas y linters; push/merge a `main` construye y sube las imágenes a ECR usando autenticación OIDC.

### ISSUE-16 — Frontend en React/Next.js y despliegue en AWS Amplify
- **Objetivo:** Publicar la interfaz web conectada al ALB del `Serving Service`.
- **Entregables:**
  - Dashboard público con visualización de pronósticos a 24 horas y métricas del modelo.
  - Conexión de repositorio Git con **AWS Amplify** (CI/CD continuo, HTTPS y variables de entorno hacia el ALB).
  - Manejo del cambio de DNS del ALB al recrear el stack público de demo: actualizar la variable de entorno de la URL de la API en Amplify o usar un dominio estable (Route53 alias).
- **Criterio de aceptación:** Interfaz pública accesible por HTTPS mostrando predicciones reales del backend sin Cognito (`v1`), con la URL del ALB actualizada o estable tras recrear el demo.

---

## Fase 6: Cierre, Validación de Costos y Portafolio

### ISSUE-17 — Pruebas *end-to-end*, limpieza y control de costos
- **Objetivo:** Validar el flujo completo de producción y confirmar que el gasto se mantiene acotado.
- **Entregables:**
  - Prueba completa: `Ingesta -> S3 -> Training -> MLflow -> Serving -> Amplify -> Drift -> Grafana (SSM)`.
  - Procedimiento documentado para desplegar el stack público de demo (ALB + Serving) solo durante demos y destruirlo al terminar; detener la EC2 de MLflow y destruir el stack privado/endpoints cuando no se use, considerando que los Interface Endpoints facturan por hora mientras existen.
- **Criterio de aceptación:** Flujo E2E exitoso y costo en reposo verificado en AWS Billing / Cost Explorer con el stack público de demo destruido.

### ISSUE-18 — Narrativa técnica para Portafolio y LinkedIn
- **Objetivo:** Preparar la presentación profesional del proyecto.
- **Entregables:**
  - `README.md` final con capturas del dashboard público, Grafana vía SSM, métricas ElasticNet vs. XGBoost (SMAPE / Diebold-Mariano) y diagrama exportado.
  - Borrador de publicación para LinkedIn destacando las decisiones de arquitectura (`v5`, sin NAT Gateway, 24 modelos directos, SSM).
- **Criterio de aceptación:** Repositorio público listo para revisión técnica en entrevistas.