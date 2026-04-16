# VendaServicosProdutosApi

> API REST para gerenciamento de vendas de produtos e serviços em Lan House, com controle de estoque, auditoria, relatórios e notificações automáticas.

---

## Sumário

- [Sobre o Projeto](#sobre-o-projeto)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Arquitetura](#arquitetura)
- [Segurança](#segurança)
- [Funcionalidades](#funcionalidades)
- [Infraestrutura & DevOps](#infraestrutura--devops)
- [Como Executar](#como-executar)

---

## Sobre o Projeto

Sistema backend desenvolvido para uma Lan House, responsável por gerenciar vendas de produtos e serviços, controle de estoque, emissão de ordens de serviço, auditoria de operações e envio de alertas por e-mail. A API é consumida por um frontend dedicado e está em produção em ambiente VPS com pipeline CI/CD automatizado.

---

## Tecnologias Utilizadas

### Linguagem & Runtime

![Java](https://img.shields.io/badge/Java-21_LTS-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.4.6-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0.33-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose_3.9-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

---

### Módulos Spring Boot

| Módulo | Finalidade |
|---|---|
| `spring-boot-starter-web` | API REST |
| `spring-boot-starter-data-jpa` | Persistência de dados (ORM) |
| `spring-boot-starter-security` | Autenticação e autorização |
| `spring-boot-starter-validation` | Validação de dados (Bean Validation) |
| `spring-boot-starter-mail` | Envio de e-mails via SMTP |
| `spring-boot-starter-actuator` | Métricas e health check |

---

### Banco de Dados

| Tecnologia | Detalhe |
|---|---|
| **MySQL 8.0.33** | SGBD relacional principal |
| **Hibernate JPA** | ORM com DDL auto-update |
| **MySQL Connector/J** | Driver JDBC |

---

### Bibliotecas de Suporte

| Biblioteca | Versão | Finalidade |
|---|---|---|
| `com.auth0:java-jwt` | 4.4.0 | Geração e validação de tokens JWT |
| `springdoc-openapi` | 2.3.0 | Documentação Swagger / OpenAPI 3.0 |
| `opencsv` | 5.9 | Leitura e escrita de arquivos CSV |
| `lombok` | — | Redução de boilerplate (`@Data`, `@Builder`, `@Slf4j`) |
| `spring-dotenv` | 4.0.0 | Carregamento de variáveis de ambiente via `.env` |

---

## Arquitetura

O projeto segue uma arquitetura em **camadas (MVC)**, com separação clara de responsabilidades:

```
Controller  →  Service  →  Repository  →  Entity
                  ↕
               Mapper
                  ↕
                DTO (Request / Response)
```

### Padrões Aplicados

- **DTO Pattern** — separação entre dados internos e externos (Request/Response/Summary DTOs)
- **Mapper Pattern** — conversão entre Entidades e DTOs
- **Repository Pattern** — abstração de acesso a dados com Spring Data JPA
- **Builder Pattern** — via Lombok `@Builder`
- **Audit Logging** — rastreamento automático de operações via `@PrePersist` / `@PreUpdate`
- **Filter Pattern** — `JwtFilter` para validação de token em cada requisição

---

## Segurança

| Recurso | Detalhe |
|---|---|
| **Autenticação** | JWT (HMAC256) com expiração de 12 horas |
| **Senhas** | Criptografia BCrypt |
| **Sessão** | Stateless (sem estado no servidor) |
| **CSRF** | Desabilitado (padrão para APIs REST) |
| **CORS** | Configurado para domínios de produção |
| **Endpoints públicos** | Somente `/auth/generateToken` e rotas do Swagger |

---

## Funcionalidades

- Gestão de produtos e serviços com controle de estoque
- Ordens de venda com múltiplos itens (produto ou serviço)
- Gerenciamento de impressões e serviços (PrintService)
- Notificações e alertas de estoque mínimo por e-mail (Gmail SMTP)
- Paginação de resultados em todas as listagens
- Auditoria completa de operações (INSERT / UPDATE / DELETE) por usuário autenticado
- Relatórios diários e de vendas
- Documentação interativa via Swagger UI

---

## Infraestrutura & DevOps

```
GitHub ──push──▶ GitHub Actions ──build──▶ DockerHub ──deploy SSH──▶ VPS
                   (Maven 3)              (imagem Docker)          (187.77.x.x)
```

| Ferramenta | Uso |
|---|---|
| **Docker + Docker Compose 3.9** | Orquestração dos containers (MySQL + Spring Boot) |
| **GitHub Actions** | CI/CD — build, push e deploy automático na branch `preprod` |
| **DockerHub** | Registry das imagens Docker |
| **Maven 3** | Build e gestão de dependências |
| **Prometheus** | Coleta de métricas da aplicação |
| **Grafana** | Dashboards de monitoramento pré-configurados |
| **Amazon Corretto 21** | Runtime Java utilizado na imagem Docker |

---

## Como Executar

### Pré-requisitos

- Docker e Docker Compose instalados
- Arquivo `.env` configurado na raiz do projeto

### Variáveis de Ambiente (`.env`)

```env
DB_HOST=mysql-db
DB_PORT=3306
DB_USERNAME=seu_usuario
DB_PASSWORD=sua_senha
JWT_SECRET=sua_chave_secreta
MAIL_USERNAME=seu_email@gmail.com
MAIL_PASSWORD=sua_senha_de_app
```

### Subindo a aplicação

```bash
docker-compose up -d
```

A API estará disponível em `http://localhost:8080`

Documentação Swagger: `http://localhost:8080/swagger-ui/index.html`

---

> Desenvolvido por **Eduardo** — projeto em produção na Arena Games Lan House.
