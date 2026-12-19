# architecture.md — Arquitectura de Infraestructura: cenace-mtr-ml 

## 1. Visión General y Diagrama de Referencia
Este documento describe la arquitectura MLOps de **`cenace-mtr-ml`** en AWS (versión **v4**). Prioriza bajo costo operativo (sin NAT Gateway), aislamiento entre tráfico público y administración interna, y trazabilidad de experimentos y *drift*.

- **Diagrama fuente:** `cenace-mtr-ml-architecture-v5.xml` (abrir en draw.io; si se agrega una exportación `.png` o `.svg` en el repo, enlazarla aquí)[cite: 3].
- **Recorrido resumido:**
  1. **Ingesta:** EventBridge dispara la función Lambda fuera de la VPC hacia CENACE y APIs de clima, escribiendo en S3 (`raw/` y `features/`) y activando el entrenamiento[cite: 3].
  2. **Entrenamiento y seguimiento:** ECS Fargate entrena 24 modelos directos (ElasticNet vs. XGBoost) y registra en MLflow con artefactos en S3[cite: 3].
  3. **Serving público:** Usuarios consultan el frontend en AWS Amplify → ALB (HTTPS/443 + CORS) → FastAPI en ECS Fargate cargando `artifacts/`[cite: 3].
  4. **Monitoreo y administración:** Monitoring Task (Evidently) publica en `monitoring/` y dispara alertas vía CloudWatch/SNS; el administrador accede por túnel SSM a Grafana OSS en EC2 (consultando CloudWatch y Athena)[cite: 3].

## 2. Componentes por Capa

| Capa | Componente | Rol y Notas Clave |
|---|---|---|
| Local y CI/CD | Entorno local, IAM Identity Center, GitHub Actions (OIDC) | Linux Mint sin GPU, `uv`, `pytest`, SSO/`AWS_PROFILE`; *build & push* a ECR sin llaves estáticas[cite: 3]. |
| Ingesta | EventBridge, Lambda (`Ingestion Function`) | Fuera de la VPC para egreso HTTPS directo sin NAT Gateway[cite: 3]. |
| Red y seguridad | VPC, ALB, VPC Endpoints | Subred pública solo para ALB; S3 Gateway Endpoint; PrivateLink para ECR y Secrets Manager/Parameter Store[cite: 3]. |
| Cómputo privado | ECS Fargate, MLflow Server | `Training Task`, `Monitoring Task`, `MLflow Server` (bajo demanda) y `Serving Service` (FastAPI, 24 modelos)[cite: 3]. |
| Frontend público | AWS Amplify | Hosting y CI/CD desde Git; sin Cognito en v1[cite: 3]. |
| Almacenamiento | S3 (`cenace-mtr-ml`) | Prefijos `raw/`, `features/`, `artifacts/` y `monitoring/`[cite: 3]. |
| Observabilidad y admin | CloudWatch, SNS, SSM, EC2 (Grafana OSS), Athena | Alertas por email; túnel SSM sin puerto 22 ni ALB público; SQL sobre `monitoring/`[cite: 3]. |

## 3. Límites, Supuestos y Operación
- **Fuera de alcance en v1:** NAT Gateway, autenticación de usuarios finales (Cognito), acceso SSH (puerto 22) y balanceador público para Grafana[cite: 3].
- **Apagado bajo demanda:** El *stack* de inferencia y MLflow pueden detenerse para ahorrar costos sin afectar la disponibilidad del plano de administración ni los datos en S3[cite: 3].
- **Archivos relacionados:** Mantener sincronizados `AGENTS.md`, `spec.md` y `adr.md` ante cambios en rutas de S3, endpoints o *stacks* de CDK[cite: 3].

## 4. Decisiones Clave
- **24 modelos directos:** Evitan propagación de error en horizontes de 24 horas y permiten inferencia paralela.
- **Sin NAT Gateway:** Combina Lambda externa con Gateway/Interface Endpoints para reducir costo fijo.
- **Grafana OSS en EC2 vía SSM:** Costo de licencia $0 y aislamiento total del panel interno[cite: 3].
- **Amplify para el frontend:** Entrega continua desde Git sin gestionar S3 + CloudFront a mano[cite: 3].