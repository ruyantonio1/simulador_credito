# API de Simulação de Crédito - Hackathon

Esta é uma API desenvolvida em Java 17 com Spring Boot para simulação de empréstimos, implementando os sistemas de amortização SAC e PRICE.

## Funcionalidades

- Receber solicitações de simulação via JSON
- Consultar produtos no banco de dados
- Validar parâmetros de entrada
- Filtrar produtos adequados aos parâmetros
- Calcular amortização SAC e PRICE
- Persistir simulações no banco de dados
- Retornar resultados em JSON conforme modelo do desafio
- Endpoints para consulta de simulações com paginação
- Endpoint para simulações por produto/data com estatísticas
- Telemetria de volumes e tempos de resposta conforme modelo
- Documentação Swagger/OpenAPI
- Conformidade total com os modelos de resposta do desafio

## Tecnologias Utilizadas

- Java 17
- Spring Boot 3.1.5
- Spring Data JPA
- SQL Server 
- Maven
- Swagger/OpenAPI
- Docker

## Estrutura do Projeto

```
src/
├── main/
│   ├── java/com/hackathon/api/
│   │   ├── controller/     # Controllers REST
│   │   ├── service/        # Lógica de negócio
│   │   ├── repository/     # Acesso a dados
│   │   ├── model/          # Entidades JPA
│   │   ├── dto/            # Data Transfer Objects
│   │   ├── config/         # Configurações
│   │   └── util/           # Utilitários
│   └── resources/
│       ├── application.properties
│       └── data.sql        # Dados iniciais
```

## Como Executar

### Pré-requisitos
- Java 17+
- Maven 3.6+

### Execução Local

1. Clone o repositório
2. Execute o comando:
```bash
mvn spring-boot:run
```

### Execução com Docker

```bash
docker-compose up --build
```

## Endpoints da API

### Base URL: `http://localhost:8080/api`

### 1. Realizar Simulação
- **POST** `/simulacao`
- **Body:**
```json
{
  "valorDesejado": 900.00,
  "prazo": 5
}
```

### 2. Listar Todas as Simulações (com paginação)
- **GET** `/simulacoes?pagina=1&tamanho=200`
- **Resposta:** Formato paginado conforme modelo do desafio

### 3. Simulações por Produto e Data
- **GET** `/simulacoes/produto/{idProduto}/dia/{data}`
- **Exemplo:** `/simulacoes/produto/1/dia/2025-08-21`
- **Resposta:** Estatísticas agregadas conforme modelo do desafio

### 4. Telemetria
- **GET** `/telemetria`
- **Resposta:** Dados de telemetria conforme modelo do desafio

### 5. Health Check
- **GET** `/health`

## Documentação Swagger

Acesse: `http://localhost:8080/swagger-ui/index.html`

## Exemplo de Resposta da Simulação

```json
{
  "idSimulacao": 1,
  "codigoProduto": 1,
  "descricaoProduto": "Produto 1",
  "taxaJuros": 0.017900000,
  "resultadoSimulacao": {
    "tipos": [
      {
        "tipo": "SAC",
        "parcelas": [
          {
            "numero": 1,
            "valorAmortizacao": 180.00,
            "valorJuros": 16.11,
            "valorPrestacao": 196.11
          }
        ]
      },
      {
        "tipo": "PRICE",
        "parcelas": [
          {
            "numero": 1,
            "valorAmortizacao": 173.67,
            "valorJuros": 16.11,
            "valorPrestacao": 189.78
          }
        ]
      }
    ]
  }
}
```

## Produtos Pré-cadastrados

| ID | Nome | Taxa Juros | Prazo Min | Prazo Max | Valor Min | Valor Max |
|----|------|------------|-----------|-----------|-----------|-----------|
| 1 | Produto 1 | 1.79% | 0 | 24 | R$ 200,00 | R$ 10.000,00 |
| 2 | Produto 2 | 1.75% | 25 | 48 | R$ 10.001,00 | R$ 100.000,00 |
| 3 | Produto 3 | 1.82% | 49 | 96 | R$ 100.000,01 | R$ 1.000.000,00 |
| 4 | Produto 4 | 1.51% | 96 | ∞ | R$ 1.000.000,01 | ∞ |

## Banco de Dados

- **Produção:** SQL Server
- **URL:** `jdbc:sqlserver://dbhackathon.database.windows.net:1433;database=hack;encrypt=true;trustServerCertificate=false;hostNameInCertificate=*.database.windows.net;loginTimeout=30;`
- **Usuário:** `hack`
- **Senha:** `Password23`

## Telemetria

A API registra automaticamente:
- Volume de requisições por endpoint
- Tempo médio de resposta
- Dados acessíveis via `/api/telemetria`

## Arquitetura

A aplicação segue os princípios de Clean Architecture:
- **Controllers:** Recebem requisições HTTP
- **Services:** Contêm lógica de negócio
- **Repositories:** Acesso a dados
- **Models:** Entidades do domínio
- **DTOs:** Transferência de dados
- **Utils:** Cálculos de amortização

## Validações

- Valor desejado deve ser positivo
- Prazo deve ser positivo
- Produtos são filtrados automaticamente pelos parâmetros
- Cálculos precisos com BigDecimal

## Observações

- A API está configurada para aceitar CORS de qualquer origem
- Logs detalhados estão habilitados para desenvolvimento
- Telemetria é registrada automaticamente via interceptor
- Documentação Swagger gerada automaticamente

