[English](https://github.com/guimotta11/guimotta11/blob/main/README.md) · [Português](https://github.com/guimotta11/guimotta11/blob/main/README.pt-BR.md) · **Español**

# Hola, soy Guilherme Motta

Estudio computación en la nube con énfasis en AWS. El curso AWS Cloud Practitioner Essentials forma parte de mi formación.

[Visita mi portafolio](https://guimotta11.github.io/es/)

## Proyecto destacado · Línea de producción en AWS

Adapté una simulación de productores y consumidores en Python para procesar eventos de una línea de producción industrial. Amazon SQS pone los eventos en cola, una función de AWS Lambda los valida y Amazon CloudWatch registra los resultados. La infraestructura está definida con AWS SAM.

Validé la plantilla y probé ambos casos en una cuenta de AWS. CloudWatch registró el procesamiento de la pieza válida y el mensaje inválido llegó a la cola de mensajes fallidos de SQS después de cinco errores de validación.

[README del repositorio](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.es.md) · [Guía del laboratorio](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/aws-lab/README.es.md) · [Resultados de las pruebas](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.es.md#resultados-de-las-pruebas-en-aws) · [PR #1](https://github.com/guimotta11/linha-de-producao-industrial/pull/1)

## Proyecto destacado · Pruebas de carga progresiva en AWS

Creé una API HTTP protegida por IAM con Amazon API Gateway y AWS Lambda, y usé Grafana k6 para simular el aumento del tráfico. CloudWatch proporcionó métricas y registros de los servicios.

La prueba en AWS completó 257 iteraciones de carga y una solicitud preliminar, sin fallos HTTP ni iteraciones descartadas. La latencia p95 del cliente fue de 267,17 ms y CloudWatch confirmó la coincidencia de los 258 identificadores de solicitud de API Gateway y Lambda.

[README del repositorio](https://github.com/guimotta11/carga-progressiva/blob/main/README.es.md) · [Guía del laboratorio](https://github.com/guimotta11/carga-progressiva/blob/main/aws-lab/README.es.md) · [Resultados de las pruebas](https://github.com/guimotta11/carga-progressiva/blob/main/README.es.md#resultados-de-las-pruebas-en-aws) · [PR #1](https://github.com/guimotta11/carga-progressiva/pull/1)

## Proyecto destacado · Consulta de códigos postales en Android con AWS

Desarrollé una aplicación Android que permite iniciar sesión con Amazon Cognito y buscar direcciones de Brasil por código postal (CEP). API Gateway envía las solicitudes autenticadas a AWS Lambda, que consulta DynamoDB antes de llamar a ViaCEP.

Las 13 comprobaciones de integración en AWS fueron satisfactorias. En Android 15, inicié sesión con Cognito y PKCE y consulté dos veces el CEP `01001-000`. La primera respuesta llegó de ViaCEP y la segunda de la caché de DynamoDB. CloudWatch confirmó HTTP 200 en ambas.

[README del repositorio](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.es.md) · [Guía del laboratorio](https://github.com/guimotta11/miniprojeto-mobile/blob/master/aws-lab/README.es.md) · [Resultados de las pruebas](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.es.md#validación) · [Prueba en Android](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.es.md#prueba-de-extremo-a-extremo-en-android) · [PR #1](https://github.com/guimotta11/miniprojeto-mobile/pull/1)

## Proyecto destacado · Shopping Cart Simulator en AWS

Convertí el [Shopping Cart Simulator](https://github.com/guimotta11/Shopping-Cart-Simulator) en una aplicación serverless. CloudFront sirve el sitio desde un bucket privado de S3. Los usuarios inician sesión con Cognito y API Gateway valida los tokens de acceso. Lambda calcula los precios y guarda el carrito de cada usuario en DynamoDB.

Las 24 comprobaciones de integración se completaron con éxito. Al cerrar la sesión y volver a iniciarla, el carrito conservó los dos teclados mecánicos y el total de R$ 1.300,00. CloudWatch correlacionó las 20 invocaciones de Lambda con las solicitudes de la API en las pruebas automatizadas y en el navegador.

[README del repositorio](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/README.es.md) · [Guía del laboratorio](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/aws-lab/README.es.md) · [Resultados de las pruebas](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/README.es.md#resultados-de-las-pruebas-en-aws) · [Evidencias del navegador y de CloudWatch](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/aws-lab/evidence/shopping-cart-pr1-validation.json) · [PR #1](https://github.com/guimotta11/Shopping-Cart-Simulator/pull/1)

## Proyecto destacado · Catálogo de cursos en AWS Fargate

Convertí [projeto-site](https://github.com/guimotta11/projeto-site) en un catálogo de cursos, empaqueté la aplicación con Nginx y almacené las imágenes en Amazon ECR. Amazon ECS ejecuta el catálogo en AWS Fargate. Un Application Load Balancer comprueba la ruta `/health` y dirige el tráfico a las tareas saludables.

Desplegué una revisión que devolvía HTTP 503 en `/health`. Tras tres fallos de tareas, ECS restauró automáticamente la revisión 1. La reversión duró **16,589 segundos**. Las 154 solicitudes al catálogo durante la prueba devolvieron HTTP 200.

[README del repositorio](https://github.com/guimotta11/projeto-site/blob/main/README.es.md) · [Guía del laboratorio](https://github.com/guimotta11/projeto-site/blob/main/aws-lab/README.es.md) · [Resultados de las pruebas](https://github.com/guimotta11/projeto-site/blob/main/README.es.md#validación-en-aws) · [Evidencias de la reversión](https://github.com/guimotta11/projeto-site/blob/main/aws-lab/evidence/rollback.json) · [PR #1](https://github.com/guimotta11/projeto-site/pull/1)

## Proyecto destacado · Full HTML Showcase en AWS

Convertí [Full-HTML-Showcase](https://github.com/guimotta11/Full-HTML-Showcase) en un sitio estático con un origen privado en S3. CloudFront sirve el HTML por HTTPS y una función de CloudFront asigna cuatro URL cortas a las páginas del proyecto.

Las tres solicitudes repetidas a `/movies` se atendieron desde la caché. Actualicé la página de inicio, invalidé la caché y restauré la versión anterior de S3. Tras una segunda invalidación, `/` y `/index.html` devolvieron el contenido original byte a byte.

[README del repositorio](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/README.es.md) · [Guía del laboratorio](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/aws-lab/README.es.md) · [Resultados de las pruebas](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/README.es.md#resultados-de-las-pruebas-en-aws) · [Evidencias de caché y reversión](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/aws-lab/evidence/showcase.json) · [PR #1](https://github.com/guimotta11/Full-HTML-Showcase/pull/1)
