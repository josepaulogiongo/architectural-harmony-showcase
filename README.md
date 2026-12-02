# Architectural Harmony — Plataforma & Portfólio de Arquitetura (Vitrine)

> **Repositório de Vitrine (Showcase)** — O código-fonte completo (Frontend e Backend `.NET 10`) permanece em repositórios privados para proteção de propriedade intelectual. Você pode explorar o protótipo interativo ao vivo no link abaixo.

- **Demo Interativa ao Vivo:** [https://prototipos.giongo.dev.br/arquitetura/](https://prototipos.giongo.dev.br/arquitetura/)
- **Hub do Ecossistema:** [https://giongo.dev.br](https://giongo.dev.br)

---

## Visão Geral

O **Architectural Harmony** é uma solução Full-Stack para estúdios de arquitetura residencial de alto padrão, combinando uma **vitrine editorial minimalista** para clientes finais com um **painel administrativo completo** conectado a uma API REST em **.NET 10** com **PostgreSQL**.

## Funcionalidades da Plataforma

### Vitrine Pública (`index.html`)
- Galeria dinâmica em grid assimétrico (Bento layout) sincronizada em tempo real com o painel administrativo.
- Filtros por categoria (`Todos`, `Residencial`, `Comercial`, `Institucional`, `Urbanismo`) e navegação com Scroll-Spy.
- Lightbox editorial com ficha técnica, carrossel de fotografias e ação **Projeto Similar** que pré-preenche o formulário de orçamento.
- Formulário de contato e solicitação de orçamento integrado ao painel de leads.

### Painel Administrativo (`login.html` & `dashboard.html`)
- Autenticação com suporte a JWT e acesso demonstrativo em 1 clique no modo protótipo.
- **Visão Geral:** métricas clicáveis, gráficos por categoria/status e preview de ordenação da vitrine.
- **Gestão de Projetos:** modos Lista e Grade, busca, filtros, reordenação da vitrine (`↑`/`↓`), mudança rápida de status e **Gerenciador de Fotos** (upload múltiplo com drag-and-drop e seleção de capa).
- **Orçamentos / CRM:** acompanhamento de status de leads, registro manual e resposta rápida.
- **Editor do Site:** edição ao vivo dos textos institucionais exibidos na vitrine.

## Arquitetura Full-Stack (Repositórios Privados)

```mermaid
flowchart LR
    FE["Frontend Editorial & Admin (HTML5 + Tailwind + JS Modular)"] -->|"REST API /api/v1 + JWT"| API["ArchitecturalHarmony.Api (.NET 10, Swagger, ResultExtensions)"]
    API --> APP["Application (CQRS / Mediator, FluentValidation, ValidationBehavior)"]
    APP --> DOM["Domain (Entities, Enums, Typed Errors, Interfaces)"]
    APP --> INFRA["Infrastructure (Dapper + Npgsql/PostgreSQL, JWT Auth, Local Storage)"]
    IT["IntegrationTesting (WebApplicationFactory + TestAuthHandler)"] -.-> API
```

### Destaques Técnicos do Backend (`.NET 10`)

- **Clean Architecture + DDD + CQRS:** separação estrita entre `Domain`, `Application`, `Infrastructure`, `Api` e `IntegrationTesting`.
- **Zero Exceções no Fluxo de Negócio:** uso de `Result<T, Error>` (`CSharpFunctionalExtensions`) com erros tipados (`ValidationError`, `NotFoundError`, `ConflictError`) convertidos automaticamente para HTTP `400`, `404` e `409`.
- **Pipeline de Validação Automática:** `ValidationBehavior` via `Mediator` executa validadores `FluentValidation` antes de qualquer Command/Query atingir o Handler.
- **Persistência Otimizada:** SQL puro com **Dapper** sobre **PostgreSQL** (`Npgsql`), paginação no servidor (`PagedResult<T>`) e `init.sql` estruturado para `users`, `categories`, `projects`, `images` e `contacts`.
- **Testes de Integração:** suíte dedicada utilizando `WebApplicationFactory` e autenticação de teste (`TestAuthHandler`).

## Stack Utilizada

- **Backend:** C# / .NET 10, ASP.NET Core, Mediator (CQRS), FluentValidation, CSharpFunctionalExtensions, Dapper, PostgreSQL, JWT Bearer, Swagger
- **Frontend:** HTML5, Tailwind CSS, JavaScript ES Modules, Design System customizado
- **Hospedagem da Demo:** Cloudflare (`prototipos.giongo.dev.br/arquitetura/`)

## Direitos Autorais

Copyright © 2026 José Paulo Giongo — **All Rights Reserved** ([LICENSE](./LICENSE)).
