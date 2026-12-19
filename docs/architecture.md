# architecture.md — Arquitectura de Infraestructura: cenace-mtr-ml 

## 1. Visión General y Diagrama de Referencia
Este documento describe la arquitectura MLOps de **`cenace-mtr-ml`** en AWS (versión **v5**). Prioriza bajo costo operativo (sin NAT Gateway), aislamiento entre tráfico público y administración interna, y trazabilidad de experimentos y *drift*.

- **Diagrama fuente:** `cenace-mtr-ml-architecture-v5.xml` (abrir en draw.io; si se agrega una exportación `.png` o `.svg` en el repo, enlazarla aquí).
- **Recorrido resumido:**
  1. **Ingesta:** EventBridge dispara la función Lambda fuera de la VPC hacia CENACE y APIs de clima, escribiendo en S3 (`raw/` y `features/`) y activando el entrenamiento.
  2. **Entrenamiento y seguimiento:** ECS Fargate entrena 24 modelos directos (ElasticNet vs. XGBoost) y registra en MLflow (EC2 privada on-demand con SQLite sobre EBS) con artefactos en S3.
  3. **Serving público:** Usuarios consultan el frontend en AWS Amplify → ALB (HTTPS/443 + CORS) → FastAPI en ECS Fargate cargando `artifacts/`.
  4. **Monitoreo y administración:** Monitoring Task (Evidently) publica en `monitoring/` y dispara alertas vía CloudWatch/SNS; el administrador accede por túnel SSM a Grafana OSS en EC2 (consultando CloudWatch y Athena).

## 2. Componentes por Capa

| Capa | Componente | Rol y Notas Clave |
|---|---|---|
| Local y CI/CD | Entorno local, IAM Identity Center, GitHub Actions (OIDC) | Linux Mint sin GPU, `uv`, `pytest`, SSO/`AWS_PROFILE`; *build & push* a ECR sin llaves estáticas. |
| Ingesta | EventBridge, Lambda (`Ingestion Function`) | Fuera de la VPC para egreso HTTPS directo sin NAT Gateway. |
| Red y seguridad | VPC, ALB, VPC Endpoints | Subred pública solo para ALB; S3 Gateway Endpoint; PrivateLink para ECR y Secrets Manager/Parameter Store. |
| Cómputo privado | ECS Fargate | `Training Task`, `Monitoring Task` y `Serving Service` (FastAPI, 24 modelos). |
| MLflow (seguimiento) | EC2 privada on-demand, EBS (10–20 GB) con SQLite, artefactos en S3 | Instancia pequeña sin IP pública con *backend store* SQLite sobre EBS (escritor único) y artefactos en `artifacts/`; respaldo por *snapshots* de EBS. Trade-off: no admite múltiples escritores concurrentes. |
| Frontend público | AWS Amplify | Hosting y CI/CD desde Git; sin Cognito en v1. |
| Almacenamiento | S3 (`cenace-mtr-ml`) | Prefijos `raw/`, `features/`, `artifacts/` y `monitoring/`. |
| Observabilidad y admin | CloudWatch, SNS, SSM, EC2 (Grafana OSS), Athena | Alertas por email; túnel SSM sin puerto 22 ni ALB público; SQL sobre `monitoring/`. |

## 3. Límites, Supuestos y Operación
- **Fuera de alcance en v1:** NAT Gateway, autenticación de usuarios finales (Cognito), acceso SSH (puerto 22) y balanceador público para Grafana.
- **Apagado bajo demanda:** El *stack* de inferencia y MLflow pueden detenerse para ahorrar costos sin afectar la disponibilidad del plano de administración ni los datos en S3. El **stack público de demo** (ALB + `Serving Service`) se destruye fuera de demos: el ALB no tiene estado "apagado" (factura por hora mientras existe) y al recrearlo cambia su DNS, lo que se maneja actualizando la URL en Amplify o usando un dominio estable. La **EC2 de MLflow** opera on-demand. Los **VPC Interface Endpoints** facturan por hora mientras existen aunque no haya tareas, por lo que destruir el stack de red/cómputo privado (con sus endpoints) habilita un costo casi nulo en reposo; el **S3 Gateway Endpoint** es gratuito.
- **Stacks CDK separados:** El despliegue se organiza en stacks independientes `core/state` (S3, IAM, Lambda/EventBridge), `private network/compute` y `public-demo` (ALB + Serving), de modo que el demo pueda destruirse sin afectar datos ni otros stacks.
- **Archivos relacionados:** Mantener sincronizados `AGENTS.md`, `spec.md` y `adr.md` ante cambios en rutas de S3, endpoints o *stacks* de CDK.

## 4. Decisiones Clave
- **24 modelos directos:** Evitan propagación de error en horizontes de 24 horas y permiten inferencia paralela.
- **Sin NAT Gateway:** Combina Lambda externa con Gateway/Interface Endpoints para reducir costo fijo.
- **MLflow en EC2 privada con EBS + SQLite:** Evita los riesgos de SQLite sobre red/NFS y el costo fijo de RDS; instancia on-demand con volumen EBS de 10–20 GB, *backend store* SQLite (escritor único) y artefactos en S3, con respaldos por *snapshots* de EBS.
- **Modo demo y stacks CDK separados:** El stack público (ALB + Serving) permanece destruido fuera de demos; los stacks `core/state`, `private network/compute` y `public-demo` se destruyen de forma independiente para un costo casi nulo en reposo.
- **Grafana OSS en EC2 vía SSM:** Costo de licencia $0 y aislamiento total del panel interno.
- **Amplify para el frontend:** Entrega continua desde Git sin gestionar S3 + CloudFront a mano.