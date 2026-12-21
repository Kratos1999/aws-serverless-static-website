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
    DEV -->|"subida manual<br/>(consola / aws s3 cp)"| S3
```

**Componentes**

- **Amazon S3** con *Static website hosting* activado: sirve el HTML directamente.
- **Bucket policy** que permite `s3:GetObject` público (y *Block Public Access* desactivado en el bucket).
- **GitHub Actions**: workflow de CI básico (`.github/workflows`), todavía sin despliegue automático.

**Limitaciones actuales**

- Solo **HTTP**: el endpoint de sitio web de S3 no admite HTTPS.
- URL larga generada por AWS, sin dominio propio.
- El bucket tiene que ser **público**.
- Sin caché global: cada petición va a la región del bucket.
- El despliegue es manual.

## 🚀 Arquitectura propuesta (siguiente iteración)

```mermaid
flowchart LR
    U["👤 Usuario"]
    GH["🐙 GitHub Actions<br/>(CI/CD)"]

    subgraph AWS["☁ AWS Cloud"]
        R53["🌐 Route 53<br/>hosted zone<br/>alias A/AAAA"]
        ACM["🔒 ACM<br/>certificado TLS<br/>(us-east-1)"]
        WAF["🛡 AWS WAF<br/>(opcional)"]
        CF["⚡ CloudFront<br/>edge locations"]
        S3[("🪣 Bucket S3 privado<br/>Block Public Access ON<br/>versionado ON")]
        IAM["🔑 IAM Role<br/>(OIDC)"]
        CW["📈 CloudWatch<br/>+ 💰 Budgets"]
    end

    U -->|"1. DNS apuntes.midominio.com"| R53
    U -->|"2. HTTPS"| CF
    R53 -.->|"alias"| CF
    ACM -.-> CF
    WAF -.-> CF
    CF -->|"OAC"| S3
    CF -.->|"métricas / logs"| CW
    GH -->|"asume rol sin access keys"| IAM
    GH -->|"aws s3 sync"| S3
    GH -->|"invalidación de caché"| CF
```

Toda esta infraestructura se puede definir con **CloudFormation / SAM** (infraestructura como código).

## 💡 Mejoras sugeridas (por orden)

1. **CloudFront + Origin Access Control (OAC)**
   Pon CloudFront delante del bucket y deja el bucket **privado**: solo CloudFront puede leerlo.
   Ganas HTTPS, caché en edge locations de todo el mundo y menor latencia.
   Usa el endpoint REST del bucket como origen (no el de *website hosting*) y define
   `aws_cloud_practitioner.html` como *Default root object* (o renómbralo a `index.html`).
2. **Dominio propio con Route 53**
   Registra un dominio (o usa uno que ya tengas), crea una *hosted zone* y un registro **alias A/AAAA**
   que apunte a la distribución de CloudFront.
3. **Certificado TLS gratuito con AWS Certificate Manager (ACM)**
   Pide el certificado en **us-east-1** (obligatorio para CloudFront) y valídalo por DNS con Route 53.
4. **Despliegue automático con GitHub Actions**
   En cada push a `main`: `aws s3 sync` al bucket + invalidación de CloudFront.
   Autentica con **OIDC** y un rol de IAM con permisos mínimos, en vez de guardar access keys en GitHub.
5. **Infraestructura como código**
   Describe bucket, distribución, certificado y DNS en una plantilla de **CloudFormation/SAM**
   (el workflow ya usa `sam`), así puedes recrear todo con un comando.
6. **Buenas prácticas y operación**
   - Versionado de S3 (para volver a una versión anterior del sitio).
   - **AWS Budgets** con alerta por email para no llevarte sorpresas.
   - Logs de CloudFront y alarmas en CloudWatch.
   - AWS WAF si el sitio crece (protección frente a bots y ataques comunes).
   - Página de error personalizada (`404.html`).
7. **Siguiente proyecto "serverless"**
   Añade una pequeña API con **API Gateway + Lambda + DynamoDB** para guardar el progreso del quiz
   o un contador de visitas, y **Cognito** si quieres usuarios. Esto convierte el sitio estático en
   una aplicación serverless completa.

### Servicios del examen que practicas con esto

| Servicio | Dominio del examen |
|---|---|
| S3, CloudFront, Route 53 | Tecnología y servicios cloud |
| IAM, ACM, WAF, OAC | Seguridad y cumplimiento |
| CloudFormation, CloudWatch | Tecnología y servicios cloud |
| Budgets, Free Tier | Facturación, precios y soporte |

## 🛠 Desplegar manualmente

```bash
# Crear bucket y activar website hosting
aws s3 mb s3://<nombre-bucket> --region <region>
aws s3 website s3://<nombre-bucket> --index-document aws_cloud_practitioner.html

# Subir el sitio
aws s3 cp aws_cloud_practitioner.html s3://<nombre-bucket>/ --content-type "text/html; charset=utf-8"
```

> Para que sea accesible hay que desactivar *Block Public Access* y añadir una bucket policy
> con `s3:GetObject` para `arn:aws:s3:::<nombre-bucket>/*`. Con la arquitectura propuesta
> (CloudFront + OAC) eso ya no hace falta.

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
├── docs/                         # Diagramas de arquitectura en PNG
├── .github/workflows/            # CI con GitHub Actions
└── README.md
```
