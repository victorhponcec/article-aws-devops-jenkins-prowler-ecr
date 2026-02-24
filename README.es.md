# Proyecto: AUDITORÍA DE SEGURIDAD AUTOMATIZADA DE ENTORNOS CLOUD AWS/AZURE/GCP USANDO PROWLER
**Autor:** Victor Ponce | **Contacto:** [Linkedin](https://www.linkedin.com/in/victorhugoponce) | **Sitio Web:** [victorponce.com](https://victorponce.com)

🇺🇸 **English Version:** [README.md](https://github.com/victorhponcec/article-aws-devops-jenkins-prowler-ecr/blob/main/README.md)

**Notas:** *El código para este proyecto se encuentra en un repositorio privado. Contactar conmigo si desean acceder a él.* 

## Resumen General

Este proyecto aprovisiona infraestructura en AWS para dar soporte a un **pipeline de auditoría de seguridad basado en Jenkins**.  
El pipeline de Jenkins ejecuta **Prowler**, una herramienta de evaluación de seguridad en la nube, para auditar entornos como **AWS, Azure y GCP**.

### Flujo de Alto Nivel

0. Se lanza la infraestructura de AWS para alojar **Jenkins**.
1. El trabajo se ejecuta mediante un **disparador cron programado (cron)**.
2. Jenkins ejecuta un trabajo de **pipeline** (Script de Pipeline).
3. Jenkins ejecuta **Prowler** utilizando una imagen pública de Docker desde AWS ECR.
4. Prowler genera **informes de auditoría** de seguridad en múltiples formatos.
5. Los informes se cargan en un **bucket de Amazon S3**.
6. Se envían **notificaciones por correo electrónico** a los interesados con el estado de la ejecución y los informes adjuntos.

<div align="center">

<img src="README/diagram-spanish.png">
<p><em>(img. 1 – Diagrama de Arquitectura)</em></p>
</div>

---

## Resumen de la Arquitectura

- **Herramienta CI/CD**: Jenkins
- **Escáner de Seguridad**: Prowler
- **Entorno de Contenedores**: Docker
- **Proveedor de Nube**: AWS
- **Almacenamiento de Artefactos**: Amazon S3
- **Notificaciones**: Jenkins Email Extension (AWS SES SMTP)
- **Acceso IAM**: Asunción de roles opcional para cuentas cruzadas (cross-account)

---

## 1. Lanzamiento de la Infraestructura

Este repositorio aprovisiona la infraestructura de AWS necesaria para ejecutar Jenkins.

**Repositorio:** https://github.com/victorhponcec/AWS-DEVOPS-JENKINS-PROWLER-ECR (Privado)

### Imagen Docker de Prowler

Este proyecto utiliza la **imagen oficial pública de Prowler** la cual se encuentra en AWS ECR.
 
**Galería de Prowler en ECR:** https://gallery.ecr.aws/prowler-cloud/prowler

**Imagen de Prowler:** public.ecr.aws/prowler-cloud/prowler:latest

---

## 2. (Opcional) Roles IAM para AWS Organizations

Si vamos a escanear múltiples cuentas de AWS dentro de una Organización, necesitamos que Prowler asuma roles en las cuentas miembros.

### Política IAM para Asunción de Roles

```hcl
resource "aws_iam_role_policy" "prowler_sts_assume" {
  name = "prowler-sts-assume"
  role = aws_iam_role.ssm_role.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "sts:AssumeRole"
        ]
        Resource = "*"
      }
    ]
  })
}
```

## 3. Crearndo el Job de Pipeline en Jenkins

Configuración del Job en Jenkins:

En Jenkins creamos un Pipeline Script donde establecemos:

**Variables de Entorno:** Definimos variables para un directorio local donde guardar los informes provisionalmente y el nombre del bucket S3 donde almacenaremos los informes de forma permanente.

**Stage: Run Prowler AWS Scan:** Donde descargamos la imagen oficial de Prowler desde ECR y auditamos la cuenta de nube objetivo.

**Stage: Upload Reports to S3:** Inicia un segundo contenedor Docker con la CLI de AWS que utilizaremos para cargar los informes al bucket S3.

**Post-Build:** Envía correos electrónicos a los interesados con los resultados de la auditoría como un adjunto HTML, incluyendo también el nombre del trabajo, el estado de la construcción y un enlace directo a la interfaz de Jenkins.

**Cron job**: Para ejecutar el pipeline diariamente a las 2 AM, configuramos la construcción periódica:

```
H 2 * * *
```

## 4. Configuración de Correo en Jenkins

**Configuración de AWS SES SMTP:**
Configurar en:

    Manage Jenkins → Configure System

Añadir las credenciales de AWS SES SMTP en Jenkins:
- SMTP Username
- SMTP Password

<div align="center">

<img src="README/jenkins_email_config.png">
<p><em>(img. 2 – Configuración SMTP)</em></p>
</div>

Configurar la Dirección de Correo del Administrador del Sistema:

<div align="center">

<img src="README/jenkins_system_admin_email.png">
<p><em>(img. 3 – Correo del Administrador)</em></p>
</div>

## 5. Resultados de la Ejecución del Pipeline

<div align="center">

<img src="README/jenkins_job_pipeline.png">
<p><em>(img. 4 – Pipeline del Trabajo en Jenkins)</em></p>
</div>

**Resultados (Outputs):** 
- Informes de seguridad generados por Prowler.

- **Los formatos incluyen:** CSV | JSON | ASFF | OCSF | HTML.

**Almacenamiento:** Los informes se cargan en:
```
s3://<nombre-del-bucket>/reports/aws-prowler/<BUILD_NUMBER>/
```

<div align="center">

<img src="README/jenkins_s3_reports.png">
<p><em>(img. 5 – Informes de Prowler en S3)</em></p>
</div>

**Notificaciones:**
- Correo enviado a los interesados después de cada ejecución.
- Incluye:
    - Estado del trabajo.
    - Enlace a la construcción de Jenkins.
    - Informes HTML adjuntos.

<div align="center">

<img src="README/jenkins_email_sent_1.png">
<p><em>(img. 6 – Acciones Posteriores)</em></p>
</div>

<div align="center">

<img src="README/jenkins_email_sent_2.png">
<p><em>(img. 7 – Notificación de Correo por SNS)</em></p>
</div>

## 6. Resultado de la Auditoría de Prowler

Prowler es muy flexible y nos entrega informes en diferentes formatos, como la salida por consola (CLI) (img. 8) o en HTML (img. 9), lo cual nos permite filtrar por Severidad, Estado (Aprobado/Fallido), Región, Framework (img. 10), Recurso, etc.

<div align="center">

<img src="README/prowler_report_cli.png">
<p><em>(img. 8 – Prowler CLI Resultados)</em></p>
</div>

<div align="center">

<img src="README/prowler_report_html.png">
<p><em>(img. 9 – Prowler HTML Resultados)</em></p>
</div>

<div align="center">

<img src="README/prowler_report_cli_framework.png">
<p><em>(img. 10 – Prowler Auditoría sobre Frameworks)</em></p>
</div>

## 7. Resumen

Este proyecto proporciona una solución de auditoría de seguridad en la nube totalmente automatizada utilizando Jenkins y Prowler, incluyendo:

- Infraestructura como Código (IaC).
- Escaneos de seguridad en contenedores.
- Almacenamiento centralizado de informes en S3.
- Notificaciones automáticas a los interesados.
- Soporte opcional para múltiples cuentas mediante AWS Organizations.
