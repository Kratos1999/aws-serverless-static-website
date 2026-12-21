# ☁ AWS Serverless Static Website — Apuntes AWS Cloud Practitioner

Sitio web estático, alojado en **Amazon S3**, con mis apuntes de preparación para la certificación
**AWS Certified Cloud Practitioner (CLF-C02)**. Es el primero de una serie de proyectos para poner en
práctica lo aprendido en la certificación.

## 📚 Qué contiene el sitio

Todo vive en un único archivo, [`aws_cloud_practitioner.html`](aws_cloud_practitioner.html)
(HTML + CSS + JavaScript, sin dependencias externas ni build):

| Sección | Descripción |
|---|---|
| **Estudio** | Apuntes organizados en 10 módulos: nube e infraestructura global, cómputo, redes y entrega de contenido, almacenamiento, bases de datos, IA/ML y analítica, seguridad, monitoreo y gobernanza, precios y facturación, migración y desarrollo. |
| **Servicios** | Glosario de servicios de AWS con buscador. |
| **Tarjetas** | Flashcards para repasar conceptos. |
| **Preguntas** | Quiz tipo examen (~70 preguntas) con explicación de cada respuesta. |

El progreso se guarda en el navegador con `localStorage`, así que no hace falta ningún backend.

## 🏗 Arquitectura actual

```mermaid
flowchart LR
    U["👤 Usuario<br/>(navegador)"] -->|"HTTP"| EP["Endpoint de sitio web de S3<br/>http://&lt;bucket&gt;.s3-website-&lt;región&gt;.amazonaws.com"]
    subgraph AWS["☁ AWS Cloud (una región)"]
        EP --> S3[("🪣 Bucket S3<br/>Static website hosting<br/>aws_cloud_practitioner.html")]
        BP["📜 Bucket policy<br/>s3:GetObject público"] -.-> S3
    end
    DEV["👨‍💻 Desarrollador"] -->|"git push"| GH["GitHub<br/>repositorio + GitHub Actions (CI)"]
    GH -->|"deploy<br/>(OIDC + CloudFormation)"| S3
```

**Componentes**

- **Amazon S3** con *Static website hosting* activado: sirve el HTML directamente.
- **Bucket policy** que permite `s3:GetObject` público (y *Block Public Access* desactivado en el bucket).
- **GitHub Actions + CloudFormation**: despliegue automático del bucket y del sitio en cada push a `main`.

**Limitaciones actuales**

- Solo **HTTP**: el endpoint de sitio web de S3 no admite HTTPS.
- URL larga generada por AWS, sin dominio propio.
- El bucket tiene que ser **público**.
- Sin caché global: cada petición va a la región del bucket.

## 🚀 Arquitectura propuesta (simple)

La siguiente iteración añade solo tres servicios: **CloudFront**, **Route 53** y **ACM**.

```mermaid
flowchart LR
    U["👤 Usuario"] -->|"1. DNS<br/>apuntes.midominio.com"| R53["🌐 Route 53<br/>registro alias"]
    U -->|"2. HTTPS"| CF["⚡ CloudFront"]
    R53 -.-> CF
    ACM["🔒 ACM<br/>certificado TLS"] -.-> CF
    CF -->|"OAC"| S3[("🪣 Bucket S3<br/>privado")]
```

| Servicio | Para qué |
|---|---|
| **Amazon S3** | Guarda el HTML. El bucket pasa a ser **privado**. |
| **CloudFront** | Sirve el sitio por **HTTPS** y con caché en las edge locations. Lee el bucket mediante **Origin Access Control (OAC)**. |
| **Route 53** | Dominio propio con un registro **alias** hacia CloudFront. |
| **ACM** | Certificado TLS gratuito. Debe crearse en **us-east-1** para usarlo con CloudFront. |

**Pasos**

1. Crear la distribución de CloudFront con el bucket como origen y OAC activado.
   Define `aws_cloud_practitioner.html` como *Default root object* (o renómbralo a `index.html`).
