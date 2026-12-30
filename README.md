**English** · [Português](https://github.com/guimotta11/guimotta11/blob/main/README.pt-BR.md) · [Español](https://github.com/guimotta11/guimotta11/blob/main/README.es.md)

# Hi, I'm Guilherme Motta

I'm studying cloud computing with a focus on AWS. The AWS Cloud Practitioner Essentials course is part of my learning path.

[Visit my portfolio](https://guimotta11.github.io/)

## Featured project · Production line on AWS

I adapted a Python producer–consumer simulation to process events from an industrial production line. Amazon SQS queues the events, an AWS Lambda function validates them, and Amazon CloudWatch records the results. The infrastructure is defined with AWS SAM.

I validated the template and tested both paths in an AWS account. CloudWatch logged the successful event, and the invalid message went to an SQS dead-letter queue after five validation failures.

[Repository README](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.md) · [Lab guide](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/aws-lab/README.md) · [Test results](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.md#aws-test-results) · [PR #1](https://github.com/guimotta11/linha-de-producao-industrial/pull/1)

## Featured project · Progressive load testing on AWS

I built an IAM-protected HTTP API with Amazon API Gateway and AWS Lambda, then used Grafana k6 to simulate increasing traffic. CloudWatch provided service metrics and logs.

The AWS test completed 257 load iterations and one preflight request with zero HTTP errors or dropped iterations. The client-side p95 latency was 267.17 ms, and CloudWatch confirmed 258 matching API Gateway and Lambda request IDs.

[Repository README](https://github.com/guimotta11/carga-progressiva/blob/main/README.md) · [Lab guide](https://github.com/guimotta11/carga-progressiva/blob/main/aws-lab/README.md) · [Test results](https://github.com/guimotta11/carga-progressiva/blob/main/README.md#aws-test-results) · [PR #1](https://github.com/guimotta11/carga-progressiva/pull/1)

## Featured project · CEP lookup on Android with AWS

I built an Android app that lets users sign in with Amazon Cognito and look up Brazilian postal codes (CEPs). API Gateway forwards authenticated requests to AWS Lambda, which checks DynamoDB before calling ViaCEP.

All 13 AWS integration checks passed. On Android 15, I signed in with Cognito using PKCE and looked up `01001-000` twice. The first response came from ViaCEP and the second from the DynamoDB cache. CloudWatch confirmed HTTP 200 for both.

[Repository README](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.md) · [Lab guide](https://github.com/guimotta11/miniprojeto-mobile/blob/master/aws-lab/README.md) · [Test results](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.md#validation) · [Android test](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.md#android-end-to-end-test) · [PR #1](https://github.com/guimotta11/miniprojeto-mobile/pull/1)

## Featured project · Shopping Cart Simulator on AWS

I turned the original [Shopping Cart Simulator](https://github.com/guimotta11/Shopping-Cart-Simulator) into a serverless app. CloudFront serves the site from a private S3 bucket. Users sign in with Cognito, and API Gateway validates their access tokens. Lambda calculates prices and saves each user’s cart in DynamoDB.

All 24 integration checks passed. After signing out and back in, I still had two mechanical keyboards in my cart for R$ 1,300.00. CloudWatch matched all 20 Lambda invocations to API requests across the automated and browser tests.

[Repository README](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/README.md) · [Lab guide](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/aws-lab/README.md) · [Test results](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/README.md#aws-test-results) · [Browser and CloudWatch evidence](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/aws-lab/evidence/shopping-cart-pr1-validation.json) · [PR #1](https://github.com/guimotta11/Shopping-Cart-Simulator/pull/1)

## Featured project · Course catalog on AWS Fargate

I turned [projeto-site](https://github.com/guimotta11/projeto-site) into a course catalog, packaged it with Nginx and stored the images in Amazon ECR. Amazon ECS runs the catalog on AWS Fargate. An Application Load Balancer checks `/health` and routes traffic to healthy tasks.

I deployed a revision that returned HTTP 503 on `/health`. After three failed tasks, ECS automatically restored revision 1. The rollback took **16.589 seconds**. All 154 sampled requests to the catalog returned HTTP 200.

[Repository README](https://github.com/guimotta11/projeto-site/blob/main/README.md) · [Lab guide](https://github.com/guimotta11/projeto-site/blob/main/aws-lab/README.md) · [Test results](https://github.com/guimotta11/projeto-site/blob/main/README.md#aws-validation) · [Rollback evidence](https://github.com/guimotta11/projeto-site/blob/main/aws-lab/evidence/rollback.json) · [PR #1](https://github.com/guimotta11/projeto-site/pull/1)

## Featured project · Full HTML Showcase on AWS

I turned [Full-HTML-Showcase](https://github.com/guimotta11/Full-HTML-Showcase) into a static site with a private S3 origin. CloudFront serves the HTML over HTTPS, and a CloudFront Function maps four short URLs to the project pages.

All three repeat requests to `/movies` were cache hits. I updated the home page, invalidated the cache and restored the previous S3 version. After a second invalidation, `/` and `/index.html` matched the original page byte for byte.

[Repository README](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/README.md) · [Lab guide](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/aws-lab/README.md) · [Test results](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/README.md#aws-test-results) · [Cache and rollback evidence](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/aws-lab/evidence/showcase.json) · [PR #1](https://github.com/guimotta11/Full-HTML-Showcase/pull/1)
