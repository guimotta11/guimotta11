[English](https://github.com/guimotta11/guimotta11/blob/main/README.md) · **Português** · [Español](https://github.com/guimotta11/guimotta11/blob/main/README.es.md)

# Olá, eu sou o Guilherme Motta

Estudo computação em nuvem e já testei seis laboratórios na AWS. Uso Python, AWS SAM e CloudFormation para implantar aplicações, investigar falhas e verificar a recuperação.

Nos seis laboratórios, o **GitHub Actions** executa os testes e valida os templates de infraestrutura a cada pull request.

[Portfólio](https://guimotta11.github.io/pt/) · [LinkedIn](https://www.linkedin.com/in/guilherme-leite-178294301/)

## Laboratórios AWS em destaque

- **[Rollback automático no ECS com Fargate](https://github.com/guimotta11/projeto-site/blob/main/README.pt-BR.md)** — Após três falhas de tarefas, o ECS restaurou a revisão anterior em **16,589 segundos** e as **154 consultas** ao catálogo durante o teste retornaram HTTP 200. [Guia do laboratório](https://github.com/guimotta11/projeto-site/blob/main/aws-lab/README.pt-BR.md) · [Resultados dos testes](https://github.com/guimotta11/projeto-site/blob/main/README.pt-BR.md#validação-na-aws) · [GitHub Actions](https://github.com/guimotta11/projeto-site/actions/workflows/ecs-lab.yml)
- **[Linha de produção industrial](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.pt-BR.md)** — Confirmei que a Lambda aceitou uma peça válida e que o SQS encaminhou a mensagem da peça inválida para a fila de falhas (DLQ) após **cinco tentativas**. [Guia do laboratório](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/aws-lab/README.pt-BR.md) · [Resultados dos testes](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.pt-BR.md#resultados-dos-testes-na-aws) · [GitHub Actions](https://github.com/guimotta11/linha-de-producao-industrial/actions/workflows/aws-lab.yml)
- **[Testes de carga progressiva com k6](https://github.com/guimotta11/carga-progressiva/blob/main/README.pt-BR.md)** — A API passou nos quatro critérios do k6 com **257 iterações de carga**, zero erros HTTP e latência p95 de **267,17 ms** medida pelo cliente. [Guia do laboratório](https://github.com/guimotta11/carga-progressiva/blob/main/aws-lab/README.pt-BR.md) · [Resultados dos testes](https://github.com/guimotta11/carga-progressiva/blob/main/README.pt-BR.md#resultados-dos-testes-na-aws) · [GitHub Actions](https://github.com/guimotta11/carga-progressiva/actions/workflows/aws-lab.yml)

## Outros laboratórios AWS

| Projeto | O que testei | Guia | Resultados | GitHub Actions |
|---|---|---|---|---|
| [Consulta de CEP no Android](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.pt-BR.md) | Login pelo Cognito e cache de CEPs no DynamoDB com Android 15 | [Guia](https://github.com/guimotta11/miniprojeto-mobile/blob/master/aws-lab/README.pt-BR.md) | [Resultados](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.pt-BR.md#validação) | [Workflow](https://github.com/guimotta11/miniprojeto-mobile/actions/workflows/mobile-lab.yml) |
| [Carrinho de compras](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/README.pt-BR.md) | Persistência do carrinho após sair e entrar novamente | [Guia](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/aws-lab/README.pt-BR.md) | [Resultados](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/README.pt-BR.md#resultados-dos-testes-na-aws) | [Workflow](https://github.com/guimotta11/Shopping-Cart-Simulator/actions/workflows/aws-lab.yml) |
| [Full HTML Showcase](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/README.pt-BR.md) | Cache do CloudFront e restauração de uma versão no S3 | [Guia](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/aws-lab/README.pt-BR.md) | [Resultados](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/README.pt-BR.md#resultados-dos-testes-na-aws) | [Workflow](https://github.com/guimotta11/Full-HTML-Showcase/actions/workflows/showcase-lab.yml) |

O curso AWS Cloud Practitioner Essentials faz parte da minha formação.
