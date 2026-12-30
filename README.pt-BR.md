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

## Projeto em destaque · Consulta de CEP no Android com AWS

Desenvolvi um aplicativo Android que permite entrar pelo Amazon Cognito e consultar endereços por CEP. O API Gateway encaminha as chamadas autenticadas à AWS Lambda, que consulta o DynamoDB antes de acionar o ViaCEP.

As 13 verificações de integração na AWS passaram. No Android 15, entrei pelo Cognito com PKCE e consultei o CEP `01001-000` duas vezes. A primeira resposta veio do ViaCEP e a segunda do cache do DynamoDB. O CloudWatch confirmou HTTP 200 nas duas consultas.

[README do repositório](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.pt-BR.md) · [Guia do laboratório](https://github.com/guimotta11/miniprojeto-mobile/blob/master/aws-lab/README.pt-BR.md) · [Resultados dos testes](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.pt-BR.md#validação) · [Teste no Android](https://github.com/guimotta11/miniprojeto-mobile/blob/master/README.pt-BR.md#teste-de-ponta-a-ponta-no-android) · [PR #1](https://github.com/guimotta11/miniprojeto-mobile/pull/1)

## Projeto em destaque · Shopping Cart Simulator na AWS

Transformei o [Shopping Cart Simulator](https://github.com/guimotta11/Shopping-Cart-Simulator) em uma aplicação serverless. O CloudFront entrega o site a partir de um bucket S3 privado. Os usuários fazem login pelo Cognito e o API Gateway valida os tokens de acesso. A Lambda calcula os preços e salva o carrinho de cada usuário no DynamoDB.

As 24 verificações de integração passaram. Depois de sair e entrar novamente, o carrinho mantinha os dois teclados mecânicos e o total de R$ 1.300,00. O CloudWatch correlacionou as 20 invocações da Lambda com as requisições da API nos testes automatizados e no navegador.

[README do repositório](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/README.pt-BR.md) · [Guia do laboratório](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/aws-lab/README.pt-BR.md) · [Resultados dos testes](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/README.pt-BR.md#resultados-dos-testes-na-aws) · [Evidências do navegador e do CloudWatch](https://github.com/guimotta11/Shopping-Cart-Simulator/blob/main/aws-lab/evidence/shopping-cart-pr1-validation.json) · [PR #1](https://github.com/guimotta11/Shopping-Cart-Simulator/pull/1)

## Projeto em destaque · Catálogo de cursos no AWS Fargate

Transformei o [projeto-site](https://github.com/guimotta11/projeto-site) em um catálogo de cursos, empacotei a aplicação com Nginx e armazenei as imagens no Amazon ECR. O Amazon ECS executa o catálogo no AWS Fargate. Um Application Load Balancer verifica a rota `/health` e encaminha o tráfego para tarefas saudáveis.

Implantei uma revisão que retornava HTTP 503 em `/health`. Após três falhas de tarefas, o ECS restaurou automaticamente a revisão 1. O rollback levou **16,589 segundos**. As 154 consultas ao catálogo durante o teste retornaram HTTP 200.

[README do repositório](https://github.com/guimotta11/projeto-site/blob/main/README.pt-BR.md) · [Guia do laboratório](https://github.com/guimotta11/projeto-site/blob/main/aws-lab/README.pt-BR.md) · [Resultados dos testes](https://github.com/guimotta11/projeto-site/blob/main/README.pt-BR.md#validação-na-aws) · [Evidências do rollback](https://github.com/guimotta11/projeto-site/blob/main/aws-lab/evidence/rollback.json) · [PR #1](https://github.com/guimotta11/projeto-site/pull/1)

## Projeto em destaque · Full HTML Showcase na AWS

Transformei o [Full-HTML-Showcase](https://github.com/guimotta11/Full-HTML-Showcase) em um site estático com origem privada no S3. O CloudFront entrega o HTML por HTTPS e uma CloudFront Function mapeia quatro URLs curtas para as páginas do projeto.

As três consultas repetidas a `/movies` foram atendidas pelo cache. Atualizei a página inicial, invalidei o cache e restaurei a versão anterior do S3. Após uma segunda invalidação, `/` e `/index.html` retornaram o conteúdo original byte a byte.

[README do repositório](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/README.pt-BR.md) · [Guia do laboratório](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/aws-lab/README.pt-BR.md) · [Resultados dos testes](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/README.pt-BR.md#resultados-dos-testes-na-aws) · [Evidências de cache e rollback](https://github.com/guimotta11/Full-HTML-Showcase/blob/main/aws-lab/evidence/showcase.json) · [PR #1](https://github.com/guimotta11/Full-HTML-Showcase/pull/1)
