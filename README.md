
## <img align="center" width="40px" src="https://hermes.digitalinnovation.one/assets/diome/logo-minimized.png"> Este repositório foi criado como parte dos estudos e desafios do **Santander Code Girls** - Explorando Workflowas Automatizados com AWS Step Functions


# AWS Step Functions: Orquestração de Fluxos de Trabalho Serverless

O AWS Step Functions é um serviço da Amazon que simplifica a coordenação de componentes de aplicações distribuídas e microsserviços usando fluxos de trabalho visuais. Ele atua como um orquestrador de processos, onde cada passo do fluxo é representado por um estado.

## Características Principais

* **Serverless:** Totalmente gerenciado pela AWS, eliminando a necessidade de gerenciar servidores.
* **Orquestração de Processos:** Permite definir a ordem de execução de serviços AWS em um fluxo.
* **Visual e Declarativo:** Os fluxos de trabalho são definidos visualmente ou usando a linguagem **Amazon States Language (ASL)**, baseada em JSON.
* **Resiliência Integrada:** Trata automaticamente de erros, novas tentativas (retries) e tratamento de exceções.

## Componentes Essenciais (Estados)

Os fluxos de trabalho são construídos conectando diferentes tipos de estados:

| Estado | Função Principal |
| :--- | :--- |
| **Task** | Executa uma unidade de trabalho (ex: invocar uma função AWS Lambda, chamar um serviço S3). |
| **Choice** | Adiciona lógica condicional (if/else) ao fluxo. |
| **Wait** | Pausa a execução por um tempo específico ou até uma data/hora. |
| **Parallel** | Executa múltiplas ramificações do fluxo simultaneamente. |
| **Map** | Repete uma sequência de etapas para cada item de um array de entrada (loop `for`). |
| **Pass** | Transfere dados para o próximo estado sem executar nenhuma lógica. |
| **Fail** | Encerra a execução com status de falha. |
| **Succeed** | Encerra a execução com status de sucesso. |

## Casos de Uso Comuns

* **Pipelines de Dados e ETL:** Gerenciar o fluxo de extração, transformação e carregamento de dados.
* **Processamento de Pedidos:** Orquestrar o fluxo de pedidos em e-commerce (pagamento, estoque, envio, notificação).
* **Microsserviços:** Coordenar múltiplas funções Lambda ou contêineres em uma transação de negócios.
* **Fluxos de Machine Learning:** Automatizar as etapas de coleta, treino, avaliação e implantação de modelos de IA.

## Vantagens para o Desenvolvedor

1.  **Menos Código de Orquestração:** Reduz a necessidade de escrever e manter código para gerenciar a lógica do fluxo, *retries* e *timeouts*.
2.  **Clareza e Manutenção:** O diagrama visual torna os fluxos de trabalho complexos fáceis de entender e depurar.
3.  **Escalabilidade:** Escala automaticamente para gerenciar milhares de execuções simultâneas.
   
---

## Fontes   
- [AWS Step Functions – Documentação Oficial](https://docs.aws.amazon.com/step-functions/)  
- [Guia de Início Rápido AWS Step Functions](https://aws.amazon.com/pt/step-functions/getting-started/)

 ### 🔗 Desafio proposto por [Digital Innovation One - DIO](https://www.dio.me/)
