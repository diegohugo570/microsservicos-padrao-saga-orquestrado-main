# 🧩 Microsserviços com Padrão Saga Orquestrado

Projeto que demonstra a implementação de uma arquitetura de **microsserviços utilizando o padrão Saga Orquestrado**, garantindo consistência de dados em transações distribuídas.

O sistema simula um fluxo de negócio onde múltiplos serviços independentes participam de uma transação coordenada por um **orquestrador central**.

---

## 🧠 Conceitos Abordados

- 🧩 Arquitetura de microsserviços  
- 🔄 Transações distribuídas  
- 🎯 Padrão Saga (Orquestrado)  
- 🧠 Orquestração centralizada  
- 🔁 Compensação de transações  
- 📡 Comunicação entre serviços  

---

## 🚀 Tecnologias Utilizadas

### 🔙 Backend
- Java 17+  
- Spring Boot  
- Spring Cloud  

### 🧠 Arquitetura
- Saga Pattern (Orquestrado)  
- API REST  
- Comunicação síncrona e/ou assíncrona  

### 📦 Infraestrutura
- Docker  
- Docker Compose  
- Banco de dados (H2 / PostgreSQL / MySQL)  

### 📡 Comunicação
- REST APIs  
- Mensageria (Kafka / RabbitMQ) *(dependendo da implementação)*  

---

## ⚙️ Como Rodar o Projeto Localmente

### 1️⃣ Clonar o Repositório

```bash
git clone <url-do-repositorio>
cd microsservicos-padrao-saga-orquestrado-main
```
2️⃣ Subir Ambiente com Docker
```
docker-compose up --build
```
Isso irá subir:

- Microsserviços
- Orquestrador
- Banco de dados
- (Opcional) Broker de mensagens

3️⃣ Acessar Serviços

Cada serviço estará disponível em portas diferentes, por exemplo:

- Orquestrador → http://localhost:8080
- Serviço A → http://localhost:8081
- Serviço B → http://localhost:8082

🔄 Como Funciona o Padrão Saga Orquestrado

- Cliente
   
   ↓

- Orquestrador (Saga Manager)

   ↓
   
- Serviço A → OK

   ↓
   
- Serviço B → FALHA

   ↓
   
- Orquestrador executa compensação

   ↓
   
- Serviço A (rollback)

---

📡 Fluxo de Execução

- Cliente inicia requisição
- Orquestrador coordena a Saga
- Cada serviço executa sua operação
- Se tudo der certo → commit final
- Se falhar → execução de compensações

---

📦 Microsserviços Envolvidos

- 🧾 Serviço de Pedido (Order)

- 💳 Serviço de Pagamento (Payment)

- 📦 Serviço de Estoque (Inventory)

- 🎯 Orquestrador (Saga Manager)

- (nomes podem variar conforme implementação)

---

🏗️ Estrutura do Projeto
```
.
├── orchestrator/
├── order-service/
├── payment-service/
├── inventory-service/
├── docker-compose.yml
└── README.md
```

---

🧠 Decisões Técnicas

- Uso do Saga Orquestrado para centralizar controle de transações
- Separação clara entre serviços independentes
- Implementação de ações compensatórias para rollback
- Uso de Docker Compose para facilitar execução local
- Arquitetura preparada para escalar horizontalmente

---

📦 Funcionalidades Implementadas

- 🔄 Transações distribuídas
- 🧠 Orquestração centralizada
- 🔁 Compensação automática
- 📡 Comunicação entre serviços
- 📦 Deploy containerizado
- 🐳 Docker

---

Subir Ambiente
```
docker-compose up --build
```
Parar Ambiente
```
docker-compose down
```

---

🚀 Deploy

- Kubernetes (Recomendado)
- Deploy de cada serviço como Pod
- Uso de API Gateway
- Orquestrador como serviço central

---

🔐 Boas Práticas
Idempotência nas operações
Logs distribuídos
Observabilidade (tracing)
Timeout e retry
Circuit breaker

📈 Possíveis Evoluções

- 📊 Observabilidade com Zipkin / Jaeger
- ⚡ Resiliência com Resilience4j
- 🌐 API Gateway (Spring Cloud Gateway)
- 🔐 Autenticação com OAuth2 / JWT
- ☸️ Deploy completo em Kubernetes

---

🎯 Objetivo do Projeto

- Demonstrar o padrão Saga na prática
- Resolver problemas de consistência em microsserviços
- Criar base para sistemas distribuídos robustos
- Evoluir para arquitetura enterprise

---

📚 Referências

- https://microservices.io/patterns/data/saga.html
- https://spring.io/projects/spring-boot
- https://spring.io/projects/spring-cloud
---
