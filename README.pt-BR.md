[English](https://github.com/guimotta11/guimotta11/blob/main/README.md) · **Português** · [Español](https://github.com/guimotta11/guimotta11/blob/main/README.es.md)

# Olá, eu sou o Guilherme Motta

Estou me especializando em computação em nuvem com foco na AWS. O curso AWS Cloud Practitioner Essentials faz parte da minha formação.

[Acesse meu portfólio](https://guimotta11.github.io/pt/)

## Projeto em destaque · Linha de produção na AWS

Adaptei uma simulação de produtores e consumidores em Python para processar eventos de uma linha de produção industrial. O Amazon SQS recebe os eventos, uma função AWS Lambda valida cada um e o Amazon CloudWatch registra os resultados. A infraestrutura é definida com AWS SAM.

Validei o template e testei os dois caminhos em uma conta AWS. O CloudWatch registrou o processamento da peça válida, e a mensagem inválida chegou à fila de falhas do SQS após cinco falhas de validação.

[README do repositório](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.pt-BR.md) · [Guia do laboratório](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/aws-lab/README.pt-BR.md) · [Resultados dos testes](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.pt-BR.md#resultados-dos-testes-na-aws) · [PR #1](https://github.com/guimotta11/linha-de-producao-industrial/pull/1)

## Projeto em destaque · Testes de carga progressiva na AWS

Criei uma API HTTP protegida por IAM com Amazon API Gateway e AWS Lambda e usei o Grafana k6 para simular o aumento do tráfego. O CloudWatch forneceu métricas e logs dos serviços.

O teste na AWS completou 257 iterações de carga e uma requisição preliminar, sem falhas HTTP ou iterações descartadas. A latência p95 no cliente foi de 267,17 ms, e o CloudWatch confirmou a correspondência dos 258 IDs de requisição do API Gateway e da Lambda.

[README do repositório](https://github.com/guimotta11/carga-progressiva/blob/main/README.pt-BR.md) · [Guia do laboratório](https://github.com/guimotta11/carga-progressiva/blob/main/aws-lab/README.pt-BR.md) · [Resultados dos testes](https://github.com/guimotta11/carga-progressiva/blob/main/README.pt-BR.md#resultados-dos-testes-na-aws) · [PR #1](https://github.com/guimotta11/carga-progressiva/pull/1)

## Outro projeto

- [Shopping Cart Simulator](https://github.com/guimotta11/Shopping-Cart-Simulator) — interface de carrinho de compras em HTML e CSS.
