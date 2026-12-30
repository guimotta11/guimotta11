[English](https://github.com/guimotta11/guimotta11/blob/main/README.md) · **Português** · [Español](https://github.com/guimotta11/guimotta11/blob/main/README.es.md)

# Olá, eu sou o Guilherme Motta

Estudo computação em nuvem e já testei seis laboratórios na AWS. Uso Python, AWS SAM e CloudFormation para implantar aplicações, investigar falhas e verificar a recuperação.

Nos seis laboratórios, o **GitHub Actions** executa os testes e valida os templates de infraestrutura a cada pull request.

[Portfólio](https://guimotta11.github.io/pt/) · [LinkedIn](https://www.linkedin.com/in/guilherme-leite-178294301/)

## Laboratórios AWS em destaque

- **[Catálogo de cursos no AWS Fargate](https://github.com/guimotta11/projeto-site/blob/main/README.pt-BR.md)** — O ECS voltou à revisão anterior em **16,589 segundos**. As **154 requisições** ao catálogo durante o teste retornaram HTTP 200. **[Relato do rollback no ECS](https://github.com/guimotta11/projeto-site/blob/main/aws-lab/incident.pt-BR.md)** · [Evidências dos testes](https://github.com/guimotta11/projeto-site/blob/main/aws-lab/evidence/rollback.json) · [Guia do laboratório](https://github.com/guimotta11/projeto-site/blob/main/aws-lab/README.pt-BR.md) · [Resultados dos testes](https://github.com/guimotta11/projeto-site/blob/main/README.pt-BR.md#validação-na-aws) · [GitHub Actions](https://github.com/guimotta11/projeto-site/actions/workflows/ecs-lab.yml)
- **[Linha de produção industrial](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.pt-BR.md)** — Confirmei que a Lambda aceitou uma peça válida e que o SQS encaminhou a mensagem da peça inválida para a fila de falhas (DLQ) após **cinco tentativas**. [Guia do laboratório](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/aws-lab/README.pt-BR.md) · [Resultados dos testes](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.pt-BR.md#resultados-dos-testes-na-aws) · [GitHub Actions](https://github.com/guimotta11/linha-de-producao-industrial/actions/workflows/aws-lab.yml)
- **[Testes de carga progressiva na AWS](https://github.com/guimotta11/carga-progressiva/blob/main/README.pt-BR.md)** — A API passou nos quatro critérios do k6. As **258 requisições** retornaram HTTP 200, e o tempo de resposta p95 sob carga foi de **267,17 ms**. [Guia do laboratório](https://github.com/guimotta11/carga-progressiva/blob/main/aws-lab/README.pt-BR.md) · [Resultados dos testes](https://github.com/guimotta11/carga-progressiva/blob/main/README.pt-BR.md#resultados-dos-testes-na-aws) · [GitHub Actions](https://github.com/guimotta11/carga-progressiva/actions/workflows/aws-lab.yml)

## Outros laboratórios AWS

| Projeto | O que testei | Guia | Resultados | GitHub Actions |
|---|---|---|---|---|
| [Consulta de CEP serverless na AWS](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.pt-BR.md) | No Android 15, fiz login com o Cognito e consultei o mesmo CEP duas vezes. A segunda consulta usou o cache do DynamoDB. | [Guia](https://github.com/guimotta11/miniprojeto-mobile/blob/master/aws-lab/README.pt-BR.md) | [Resultados](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.pt-BR.md#validação) | [Workflow](https://github.com/guimotta11/miniprojeto-mobile/actions/workflows/mobile-lab.yml) |
| [Carrinho de compras serverless na AWS](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/README.pt-BR.md) | O carrinho passou nas **24 verificações de integração** e manteve as quantidades e o valor total após um novo login. | [Guia](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/aws-lab/README.pt-BR.md) | [Resultados](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/README.pt-BR.md#resultados-dos-testes-na-aws) | [Workflow](https://github.com/guimotta11/Shopping-Cart-Simulator/actions/workflows/aws-lab.yml) |
| [Full HTML Showcase na AWS](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/README.pt-BR.md) | O CloudFront respondeu às **três consultas repetidas** a `/movies` usando o cache. Restaurei a versão anterior no S3 e confirmei que a página inicial era idêntica à original. | [Guia](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/aws-lab/README.pt-BR.md) | [Resultados](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/README.pt-BR.md#resultados-dos-testes-na-aws) | [Workflow](https://github.com/guimotta11/Full-HTML-Showcase/actions/workflows/showcase-lab.yml) |

O curso AWS Cloud Practitioner Essentials faz parte da minha formação.
