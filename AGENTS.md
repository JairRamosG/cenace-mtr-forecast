# AGENTS.md — cenace-mtr-ml

## 1. Propósito del Proyecto
`cenace-mtr-ml` es un sistema MLOps de producción para el pronóstico horario de precios y consumo eléctrico en México usando datos de **CENACE** y APIs meteorológicas (**NASA / Clima**).

- **Estrategia de modelado:** Enfoque **directo de 24 horizontes** (`24` modelos independientes para $t+1 \dots t+24$) para evitar la propagación de errores del enfoque autorregresivo y habilitar inferencia paralela.
- **Modelos:** Baseline con **ElasticNet** frente a **XGBoost** especializados por hora, evaluados con **SMAPE**, pruebas **Diebold-Mariano** y detección de *data drift* con **Evidently**, mostrando el monitoreo del sistema en **Grafana**.

---

## 2. Arquitectura Final en AWS (v5 — Sin NAT Gateway)
Cualquier cambio en infraestructura (AWS CDK / Terraform / scripts) debe respetar estrictamente esta topología:

### Entorno Local & CI/CD
- **Local:** Linux Mint (ASUS sin GPU dedicada). Gestión de entorno Python con `uv` (`pyproject.toml`). Autenticación mediante **IAM Identity Center (SSO / `AWS_PROFILE`)**.
- **CI/CD:** **GitHub Actions** con **OIDC** para *build & push* de imágenes Docker hacia **Amazon ECR**.

### Exposición Pública (Frontend)
- **AWS Amplify:** Hosting y CI/CD continuo conectado a Git para el frontend (React / Next.js).
- **Tráfico API:** `Usuarios -> Amplify -> Application Load Balancer (ALB, HTTPS/443 + CORS, Subred Pública) -> Serving Service (ECS Fargate)`.
- **Solo para demos:** El ALB y el `Serving Service` se despliegan únicamente durante demos; el resto del tiempo el *stack* público permanece destruido/apagado.
- **Sin Cognito en v1:** No agregar flujos de autenticación de usuario final a menos que se solicite explícitamente.

### Ingesta (Fuera de la VPC)
- **EventBridge:** Disparador cron para ingesta diaria y evaluación de *drift*.
- **AWS Lambda (`Ingestion Function`):** Desplegada **fuera de la VPC** para tener egreso HTTPS directo hacia CENACE y APIs de clima sin pagar **NAT Gateway**. Escribe en S3 (`raw/` y `features/`) y dispara el entrenamiento cuando `features/` está listo.

### Cómputo Privado (Subred Privada en VPC)
- **ECS Fargate (CPU multinúcleo):**
  - `Training Task`: Entrena y compara los 24 horizontes directos (ElasticNet vs. XGBoost).
  - `Monitoring Task`: Ejecuta análisis de *data drift* con **Evidently**; puede disparar *retrain* (con *cooldown*) o enviar alertas a SNS si no mejora métricas / hay drift.
  - `Serving Service`: API en FastAPI que sirve los 24 modelos cargados desde `artifacts/`.
- **`MLflow Server` (EC2 privada on-demand + EBS):** Instancia **EC2 pequeña** en subred privada, sin IP pública, bajo demanda, con un volumen **EBS de 10–20 GB**. Usa **SQLite** como *backend store* sobre el volumen EBS (escritor único, *rollback journal*) y mantiene los artefactos en S3 (`artifacts/`); respaldos mediante *snapshots* de EBS. No forma parte de ECS Fargate.
- **VPC Endpoints (Obligatorio en lugar de NAT):**
  - **S3 Gateway Endpoint** para lectura/escritura hacia `cenace-mtr-ml` (sin costo).
  - **VPC Interface Endpoints (PrivateLink)** para **Amazon ECR** (`ecr.api` + `ecr.dkr`), **Secrets Manager / Parameter Store** y servicios internos como SSM, logs, monitoring, Athena y SNS.

### Modo Demo y Control de Costos
- **Stack público solo para demos:** ALB + `Serving Service` (consumidos por AWS Amplify) se despliegan únicamente durante demos y se destruyen al terminar.
- **ALB sin estado "apagado":** Factura por hora mientras existe; para dejar de pagar hay que destruirlo y recrearlo (`cdk destroy` / `cdk deploy`). Al recrearse cambia su DNS, por lo que Amplify debe actualizar la URL de la API o usarse un dominio estable (p. ej., Route53 alias).
- **Interface Endpoints con costo horario:** SSM, logs, monitoring, Athena, SNS, Secrets Manager y ECR facturan por hora mientras existen aunque no haya tareas. Para costo casi nulo en reposo, el stack de red/cómputo privado (incluidos sus endpoints) también debe poder destruirse; el **core/estado** siempre activo (S3, Lambda de ingesta, EventBridge/IAM) puede permanecer.
- **Stacks CDK independientes:** `core/state` (S3, IAM, Lambda/EventBridge), `private network/compute` y `public-demo` (ALB + Serving), para destruir el demo sin afectar datos ni otros stacks.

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
   - Documentar decisiones arquitectónicas importantes en `docs/adr.md` y actualizar `architecture.md` si cambia algún componente o ruta de S3.
4. **Seguridad:**
   - No *hardcodear* credenciales, tokens de API (CENACE/clima) ni IDs de cuenta; usar **Secrets Manager / Parameter Store** y variables de entorno.

## 4. Ejecución de pruebas por el usuario (obligatorio)
- Nunca ejecutes `pytest` ni `uv run pytest` (ni equivalentes) por tu cuenta, ni directamente ni desde subagentes.
- Cuando se requerirá validar cambios, indícame el comando exacto a ejecutar y espera a que yo lo ejecute y te comparta el resultado.
- No declares pruebas como pasadas sin evidencia de mi ejecución.
