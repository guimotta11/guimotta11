[English](https://github.com/guimotta11/guimotta11/blob/main/README.md) · [Português](https://github.com/guimotta11/guimotta11/blob/main/README.pt-BR.md) · **Español**

# Hola, soy Guilherme Motta

Estudio computación en la nube y he desplegado y probado seis laboratorios en AWS. Uso Python, AWS SAM y CloudFormation para desplegar aplicaciones, investigar fallos y comprobar la recuperación.

En los seis laboratorios, **GitHub Actions** ejecuta las pruebas y valida las plantillas de infraestructura en cada pull request.

[Portafolio](https://guimotta11.github.io/es/) · [LinkedIn](https://www.linkedin.com/in/guilherme-leite-178294301/)

## Laboratorios de AWS destacados

- **[Catálogo de cursos en AWS Fargate](https://github.com/guimotta11/projeto-site/blob/main/README.es.md)** — ECS volvió a la revisión anterior en **16,589 segundos**. Las **154 solicitudes** al catálogo durante la prueba devolvieron HTTP 200. **[Informe de la reversión en ECS](https://github.com/guimotta11/projeto-site/blob/main/aws-lab/incident.es.md)** · [Evidencias de las pruebas](https://github.com/guimotta11/projeto-site/blob/main/aws-lab/evidence/rollback.json) · [Guía del laboratorio](https://github.com/guimotta11/projeto-site/blob/main/aws-lab/README.es.md) · [Resultados de las pruebas](https://github.com/guimotta11/projeto-site/blob/main/README.es.md#validación-en-aws) · [GitHub Actions](https://github.com/guimotta11/projeto-site/actions/workflows/ecs-lab.yml)
- **[Línea de producción industrial](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.es.md)** — CloudWatch activó la alarma **2 min 56 s** después de ver por primera vez el mensaje en la cola de mensajes fallidos de SQS. Confirmé que Lambda procesó la pieza corregida antes de eliminar el mensaje original. [Guía del laboratorio](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/aws-lab/README.es.md) · [Resultados de la alarma y la recuperación](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.es.md#alarma-de-cloudwatch-y-recuperación-del-mensaje) · [PR #3](https://github.com/guimotta11/linha-de-producao-industrial/pull/3) · [GitHub Actions](https://github.com/guimotta11/linha-de-producao-industrial/actions/workflows/aws-lab.yml)
- **[Pruebas de carga progresiva en AWS](https://github.com/guimotta11/carga-progressiva/blob/main/README.es.md)** — La API cumplió los cuatro criterios de k6. Las **258 solicitudes** devolvieron HTTP 200 y el tiempo de respuesta p95 bajo carga fue de **267,17 ms**. [Guía del laboratorio](https://github.com/guimotta11/carga-progressiva/blob/main/aws-lab/README.es.md) · [Resultados de las pruebas](https://github.com/guimotta11/carga-progressiva/blob/main/README.es.md#resultados-de-las-pruebas-en-aws) · [GitHub Actions](https://github.com/guimotta11/carga-progressiva/actions/workflows/aws-lab.yml)

## Otros laboratorios de AWS

| Proyecto | Qué probé | Guía | Resultados | GitHub Actions |
|---|---|---|---|---|
| [Consulta de códigos postales de Brasil en AWS](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.es.md) | En Android 15, inicié sesión con Cognito y consulté dos veces el mismo código postal. La segunda consulta usó la caché de DynamoDB. | [Guía](https://github.com/guimotta11/miniprojeto-mobile/blob/master/aws-lab/README.es.md) | [Resultados](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.es.md#validación) | [Flujo](https://github.com/guimotta11/miniprojeto-mobile/actions/workflows/mobile-lab.yml) |
| [Carrito de compras serverless en AWS](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/README.es.md) | Las **24 comprobaciones de integración** fueron satisfactorias. El carrito conservó las cantidades y el importe total tras cerrar la sesión y volver a iniciarla. | [Guía](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/aws-lab/README.es.md) | [Resultados](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/README.es.md#resultados-de-las-pruebas-en-aws) | [Flujo](https://github.com/guimotta11/Shopping-Cart-Simulator/actions/workflows/aws-lab.yml) |
| [Full HTML Showcase en AWS](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/README.es.md) | CloudFront sirvió desde la caché las **tres solicitudes repetidas** a `/movies`. Al restaurar la versión de S3, recuperé la página de inicio original byte por byte. | [Guía](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/aws-lab/README.es.md) | [Resultados](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/README.es.md#resultados-de-las-pruebas-en-aws) | [Flujo](https://github.com/guimotta11/Full-HTML-Showcase/actions/workflows/showcase-lab.yml) |

El curso AWS Cloud Practitioner Essentials forma parte de mi formación.
