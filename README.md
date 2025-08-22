# 📦 Sistema de Processamento de Pedidos

## 📌 Sobre o Projeto
Este projeto implementa um **sistema completo de processamento de pedidos** baseado em **arquitetura serverless** na AWS.
Foi desenvolvido durante a **Semana do Desenvolvedor AWS** da [Escola da Nuvem](https://escoladanuvem.org), integrando diversos serviços AWS para criar um pipeline robusto, escalável e resiliente.

A aplicação recebe pedidos **via API REST** e **upload de arquivos JSON**, valida os dados, publica eventos no **EventBridge**, processa-os através de funções **Lambda** e persiste os resultados no **Amazon DynamoDB**.
Além disso, o sistema implementa **rastreamento, notificações automáticas, tratamento de erros** via **Dead Letter Queues (DLQs)** e suporte a **operações adicionais** como **alteração** e **cancelamento** de pedidos.


## 🏗️ Arquitetura
![Arquitetura](docs/arch//arch.drawio.svg)

A arquitetura foi construída em 4 aulas progressivas, cada uma adicionando novas capacidades ao sistema:

## Aula 1: Ingestão de Pedidos via API
- **API Gateway** como endpoint REST para recebimento de pedidos
- **Lambda de pré-validação** para verificação inicial dos dados
- **SQS FIFO Queue** para garantir ordenação e desacoplamento
- **Lambda de validação** para processamento detalhado
- **EventBridge Custom Bus** para publicação de eventos

## Aula 2: Ingestão de Arquivos via S3
- **S3 Bucket** como data lake para recebimento de arquivos JSON
- **SQS Standard Queue** para notificações de novos arquivos
- **Lambda de validação de arquivos** para extração e transformação
- **DynamoDB** para rastreamento do histórico de processamento
- **SNS** para notificações de erro na validação

## Aula 3: Processamento Central e Persistência
- **EventBridge Rules** para roteamento de eventos
- **SQS Standard Queue** como buffer de processamento
- **Lambda de processamento** para lógica de negócios
- **DynamoDB** como banco principal de pedidos

## Aula 4: Fluxos Adicionais e Tratamento de Erros
- **Fluxos de cancelamento e alteração** de pedidos
- **DLQs (Dead Letter Queues)** para todas as filas
- **Lambdas especializadas** para operações específicas
- **Testes de resiliência** e tratamento de erros


## 🛠️ Tecnologias Utilizadas
<b>Linguagem:</b>

<img src="https://img.shields.io/badge/Python-3.12-3776AB?style=flat&logo=python&logoColor=white"/>

<b>Compute:</b>

<img src="https://img.shields.io/badge/AWS%20Lambda-FF9900?style=flat&logo=awslambda&logoColor=white"/>

<b>Integração:</b>

<img src="https://img.shields.io/badge/Amazon%20API%20Gateway-FF4F00?style=flat&logo=amazonapigateway&logoColor=white"/>
<img src="https://img.shields.io/badge/Amazon%20EventBridge-FF4F8B?style=flat&logo=amazoneventbridge&logoColor=white"/>
<img src="https://img.shields.io/badge/Amazon%20SQS%20(FIFO%20+%20Standard)-FF9900?style=flat&logo=amazonsqs&logoColor=white"/>
<img src="https://img.shields.io/badge/Amazon%20SNS-DD344C?style=flat&logo=amazonsns&logoColor=white"/>

<b>Armazenamento:</b>

<img src="https://img.shields.io/badge/Amazon%20S3-569A31?style=flat&logo=amazons3&logoColor=white"/>
<img src="https://img.shields.io/badge/Amazon%20DynamoDB-4053D6?style=flat&logo=amazondynamodb&logoColor=white"/>

<b>Segurança:</b>

<img src="https://img.shields.io/badge/AWS%20IAM-232F3E?style=flat&logo=amazonaws&logoColor=white"/>

<b>Monitoramento:</b>

<img src="https://img.shields.io/badge/Amazon%20CloudWatch-FF4F00?style=flat&logo=amazoncloudwatch&logoColor=white"/>



## 🧪 Testes Realizados

- ✅ **Envio de pedidos via API →** Lambda + SQS FIFO + EventBridge.
- ✅ **Upload de arquivos JSON no S3 →** SQS + Lambda + DynamoDB.
- ✅ **Persistência de pedidos** no DynamoDB.
- ✅ **Simulação de erros →** DLQs acionadas corretamente.
- ✅ **Eventos de cancelamento e alteração** funcionando com atualização em tempo real.

## 🔧 Como Executar o Projeto
###  Pré-requisitos
- Conta AWS com permissões adequadas.
- AWS CLI configurado.
- Python 3.9+ para desenvolvimento local.

###  Deployment
O projeto foi implementado manualmente via Console AWS seguindo a documentação detalhada das aulas, mas pode ser adaptado para Infrastructure as Code usando CloudFormation ou Terraform.

 Criação do Ponto de Entrada (Amazon API Gateway) 
![API Gateway](docs/screenshots/api-gateway.png)

Regras no EventBridge para alterar pedidos, cancelar pedidos e  rotear eventos de novos pedidos validados
![EventBridge](docs/screenshots/eventBridge.png)
 
Notificação de erro no arquivo da tabela DynamoDB
![DynamoDB](docs/screenshots/tableDynamoDB.png)

Log de notificação de erro no CloudWatch
![Log](docs/screenshots/erro-log.png)

Função Lambda acionada para simular a lógica de "processamento 
do pedido"
![Lambda](docs/screenshots/lambdaProcess.png)

Tabela DynamoDB principal para armazenamento de estado com detalhes 
dos pedidos processado e cancelado
![DynamoDB Principal](docs/screenshots/mainDB.png)
 
IAM Role para Lambdas de Alteração/Cancelamento
![IAM](docs/screenshots/iam.png)

Amazon SQS DLQ para cancelamento de pedidos
![SQS DLQ](docs/screenshots/dql-cancel.png)

Amazon SQS Queue para cancelamento de pedidos
![SQS Queue](docs/screenshots/SQSQueue.png)

Teste Forçado para DLQ
![Teste Forçado](docs/screenshots/iam.png)

Log com causa do erro para Teste Forçado 
![Log com erro](docs/screenshots/erro-log-test.png)

## 📊 Resultados Alcançados
- **Escalabilidade:** Utilização de arquitetura event-driven.
- **Alta Disponibilidade:** Totalmente gerenciado pela AWS.
- **Observabilidade:** Logs centralizados no CloudWatch.
- **Resiliência:** Uso de DLQs para tratamento de falhas.

---
Feito com ♥ por [Jezebel Guedes](https://www.linkedin.com/in/jezebel-guedes/) 👋 Entre em contato!