2. Volver a bloquear el acceso público del bucket y dejar solo la política que crea CloudFront para OAC.
3. Pedir el certificado en ACM (us-east-1) y validarlo por DNS.
4. Crear en Route 53 el registro alias que apunte a la distribución.

> Más adelante, si quieres seguir practicando: despliegue automático con GitHub Actions,
> AWS Budgets para alertas de coste, o una API serverless (API Gateway + Lambda + DynamoDB)
> para guardar el progreso del quiz.

## 🚀 Despliegue automático (GitHub Actions + CloudFormation)

Cada push a `main` (o una ejecución manual desde la pestaña *Actions*) despliega el sitio:

1. **Validar**: `cfn-lint` revisa la plantilla [`infra/website-bucket.yaml`](infra/website-bucket.yaml) (también en los PR).
2. **Credenciales**: el workflow asume un rol de IAM por **OIDC**, sin access keys guardadas en GitHub.
3. **Nombre del bucket**: `<ENVIRONMENT_ID>-aprendeaws-website-<ACCOUNT_ID>`. El account id se obtiene con `aws sts get-caller-identity`.
4. **¿Ya existe?**: comprueba el stack `<ENVIRONMENT_ID>-aprendeaws-website` y el bucket. Si no existen se crean; si existen se actualizan solo si hay cambios. Si el bucket existe fuera de CloudFormation, el workflow se detiene con un aviso.
5. **CloudFormation** crea el bucket con *static website hosting*, deja pasar la bucket policy pública y añade `s3:GetObject` para todos.
6. **Copia** `aws_cloud_practitioner.html` al bucket y muestra la URL del sitio.

### Configuración (una sola vez)

1. **Proveedor OIDC** en IAM (si no existe): *Identity providers* → *OpenID Connect*,
   URL `https://token.actions.githubusercontent.com`, audiencia `sts.amazonaws.com`.
2. **Rol de IAM** con:
   - Trust policy: [`iam/trust-policy.json`](iam/trust-policy.json) (solo la rama `main` de este repo puede asumirlo).
     GitHub usa el formato de `sub` con IDs inmutables: `repo:<owner>@<owner_id>/<repo>@<repo_id>:ref:refs/heads/main`.
   - Permisos: [`iam/permissions-policy.json`](iam/permissions-policy.json) (mínimo privilegio, limitado a este stack y a este bucket).
   - Sustituye `<ACCOUNT_ID>` y `<REGION>` por tus valores.
3. **Variables del repositorio** (*Settings → Secrets and variables → Actions → Variables*):

| Variable | Ejemplo | Obligatoria |
|---|---|---|
| `AWS_ROLE_ARN` | `arn:aws:iam::123456789012:role/github-aprendeaws-website` | Sí |
| `ENVIRONMENT_ID` | `dev` | No (por defecto `dev`) |
| `AWS_REGION` | `us-east-1` | No (por defecto `us-east-1`) |

> Si tienes activado *Block Public Access* a nivel de **cuenta** (S3 → *Block Public Access settings for this account*),
> la bucket policy pública fallará: desactiva ahí las opciones de *bucket policies* para este proyecto.

## 💰 Costes aproximados

- **S3**: céntimos al mes para un sitio de este tamaño.
- **CloudFront**: tiene capa gratuita y un plan de tarifa plana gratuito para sitios pequeños.
- **Route 53**: 0,50 USD/mes por hosted zone + el precio anual del dominio (un `.com` ronda los 15 USD/año).
- **ACM**: certificados públicos gratuitos.

Consulta siempre los precios actuales en la [calculadora de AWS](https://calculator.aws/).

## 📁 Estructura del repositorio

```
.
├── aws_cloud_practitioner.html   # El sitio completo (HTML + CSS + JS)
├── infra/website-bucket.yaml     # Plantilla CloudFormation del bucket
├── iam/                          # Trust policy y permisos del rol de despliegue
├── docs/                         # Diagramas de arquitectura en PNG
├── .github/workflows/main.yml    # CI/CD con GitHub Actions
└── README.md
```
