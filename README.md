# 🔄 TechCycle - Integração de Sistemas API

API backend baseada em microserviços para o ecossistema TechCycle, desenvolvida com Spring Boot e arquitetura de microsserviços usando Spring Cloud.

## Telas

![Eureka com gateway e os quatro microsserviços registrados](docs/screenshots/techcycle-eureka.webp)
*Eureka com gateway e os quatro microsserviços registrados*

![Kafdrop mostrando o tópico de notificações no Kafka](docs/screenshots/techcycle-kafdrop.webp)
*Kafdrop mostrando o tópico de notificações no Kafka*

## 📋 Sobre o Projeto

Este repositório contém a implementação backend do TechCycle, uma plataforma de reciclagem de equipamentos eletrônicos. A arquitetura é baseada em microserviços independentes que se comunicam através de um API Gateway e utilizam Apache Kafka para mensageria assíncrona.

## 🏗️ Arquitetura

O projeto segue uma arquitetura de microserviços com os seguintes componentes:

```
┌─────────────────────────────────────────────────────────────┐
│                    API Gateway (Port: 8080)                  │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────┼──────────────────────────────────┐
│                 Eureka Server (Service Discovery)            │
└──────────────────────────┬──────────────────────────────────┘
                           │
        ┌──────────────────┼──────────────────────────┐
        │                  │                          │
┌───────▼────────┐  ┌─────▼──────┐  ┌───────────────▼────────┐
│  PontosColeta  │  │ Recompensas│  │    Marketplace         │
│  Microservice  │  │ Microservice│  │    Microservice        │
└────────┬───────┘  └──────┬─────┘  └───────────┬────────────┘
         │                 │                     │
         └─────────────────┼─────────────────────┘
                           │
                    ┌──────▼──────┐
                    │    Kafka    │
                    │   Message   │
                    │   Broker    │
                    └──────┬──────┘
                           │
                  ┌────────▼──────────┐
                  │   Notificacao     │
                  │   Microservice    │
                  └───────────────────┘
```

## 🧩 Microserviços

### 1. **Eureka Server** 
- **Porta**: 8761
- **Função**: Service Discovery e registro de microserviços
- **Tecnologia**: Spring Cloud Netflix Eureka

### 2. **API Gateway**
- **Porta**: 8080
- **Função**: Ponto de entrada único para todos os microserviços
- **Tecnologia**: Spring Cloud Gateway

### 3. **Pontos de Coleta**
- **Função**: Gerenciamento de pontos de coleta de equipamentos eletrônicos
- **Features**:
  - CRUD de pontos de coleta
  - Gerenciamento de itens coletados
  - Integração com Kafka para notificações

### 4. **Recompensas**
- **Função**: Sistema de recompensas para usuários
- **Features**:
  - Gerenciamento de pontos
  - Histórico de recompensas
  - Troca de pontos por benefícios

### 5. **Marketplace**
- **Função**: Anúncios de equipamentos para venda/doação
- **Features**:
  - Publicação de anúncios
  - Busca de anúncios
  - Upload de imagens
  - Notificações via Kafka

### 6. **Notificações**
- **Função**: Consumidor de mensagens e gerenciamento de notificações
- **Features**:
  - Consumo de mensagens Kafka
  - Armazenamento de notificações
  - API para consulta de notificações

## 🚀 Tecnologias Utilizadas

- **Java 17+**
- **Spring Boot 3.x**
- **Spring Cloud** (Eureka, Gateway)
- **Apache Kafka** - Mensageria assíncrona
- **Zookeeper** - Coordenação do Kafka
- **Kafdrop** - Interface web para monitoramento do Kafka
- **Docker & Docker Compose** - Containerização
- **JPA/Hibernate** - ORM
- **Maven** - Gerenciamento de dependências
- **Lombok** - Redução de boilerplate

## 📋 Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- Java JDK 17 ou superior
- Maven 3.6+
- Docker e Docker Compose
- Git

## 🔧 Instalação e Configuração

### 1. Clone o repositório

```bash
git clone https://github.com/JonasHenriqueDev/techcycle-integracao-sistemas-api.git
cd techcycle-integracao-sistemas-api
```

### 2. Inicie os serviços de infraestrutura (Kafka, Zookeeper, Kafdrop)

```bash
docker-compose up -d
```

Isso iniciará:
- **Zookeeper** na porta 2181
- **Kafka** na porta 9092
- **Kafdrop** (UI do Kafka) na porta 19000

### 3. Compile todos os microserviços

```bash
# Compilar todos os projetos
mvn clean install
```

