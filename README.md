# AWS Serverless Static Website

[![CI/CD](https://github.com/Kratos1999/aws-serverless-static-website/actions/workflows/main.yml/badge.svg?branch=main)](https://github.com/Kratos1999/aws-serverless-static-website/actions/workflows/main.yml)
![AWS](https://img.shields.io/badge/AWS-S3%20%7C%20CloudFormation%20%7C%20IAM-FF9900?logo=amazonwebservices&logoColor=white)
![IaC](https://img.shields.io/badge/IaC-CloudFormation-blue)

Sitio web estático alojado en **Amazon S3** que reúne apuntes de estudio para la certificación
**AWS Certified Cloud Practitioner (CLF-C02)**. La infraestructura se define como código con
**AWS CloudFormation** y se despliega automáticamente con **GitHub Actions** mediante **OIDC**,
sin credenciales de larga duración.

**Sitio publicado:** http://prd-aprendeaws-website-498957833764.s3-website.us-east-2.amazonaws.com

---

## Contenido del sitio

La aplicación es un único archivo, [`aws_cloud_practitioner.html`](aws_cloud_practitioner.html)
(HTML, CSS y JavaScript), sin dependencias externas ni proceso de build.

| Sección | Descripción |
|---|---|
| **Estudio** | Apuntes organizados en 10 módulos: nube e infraestructura global, cómputo, redes y entrega de contenido, almacenamiento, bases de datos, IA/ML y analítica, seguridad, monitoreo y gobernanza, precios y facturación, migración y desarrollo. |
| **Servicios** | Glosario de servicios de AWS con buscador. |
| **Tarjetas** | Flashcards para repasar conceptos clave. |
| **Preguntas** | Cuestionario tipo examen (~70 preguntas) con la explicación de cada respuesta. |

El progreso del usuario se guarda en el navegador con `localStorage`.

## Arquitectura

```mermaid
flowchart LR
    U["Usuario<br/>(navegador)"] -->|HTTP| EP["Endpoint de sitio web de S3"]
    subgraph AWS["AWS · us-east-2"]
        EP --> S3[("Bucket S3<br/>Static website hosting")]
        BP["Bucket policy<br/>s3:GetObject público"] -.-> S3
        CFN["CloudFormation<br/>stack prd-aprendeaws-website"] -->|crea y gestiona| S3
        IAM["Rol IAM<br/>mínimo privilegio"]
    end
    DEV["Desarrollador"] -->|git push| GH["GitHub Actions"]
    GH -->|"OIDC · AssumeRoleWithWebIdentity"| IAM
    GH -->|deploy| CFN
    GH -->|"aws s3 cp"| S3
```

| Servicio | Función |
|---|---|
| **Amazon S3** | Aloja el sitio con *static website hosting*. La bucket policy concede `s3:GetObject` público; las ACL permanecen bloqueadas (`BucketOwnerEnforced`). |
| **AWS CloudFormation** | Define el bucket, su configuración de sitio web y su política en [`infra/website-bucket.yaml`](infra/website-bucket.yaml). |
| **AWS IAM** | Rol asumido por GitHub Actions mediante OIDC, limitado a la rama `main` de este repositorio y a los recursos del proyecto. |
| **GitHub Actions** | Valida la plantilla, despliega la infraestructura y publica el contenido. |

## Pipeline de CI/CD

Definido en [`.github/workflows/main.yml`](.github/workflows/main.yml).

| Job | Cuándo se ejecuta | Qué hace |
|---|---|---|
| **Validar plantilla** | Pull requests y pushes a `main` | Ejecuta `cfn-lint` sobre la plantilla de CloudFormation. |
| **Desplegar en AWS** | Pushes a `main` y ejecución manual | Despliega la infraestructura y publica el sitio. |

Pasos del despliegue:

1. Obtiene credenciales temporales asumiendo el rol de IAM por **OIDC**.
2. Calcula el nombre del bucket, `<ENVIRONMENT_ID>-aprendeaws-website-<ACCOUNT_ID>`, con el ID de cuenta obtenido de `aws sts get-caller-identity`.
3. Comprueba si el stack y el bucket ya existen: los crea si no existen, aplica solo los cambios necesarios si existen y se detiene si el bucket existe fuera de CloudFormation.
4. Ejecuta `aws cloudformation deploy`.
5. Copia `aws_cloud_practitioner.html` al bucket y publica la URL del sitio en el resumen de la ejecución.

## Seguridad

- **Sin access keys**: GitHub Actions obtiene credenciales temporales con OIDC.
- **Trust policy restringida**: solo la rama `main` de este repositorio puede asumir el rol ([`iam/trust-policy.json`](iam/trust-policy.json)).
- **Mínimo privilegio**: el rol solo puede operar sobre el stack `*-aprendeaws-website` y los buckets `*-aprendeaws-website-<ACCOUNT_ID>` ([`iam/permissions-policy.json`](iam/permissions-policy.json)).
- **Acceso público acotado**: se permite únicamente `s3:GetObject` sobre los objetos del bucket; las ACL públicas están bloqueadas.

## Despliegue en una cuenta propia

**Requisitos en AWS**

1. Proveedor de identidad OIDC en IAM: URL `https://token.actions.githubusercontent.com`, audiencia `sts.amazonaws.com`.
2. Rol de IAM con la trust policy de [`iam/trust-policy.json`](iam/trust-policy.json) y los permisos de [`iam/permissions-policy.json`](iam/permissions-policy.json), sustituyendo `<ACCOUNT_ID>` y `<REGION>`.
   El claim `sub` sigue el formato `repo:<owner>@<owner_id>/<repo>@<repo_id>:ref:refs/heads/main`.
3. *Block Public Access* a nivel de cuenta configurado para permitir bucket policies públicas.

**Variables del repositorio** (*Settings → Secrets and variables → Actions → Variables*)

| Variable | Descripción | Valor por defecto |
|---|---|---|
| `AWS_ROLE_ARN` | ARN del rol de IAM de despliegue | Obligatoria |
| `ENVIRONMENT_ID` | Identificador del entorno; forma parte del nombre del bucket y del stack | `dev` |
| `AWS_REGION` | Región de despliegue | `us-east-1` |

Con esto configurado, cada push a `main` despliega el sitio. También puede lanzarse manualmente
desde la pestaña *Actions* con **Run workflow**.

## Estructura del repositorio

```
.
├── aws_cloud_practitioner.html   # Sitio web (HTML + CSS + JS)
├── infra/
│   └── website-bucket.yaml       # Plantilla de CloudFormation
├── iam/
│   ├── trust-policy.json         # Trust policy del rol (OIDC)
│   └── permissions-policy.json   # Permisos de mínimo privilegio
├── docs/                         # Diagramas de arquitectura
├── .github/workflows/main.yml    # Pipeline de CI/CD
└── README.md
```

## Tecnologías

Amazon S3 · AWS CloudFormation · AWS IAM (OIDC) · GitHub Actions · cfn-lint · HTML, CSS y JavaScript
