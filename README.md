# Bucks - Organizador de Finanças Pessoais

O **Bucks** é uma API REST desenvolvida para facilitar o controle financeiro pessoal. O projeto permite o registro de transações (receitas e despesas) e utiliza um banco de dados relacional para persistência segura.

Este projeto foi construído focando em boas práticas de arquitetura em camadas e facilidade de deploy

## Tecnologias Utilizadas

* **Java 21**
* **Spring Boot 3**
* **Spring Data JPA** (Persistência de dados)
* **PostgreSQL** (Banco de dados relacional)
* **Docker & Docker Compose** (Containerização)
* **Lombok** (Produtividade e código limpo)
* **Maven** (Gerenciamento de dependências)

## Como rodar o projeto

### Pré-requisitos
* **Docker Desktop**
* **JDK 21**

### Passo a Passo

1. **Clonar o repositório:**
   ```bash
   git clone [https://github.com/SEU_USUARIO/bucks.git](https://github.com/SEU_USUARIO/bucks.git)
   cd bucks
   
2. docker-compose up -d

3. ./mvnw spring-boot:run

4. API disponível em http://localhost:8080.
