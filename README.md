**English** · [Português](https://github.com/guimotta11/guimotta11/blob/main/README.pt-BR.md) · [Español](https://github.com/guimotta11/guimotta11/blob/main/README.es.md)

# Hi, I'm Guilherme Motta

I study cloud computing and have built and tested six AWS labs. I use Python, AWS SAM and CloudFormation to deploy applications, investigate failures and verify recovery.

**GitHub Actions** runs tests and validates infrastructure templates on every pull request across all six labs.

[Portfolio](https://guimotta11.github.io/) · [LinkedIn](https://www.linkedin.com/in/guilherme-leite-178294301/)

## Featured AWS labs

- **[Course catalog on AWS Fargate](https://github.com/guimotta11/projeto-site/blob/main/README.md)** — ECS rolled back to the previous revision in **16.589 seconds**. All **154 sampled requests** to the catalog returned HTTP 200. **[ECS rollback incident report](https://github.com/guimotta11/projeto-site/blob/main/aws-lab/incident.md)** · [Test evidence](https://github.com/guimotta11/projeto-site/blob/main/aws-lab/evidence/rollback.json) · [Lab guide](https://github.com/guimotta11/projeto-site/blob/main/aws-lab/README.md) · [Test results](https://github.com/guimotta11/projeto-site/blob/main/README.md#aws-validation) · [GitHub Actions](https://github.com/guimotta11/projeto-site/actions/workflows/ecs-lab.yml)
- **[Industrial Production Line](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.md)** — CloudWatch raised an alarm **2 min 56 s** after I first saw the message in the SQS dead-letter queue. I verified that Lambda processed the corrected part before deleting the original message. [Lab guide](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/aws-lab/README.md) · [Alarm and recovery results](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.md#cloudwatch-alarm-and-message-recovery) · [PR #3](https://github.com/guimotta11/linha-de-producao-industrial/pull/3) · [GitHub Actions](https://github.com/guimotta11/linha-de-producao-industrial/actions/workflows/aws-lab.yml)
- **[Progressive Load Testing on AWS](https://github.com/guimotta11/carga-progressiva/blob/main/README.md)** — The API passed all four k6 thresholds. All **258 requests** returned HTTP 200, and the p95 response time under load was **267.17 ms**. [Lab guide](https://github.com/guimotta11/carga-progressiva/blob/main/aws-lab/README.md) · [Test results](https://github.com/guimotta11/carga-progressiva/blob/main/README.md#aws-test-results) · [GitHub Actions](https://github.com/guimotta11/carga-progressiva/actions/workflows/aws-lab.yml)

## More AWS labs

| Project | What I tested | Guide | Results | GitHub Actions |
|---|---|---|---|---|
| [Serverless CEP lookup on AWS](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.md) | On Android 15, I signed in with Cognito and looked up the same postal code twice. The second lookup used the DynamoDB cache. | [Guide](https://github.com/guimotta11/miniprojeto-mobile/blob/master/aws-lab/README.md) | [Results](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.md#validation) | [Workflow](https://github.com/guimotta11/miniprojeto-mobile/actions/workflows/mobile-lab.yml) |
| [Serverless Shopping Cart on AWS](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/README.md) | All **24 integration checks** passed. The cart kept its quantities and total after I signed out and back in. | [Guide](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/aws-lab/README.md) | [Results](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/README.md#aws-test-results) | [Workflow](https://github.com/guimotta11/Shopping-Cart-Simulator/actions/workflows/aws-lab.yml) |
| [Full HTML Showcase on AWS](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/README.md) | CloudFront served all **three repeat requests** to `/movies` from cache. I restored the previous S3 version and verified that the home page matched the original byte for byte. | [Guide](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/aws-lab/README.md) | [Results](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/README.md#aws-test-results) | [Workflow](https://github.com/guimotta11/Full-HTML-Showcase/actions/workflows/showcase-lab.yml) |

My studies include AWS Cloud Practitioner Essentials.
