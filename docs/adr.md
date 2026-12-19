# adr.md — Registro de Decisiones de Arquitectura (cenace-mtr-ml)

Este documento consolida las decisiones arquitectónicas vigentes del proyecto **`cenace-mtr-ml`**, alineadas con el diagrama **`cenace-mtr-ml-architecture-v5.xml`**, `AGENTS.md`, `spec.md` y `architecture.md`.

---

## Índice de Decisiones

| ID | Título | Estado | Fecha |
|---|---|---|---|
| ADR-001 | Enfoque directo de 24 modelos frente a esquema autorregresivo | Aceptado | 2026-12-19 |
| ADR-002 | Topología AWS sin NAT Gateway (Lambda fuera de VPC + VPC Endpoints) | Aceptado | 2026-12-19 |
| ADR-003 | Frontend en AWS Amplify con CI/CD desde Git (sin Cognito en v1) | Aceptado | 2026-12-19 |
| ADR-004 | Plano de administración con Grafana OSS en EC2 privada vía SSM | Aceptado | 2026-12-19 |

---

## ADR-001: Enfoque directo de 24 modelos frente a esquema autorregresivo
* **Estado:** Aceptado (2026-12-19)
* **Contexto:** Se requiere generar pronósticos horarios a 24 pasos ($t+1 \dots t+24$) para precios/consumo eléctrico con datos de CENACE y clima. En un esquema autorregresivo, el error cometido en $t+1$ se propaga y degrada los 23 pasos restantes.
* **Decisión:** Implementar un enfoque **directo (*Direct Multi-Step Forecasting*)** entrenando y sirviendo **24 modelos independientes** (uno por hora del horizonte), comparando **ElasticNet** (baseline) frente a **XGBoost** mediante **SMAPE** y la prueba estadística de **Diebold-Mariano**.
* **Alternativas consideradas:**
  * *Enfoque autorregresivo / recursivo (p. ej., SARIMAX o un solo modelo iterado):* Descartado por propagación de errores en horizontes largos y menor flexibilidad para horas pico vs. horas valle.
* **Consecuencias:**
  * *Ventajas:* Detiene la acumulación de error, permite especializar hiperparámetros por hora y habilita inferencia paralela en FastAPI (`Serving Service`).
  * *Trade-offs:* Mayor cantidad de artefactos que gestionar, versionar y monitorear en `s3://cenace-mtr-ml/artifacts/` y en MLflow.

---

## ADR-002: Topología AWS sin NAT Gateway (Lambda fuera de VPC + VPC Endpoints)
* **Estado:** Aceptado (2026-12-19)
* **Contexto:** Las tareas de ECS Fargate (`Training Task`, `Monitoring Task`, `MLflow Server` y `Serving Service`) deben vivir en subredes privadas, pero la ingesta diaria necesita salir a internet hacia las APIs de CENACE y clima. Un NAT Gateway genera un costo fijo mensual innecesario para un proyecto de portafolio.
* **Decisión:** Desplegar la **`Ingestion Function` (AWS Lambda)** **fuera de la VPC** para obtener salida HTTPS directa hacia internet, y mantener el cómputo de ECS Fargate en subred privada utilizando únicamente **S3 Gateway Endpoint** e **Interface Endpoints (PrivateLink)** para **ECR** (`ecr.api`, `ecr.dkr`) y **Secrets Manager / Parameter Store**.
* **Alternativas consideradas:**
  * *Lambda o ECS saliendo por NAT Gateway:* Descartado por costo fijo mensual y complejidad operativa innecesaria.
* **Consecuencias:**
  * *Ventajas:* Reduce significativamente el costo mensual en AWS y mantiene privadas las cargas de entrenamiento, MLflow e inferencia.
  * *Trade-offs:* Requiere configurar correctamente los VPC Endpoints de ECR y Secrets Manager para que Fargate pueda descargar imágenes y credenciales sin salida a internet.

---

## ADR-003: Frontend en AWS Amplify con CI/CD desde Git (sin Cognito en v1)
* **Estado:** Aceptado (2026-12-19)
* **Contexto:** Se necesita exponer una interfaz web (React / Next.js) para mostrar los pronósticos de 24 horas y consumir la API de FastAPI detrás del **Application Load Balancer (ALB)**, buscando simplicidad operativa y bajo costo.
* **Decisión:** Utilizar **AWS Amplify** como plataforma de hosting y CI/CD conectado a Git, consumiendo el ALB por HTTPS/443 con CORS. Se omite **Amazon Cognito** en la versión 1 (`v1`).
* **Alternativas consideradas:**
  * *S3 + CloudFront manual o hosting estático con HTML/CSS puro:* Descartado porque Amplify automatiza la entrega continua desde Git y entra en la capa gratuita sin administración manual adicional.
  * *Integración de Cognito desde v1:* Pospuesto para evitar complejidad extra en la primera versión pública del portafolio.
* **Consecuencias:**
  * *Ventajas:* Despliegues automáticos desde Git, menor carga operativa y exposición limpia de la arquitectura.
  * *Trade-offs:* No existe control de acceso por usuario final en el frontend durante la v1 (el acceso público es abierto).

---

## ADR-004: Plano de administración con Grafana OSS en EC2 privada vía SSM
* **Estado:** Aceptado (2026-12-19)
* **Contexto:** Se requiere observabilidad interna (métricas, logs, salud y reportes de *data drift* generados por **Evidently** en `s3://cenace-mtr-ml/monitoring/`) sin exponer paneles administrativos a usuarios finales ni pagar un segundo balanceador de carga.
* **Decisión:** Alojar **Grafana OSS** (gratuito, *self-hosted*) en una instancia pequeña de **Amazon EC2** dentro del plano de administración privado, sin IP pública, sin ALB público y sin puerto SSH (`22`) abierto. El acceso se realiza exclusivamente mediante **AWS Systems Manager (SSM Session Manager)** con *port forwarding* desde la CLI local. Grafana consulta **CloudWatch** y **Amazon Athena** (SQL sobre S3).
* **Alternativas consideradas:**
  * *Grafana en Fargate detrás del ALB público:* Descartado para no mezclar tráfico público con observabilidad interna ni depender del *stack* de inferencia cuando se apague para ahorrar costos.
  * *Acceso por SSH (puerto 22) o bastion host:* Descartado por seguridad.
* **Consecuencias:**
  * *Ventajas:* Costo de licencia $0 (Grafana OSS), aislamiento total respecto al *stack* de inferencia y superficie de ataque mínima al no exponer puertos ni IPs públicas.
  * *Trade-offs:* Requiere abrir el túnel SSM desde la CLI local cada vez que se quiera consultar el panel y gestionar los permisos IAM de la instancia EC2 hacia CloudWatch y Athena.