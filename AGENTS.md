# AGENTS.md — cenace-mtr-ml

## 1. Propósito del Proyecto
`cenace-mtr-ml` es un sistema MLOps de producción para el pronóstico horario de precios y consumo eléctrico en México usando datos de **CENACE** y APIs meteorológicas (**NASA / Clima**).

- **Estrategia de modelado:** Enfoque **directo de 24 horizontes** (`24` modelos independientes para $t+1 \dots t+24$) para evitar la propagación de errores del enfoque autorregresivo y habilitar inferencia paralela.
- **Modelos:** Baseline con **ElasticNet** frente a **XGBoost** especializados por hora, evaluados con **SMAPE**, pruebas **Diebold-Mariano** y detección de *data drift* con **Evidently**, mostrando el monitoreo del sistema en **G**.

---

## 2. Arquitectura Final en AWS (v4 — Sin NAT Gateway)
Cualquier cambio en infraestructura (AWS CDK / Terraform / scripts) debe respetar estrictamente esta topología:

### Entorno Local & CI/CD
- **Local:** Linux Mint (ASUS sin GPU dedicada). Gestión de entorno Python con `uv` (`pyproject.toml`). Autenticación mediante **IAM Identity Center (SSO / `AWS_PROFILE`)**.
- **CI/CD:** **GitHub Actions** con **OIDC** para *build & push* de imágenes Docker hacia **Amazon ECR**.

### Exposición Pública (Frontend)
- **AWS Amplify:** Hosting y CI/CD continuo conectado a Git para el frontend (React / Next.js).
- **Tráfico API:** `Usuarios -> Amplify -> Application Load Balancer (ALB, HTTPS/443 + CORS, Subred Pública) -> Serving Service (ECS Fargate)`.
- **Sin Cognito en v1:** No agregar flujos de autenticación de usuario final a menos que se solicite explícitamente.

### Ingesta (Fuera de la VPC)
- **EventBridge:** Disparador cron para ingesta diaria y evaluación de *drift*.
- **AWS Lambda (`Ingestion Function`):** Desplegada **fuera de la VPC** para tener egreso HTTPS directo hacia CENACE y APIs de clima sin pagar **NAT Gateway**. Escribe en S3 (`raw/` y `features/`) y dispara el entrenamiento cuando `features/` está listo.

### Cómputo Privado (Subred Privada en VPC)
- **ECS Fargate (CPU multinúcleo):**
  - `Training Task`: Entrena y compara los 24 horizontes directos (ElasticNet vs. XGBoost).
  - `Monitoring Task`: Ejecuta análisis de *data drift* con **Evidently**; puede disparar *retrain* (con *cooldown*) o enviar alertas a SNS si no mejora métricas / hay drift.
  - `MLflow Server`: Privado, bajo demanda, con artefactos persistidos en S3.
  - `Serving Service`: API en FastAPI que sirve los 24 modelos cargados desde `artifacts/`.
- **VPC Endpoints (Obligatorio en lugar de NAT):**
  - **S3 Gateway Endpoint** para lectura/escritura hacia `cenace-mtr-ml`.
  - **VPC Interface Endpoints (PrivateLink)** para **Amazon ECR** (`ecr.api` + `ecr.dkr`) y **Secrets Manager / Parameter Store**.

### Almacenamiento, Alertas y Plano de Administración
- **Amazon S3 (`cenace-mtr-ml`):**
  - `raw/` — Datos crudos de CENACE y clima.
  - `features/` — Conjuntos de datos procesados (`hourly_direct`).
  - `artifacts/` — 24 modelos entrenados + selector.
  - `monitoring/` — Reportes de Evidently (HTML/JSON/Parquet).
- **Observabilidad y Alertas:** **CloudWatch Logs & Alarms** -> **Amazon SNS** (alertas por correo).
- **Plano de Administración Privado (Sin ALB público ni puerto 22):**
  - **Amazon EC2 (instancia pequeña)** alojando **Grafana** (self-hosted).
  - **Acceso exclusivo vía AWS Systems Manager (SSM Session Manager)** con *port forwarding* desde la CLI local.
  - **Fuentes de datos de Grafana:** **CloudWatch** (métricas/logs/salud) y **Amazon Athena** (consultas SQL sobre `monitoring/` de Evidently en S3).

---

## 3. Reglas de Desarrollo para Agentes
1. **Entorno y Pruebas:**
   - Usar `uv run` para ejecutar scripts, linters y pruebas. No usar `pip` directamente ni asumir CUDA/GPU.
   - Todo cambio en lógica de features, modelado o API debe incluir pruebas unitarias con `pytest`.
2. **Restricciones de Infraestructura y Costos:**
   - **Nunca** introducir un NAT Gateway, IPs públicas en el plano de administración, ni reglas SSH abiertas al puerto `22`.
   - Mantener desacoplados los *stacks* de ingesta/entrenamiento, inferencia y administración (Grafana en EC2).
3. **Flujo Git y Documentación:**
   - Trabajar en ramas de *feature* y abrir Pull Requests usando `gh` si se solicita.
   - Documentar decisiones arquitectónicas importantes en `docs/adr/` y actualizar `architecture.md` si cambia algún componente o ruta de S3.
4. **Seguridad:**
   - No *hardcodear* credenciales, tokens de API (CENACE/clima) ni IDs de cuenta; usar **Secrets Manager / Parameter Store** y variables de entorno.