### 4. Inicie os microserviços na ordem

**Ordem de inicialização recomendada:**

1. **Eureka Server** (aguarde estar totalmente iniciado)
```bash
cd EurekaServerTechCycle
mvn spring-boot:run
```

2. **API Gateway**
```bash
cd Techcycle-gateway
mvn spring-boot:run
```

3. **Microserviços de negócio** (podem ser iniciados em paralelo)
```bash
# Terminal 1
cd PontosDeColeta
mvn spring-boot:run

# Terminal 2
cd Recompensas
mvn spring-boot:run

# Terminal 3
cd Marketplace
mvn spring-boot:run

# Terminal 4
cd Notificacao
mvn spring-boot:run
```

## 🔗 Endpoints Principais

### Via API Gateway (localhost:8080)

#### Pontos de Coleta
```
GET    /pontos-coleta              - Listar todos os pontos
GET    /pontos-coleta/{id}         - Buscar ponto específico
POST   /pontos-coleta              - Criar novo ponto
PUT    /pontos-coleta/{id}         - Atualizar ponto
DELETE /pontos-coleta/{id}         - Deletar ponto
```

#### Marketplace
```
GET    /anuncios                   - Listar todos os anúncios
GET    /anuncios/buscar?nome=      - Buscar anúncios por nome
GET    /anuncios/{id}              - Buscar anúncio específico
POST   /anuncios                   - Criar novo anúncio
```

#### Recompensas
```
GET    /recompensas                - Listar recompensas
POST   /recompensas                - Criar nova recompensa
```

#### Notificações
```
GET    /last-message               - Obter última mensagem
GET    /consume-all                - Obter todas as notificações
```

## 🐳 Docker Compose

O arquivo `docker-compose.yml` configura a infraestrutura necessária:

```yaml
services:
  - zookeeper: Coordenação do Kafka
  - kafka: Message broker
  - kafdrop: Interface web para visualização (http://localhost:19000)
```

### Comandos Docker Úteis

```bash
# Iniciar servi��os
docker-compose up -d

# Ver logs
docker-compose logs -f

# Parar serviços
docker-compose down

# Parar e remover volumes
docker-compose down -v
```

## 📊 Monitoramento

- **Eureka Dashboard**: http://localhost:8761
- **Kafdrop (Kafka UI)**: http://localhost:19000

## 📂 Estrutura do Projeto

```
techcycle-integracao-sistemas-api/
├── EurekaServerTechCycle/       # Service Discovery
├── Techcycle-gateway/           # API Gateway
├── PontosDeColeta/              # Microserviço de Pontos de Coleta
├── Recompensas/                 # Microserviço de Recompensas
├── Marketplace/                 # Microserviço de Marketplace
├── Notificacao/                 # Microserviço de Notificações
└── docker-compose.yml           # Configuração Docker
```

Cada microserviço segue a estrutura padrão Spring Boot:
```
Microservice/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── br/upe/is/
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── domain/
│   │   │       ├── repository/
│   │   │       └── Application.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
└── pom.xml
```

## 🧪 Testes

Execute os testes de cada microserviço:

```bash
# Testar todos os módulos
mvn test

# Testar um microserviço específico
cd <nome-do-microservico>
mvn test
```

## 🔐 Configuração

Cada microserviço possui seu arquivo `application.properties` com configurações específicas:

- Porta do servidor
- Configuração do Eureka Client
- Configuração do Kafka
- Conexão com banco de dados

## 📝 Convenções de Código

- Utilize Lombok para reduzir boilerplate
- Siga os padrões REST para APIs
- Implemente tratamento de exceções adequado
- Documente endpoints complexos

## 🐛 Troubleshooting

### Eureka Server não encontra microserviços
- Verifique se o Eureka Server está rodando na porta 8761
- Confirme as configurações de `eureka.client.serviceUrl.defaultZone`

### Kafka não conecta
- Certifique-se de que o Docker Compose está rodando
- Verifique se as portas 9092 e 2181 estão disponíveis

### Erro de porta já em uso
- Identifique o processo: `lsof -i :PORTA`
- Encerre o processo ou altere a porta no `application.properties`

## 👨‍💻 Autores

**Jonas Henrique**
- GitHub: [@JonasHenriqueDev](https://github.com/JonasHenriqueDev)

## 🔗 Repositórios Relacionados

- [TechCycle Mobile App](https://github.com/JonasHenriqueDev/TechCycle) - Aplicativo Flutter

---

🌱 **Desenvolvido com ♥ para um planeta mais sustentável**
