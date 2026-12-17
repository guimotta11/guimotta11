[English](https://github.com/guimotta11/guimotta11/blob/main/README.md) · **Português** · [Español](https://github.com/guimotta11/guimotta11/blob/main/README.es.md)

# Olá, eu sou o Guilherme Motta

Estou me especializando em computação em nuvem com foco na AWS. O curso AWS Cloud Practitioner Essentials faz parte da minha formação.

[Acesse meu portfólio](https://guimotta11.github.io/pt/)

## Projeto em destaque · Linha de produção na AWS

Adaptei uma simulação de produtores e consumidores em Python para processar eventos de uma linha de produção industrial. O Amazon SQS recebe os eventos, uma função AWS Lambda valida cada um e o Amazon CloudWatch registra os resultados. A infraestrutura é definida com AWS SAM.

Validei o template e testei os dois caminhos em uma conta AWS. O CloudWatch registrou o processamento da peça válida, e a mensagem inválida chegou à fila de falhas do SQS após cinco falhas de validação.

[README do repositório](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.pt-BR.md) · [Guia do laboratório](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/aws-lab/README.pt-BR.md) · [Resultados dos testes](https://github.com/guimotta11/linha-de-producao-industrial/blob/main/README.pt-BR.md#resultados-dos-testes-na-aws) · [PR #1](https://github.com/guimotta11/linha-de-producao-industrial/pull/1)

## Outros projetos

- [Carga progressiva](https://github.com/guimotta11/carga-progressiva) — scripts k6 para estudar como uma API se comporta sob carga.
- [Shopping Cart Simulator](https://github.com/guimotta11/Shopping-Cart-Simulator) — interface de carrinho de compras em HTML e CSS.
