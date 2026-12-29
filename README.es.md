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

## Otro proyecto

- [Shopping Cart Simulator](https://github.com/guimotta11/Shopping-Cart-Simulator) — interfaz de carrito de compras en HTML y CSS.
