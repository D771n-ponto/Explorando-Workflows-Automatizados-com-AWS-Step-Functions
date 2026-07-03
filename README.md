
# 🔀 Explorando Workflows Automatizados com AWS Step Functions

Este repositório contém a documentação de aprendizado e insights práticos adquiridos durante o laboratório da DIO focado em orquestração de microsserviços utilizando o **AWS Step Functions** e o **AWS Lambda**.

---

## 🚀 O que é o AWS Step Functions?

O AWS Step Functions é um orquestrador de fluxos de trabalho *serverless* baseado em **Máquinas de Estados** (State Machines). Ele permite que você conecte diversos serviços da AWS (como funções Lambda, bancos de dados DynamoDB e filas SQS) em etapas lógicas e sequenciais, tratando erros, retentativas e bifurcações de maneira visual e automatizada.

### 🔑 Componentes de um Workflow:
* **Estados (States):** Elementos individuais do fluxo que realizam tarefas (`Task`), tomam decisões (`Choice`), aguardam um tempo (`Wait`) ou finalizam o processo (`Succeed`/`Fail`).
* **ASL (Amazon States Language):** Linguagem estruturada em formato JSON utilizada para definir graficamente as transições e regras de cada etapa da máquina de estados.

---

## 🗺️ Arquitetura de um Fluxo de Trabalho Automatizado

Durante o laboratório, exploramos como criar e validar workflows inteligentes estruturados em módulos fundamentais:


<img width="453" height="575" alt="image" src="https://github.com/user-attachments/assets/f98f5089-28d5-4cd7-97e7-e3ee84365301" />



### 1. Conhecendo o AWS Step Functions e seus Benefícios
* **Visualização em Tempo Real:** Facilidade para monitorar visualmente o caminho exato que uma requisição fez e identificar em qual etapa ocorreu um erro.
* **Isolamento de Lógica:** A aplicação não precisa gerenciar tentativas de reconexão ou fluxos complexos de `try/catch` no código, a própria infraestrutura de nuvem cuida disso.

### 2. Validações e Tratamento de Erros
* Implementação de estados do tipo `Choice` (Escolha) para direcionar o comportamento do sistema dinamicamente baseado nos dados de entrada (*inputs*).
* Configuração de políticas de **Retry** (tentar novamente em caso de instabilidade na rede) e **Catch** (capturar o erro e enviar para uma rota alternativa de segurança).

### 3. Integração com AWS Lambda
O verdadeiro poder do Step Functions surge ao usá-lo para coordenar funções **AWS Lambda** (funções focadas em executar trechos de código específicos sem gerenciar servidores):
* Uma função Lambda realiza um processamento focado (ex: validar um pagamento ou processar uma imagem).
* O Step Functions coleta o retorno dessa Lambda (*output*) e define se o fluxo avança para a próxima tarefa ou ativa um gatilho de alerta.

---

## 💡 Principais Insights e Aprendizados

* **Orquestração vs Coreografia:** Ficou claro que, para sistemas complexos com muitas dependências, ter um "maestro" centralizado (Step Functions) gerenciando o estado global é muito mais seguro do que deixar os microsserviços conversando soltos entre si sem controle central.
* **Resiliência Serverless:** A combinação de Lambda com Step Functions reduz drasticamente o custo operacional (você só paga pelos segundos em que o fluxo está sendo processado) e escala infinitamente de forma nativa.

---

## 🛠️ Tecnologias Exploradas
* **AWS Step Functions** (Orquestração e Máquinas de Estados)
* **AWS Lambda** (Computação Serverless orientada a eventos)
* **Amazon States Language (ASL)** para modelagem de processos
* **JSON** para troca de dados entre estados
