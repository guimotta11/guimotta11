**English** · [Português](https://github.com/guimotta11/guimotta11/blob/main/README.pt-BR.md) · [Español](https://github.com/guimotta11/guimotta11/blob/main/README.es.md)

# Hi, I'm Guilherme Motta

I study cloud computing and have built and tested six AWS labs. I use Python, AWS SAM and CloudFormation to deploy applications, investigate failures and verify recovery.

**GitHub Actions** runs tests and validates infrastructure templates on every pull request across all six labs.

[Portfolio](https://guimotta11.github.io/) · [LinkedIn](https://www.linkedin.com/in/guilherme-leite-178294301/)

## Featured AWS labs

- **[Automatic rollback on ECS Fargate](https://github.com/guimotta11/projeto-site/blob/main/README.md)** — After three task failures, ECS restored the previous revision in **16.589 seconds** and all **154 sampled requests** returned HTTP 200. [Lab guide](https://github.com/guimotta11/projeto-site/blob/main/aws-lab/README.md) · [Test results](https://github.com/guimotta11/projeto-site/blob/main/README.md#aws-validation) · [GitHub Actions](https://github.com/guimotta11/projeto-site/actions/workflows/ecs-lab.yml)
- **[Failed messages in Amazon SQS](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.md)** — I traced an invalid part message in CloudWatch and confirmed that SQS moved it to the dead-letter queue after **five failed validations**. [Lab guide](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/aws-lab/README.md) · [Test results](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.md#aws-test-results) · [GitHub Actions](https://github.com/guimotta11/linha-de-producao-industrial/actions/workflows/aws-lab.yml)
- **[Progressive load testing with k6](https://github.com/guimotta11/carga-progressiva/blob/main/README.md)** — The API passed all four k6 thresholds with **257 load iterations**, no HTTP errors and a client-side p95 latency of **267.17 ms**. [Lab guide](https://github.com/guimotta11/carga-progressiva/blob/main/aws-lab/README.md) · [Test results](https://github.com/guimotta11/carga-progressiva/blob/main/README.md#aws-test-results) · [GitHub Actions](https://github.com/guimotta11/carga-progressiva/actions/workflows/aws-lab.yml)

## More AWS labs

| Project | What I tested | Guide | Results | GitHub Actions |
|---|---|---|---|---|
| [Android CEP lookup](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.md) | Cognito sign-in and DynamoDB caching on Android 15 | [Guide](https://github.com/guimotta11/miniprojeto-mobile/blob/master/aws-lab/README.md) | [Results](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.md#validation) | [Workflow](https://github.com/guimotta11/miniprojeto-mobile/actions/workflows/mobile-lab.yml) |
| [Shopping cart](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/README.md) | Cart persistence after signing out and back in | [Guide](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/aws-lab/README.md) | [Results](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/README.md#aws-test-results) | [Workflow](https://github.com/guimotta11/Shopping-Cart-Simulator/actions/workflows/aws-lab.yml) |
| [Full HTML Showcase](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/README.md) | CloudFront cache hits and S3 version restoration | [Guide](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/aws-lab/README.md) | [Results](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/README.md#aws-test-results) | [Workflow](https://github.com/guimotta11/Full-HTML-Showcase/actions/workflows/showcase-lab.yml) |

My studies include AWS Cloud Practitioner Essentials.
