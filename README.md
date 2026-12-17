# 🥤 Indústria de Bebidas — API REST de Almoxarifado

API REST em **Java + Spring Boot** para controle de almoxarifado de uma indústria de bebidas (refrigerantes, sucos e energéticos). Substitui planilhas e papel por um sistema com autenticação, cadastros, controle de estoque, histórico de movimentações e alertas de quantidade crítica.

> Projeto Integrador — Módulo 2 · Curso Técnico em Desenvolvimento de Sistemas · SENAI Lauro de Freitas · Disciplina: Programação de Aplicativos

## 👥 Equipe

- André Ribeiro — [@andrebezer](https://github.com/andrebezer)
- Matheus Veloso — [@matheusvm10](https://github.com/matheusvm10)
- Guilherme Gomes — [@Guilherme Gomes](https://github.com/guilherme-gomes-dev)
- Gustavo Ferreira
- Kayode
- Carlos Rios

## 🎯 Sobre o projeto

A empresa contratante dividiu a solução entre duas fornecedoras: a primeira desenvolveu as telas web; nossa equipe ficou responsável **exclusivamente** pela API REST, pelas regras de negócio e pela integração com o banco de dados. O front-end consome as URLs, métodos e JSONs definidos no *Contrato Técnico da API REST*.

## 🛠️ Tecnologias

| Área | Tecnologia |
| --- | --- |
| Linguagem | Java 17 |
| Framework | Spring Boot 3.3.5 (Web, Data JPA, Security, Validation) |
| Persistência | Hibernate / JPA + MySQL |
| Segurança | JWT (jjwt 0.12.6) + senhas com hash BCrypt |
| Build | Maven |
| Testes manuais | Postman |

## 🏗️ Arquitetura

Organização em camadas, dentro de `br.com.senai.bebidas`:

```
controller/   Endpoints REST
service/      Regras de negócio e transações
repository/   Acesso a dados (Spring Data JPA)
entity/       Entidades JPA
dto/          Objetos de requisição e resposta
security/     Filtro JWT, serviço de token e tratamento de 401
config/       Configuração do Spring Security e CORS
exception/    Exceções de negócio e handler global de erros
enums/        TipoMovimentacao (ENTRADA/SAIDA) e UnidadeMedida (UN/KG/L)
```

## 📋 Funcionalidades

- **Usuários e autenticação:** cadastro público, login com JWT, usuário logado (`/me`), inativação e reativação
- **Setores e fornecedores:** CRUD com inativação
- **Insumos:** CRUD, pesquisa parcial por nome (ignora maiúsculas/minúsculas) com ordenação alfabética e consulta de saldo
- **Movimentações:** ENTRADA e SAÍDA em endpoint único, com filtros por período, insumo, setor, usuário e tipo
- **Alertas:** insumos ativos com `quantidadeAtual <= estoqueMinimo`

## 📏 Regras de negócio em destaque

| Regra | Onde / como é tratada |
| --- | --- |
| **RN-03** — sem saldo negativo, nem com retiradas simultâneas | `InsumoRepository.findByIdWithLock` usa **lock pessimista** (`PESSIMISTIC_WRITE`), serializando movimentações no mesmo insumo |
| **RN-04** — histórico e saldo em uma única transação | `MovimentacaoService` com `@Transactional` |
| **RN-12** — alerta de quantidade crítica | `quantidadeAtual <= estoqueMinimo`, somente insumos ativos (`/api/alertas/estoque`) |
| **RN-07** — movimentações imutáveis | Não existem endpoints de edição ou exclusão de histórico |
| **RN-09** — inativos consultáveis por ID | Listagens mostram ativos por padrão; use `?ativo=todos` para ver todos |
| **RN-14** — rotas protegidas | Apenas `POST /api/usuarios` e `POST /api/auth/login` são públicas |

As demais regras (RN-01 a RN-16) estão descritas no enunciado, em [`docs/`](docs/).

## 🔌 Endpoints (26)

| Módulo | Método e rota |
| --- | --- |
| Auth | `POST /api/auth/login` |
| Usuários | `POST /api/usuarios` · `GET /api/usuarios/me` · `GET /api/usuarios` · `GET /api/usuarios/{id}` · `PUT /api/usuarios/{id}` · `DELETE /api/usuarios/{id}` |
| Setores | `POST` · `GET` · `GET /{id}` · `PUT /{id}` · `DELETE /{id}` em `/api/setores` |
| Fornecedores | `POST` · `GET` · `GET /{id}` · `PUT /{id}` · `DELETE /{id}` em `/api/fornecedores` |
| Insumos | `POST` · `GET` (filtros `nome`, `ativo`) · `GET /{id}` · `PUT /{id}` · `DELETE /{id}` em `/api/insumos` |
| Movimentações | `POST` · `GET` (filtros `insumoId`, `setorId`, `usuarioId`, `tipo`, `dataInicio`, `dataFim`) · `GET /{id}` em `/api/movimentacoes` |
| Alertas | `GET /api/alertas/estoque` |

Formatos de JSON, códigos de status e demais detalhes estão no *Contrato Técnico da API REST* (pasta `docs/`).

## 🚀 Como executar

### Pré-requisitos

- JDK 17
- Maven 3.9+ (ou o wrapper do projeto, se houver)
- MySQL 8+

### 1. Banco de dados

Crie o banco `bebidas_db` e execute o script SQL da equipe (DDL e dados de demonstração) que está em `docs/`.

> O projeto usa `spring.jpa.hibernate.ddl-auto=validate`: o Hibernate **não cria** as tabelas, apenas valida o schema. Rode o script antes de subir a aplicação.

### 2. Variáveis de ambiente

| Variável | Descrição | Padrão |
| --- | --- | --- |
| `DB_USERNAME` | Usuário do MySQL | `root` |
| `DB_PASSWORD` | Senha do MySQL | _(vazia)_ |
| `JWT_SECRET` | Chave de assinatura do JWT | valor de desenvolvimento |

Os valores padrão servem apenas para desenvolvimento local. Em qualquer outro ambiente, defina `JWT_SECRET` com uma chave própria.

### 3. Subir a API

```bash
mvn spring-boot:run
```

A API fica disponível em `http://localhost:8080`.

## 🧪 Como testar

1. Importe a coleção Postman de `docs/` (26 requisições).
2. Crie um usuário com `POST /api/usuarios`.
3. Faça login em `POST /api/auth/login` e copie o token.
4. Envie o token nas demais requisições:

```
Authorization: Bearer <token>
```

O token expira em 1 hora. Sem token válido, as rotas protegidas retornam `401`.

## 📚 Documentação

Na pasta [`docs/`](docs/):

- Enunciado do Projeto Integrador
- Contrato Técnico da API REST
- Documento técnico (ferramentas, versões, banco e arquitetura)
- Coleção Postman e relatório de testes

## 📄 Licença

Projeto acadêmico, desenvolvido para fins educacionais.
