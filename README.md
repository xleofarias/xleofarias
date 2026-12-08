
# Leonardo Farias das Neves

**SQL Developer | .NET Backend Development | Database Performance**

[LinkedIn](https://www.linkedin.com/in/leonardo-farias-neves/) · [E-mail](mailto:leonardo.fariasnt@gmail.com)

[🇧🇷 Português](#português) | [🇺🇸 English](#english)

---

# Português

## Sobre mim

Sou desenvolvedor SQL Server Pleno, com experiência em sistemas corporativos ERP, WMS e TMS.

Atuo na implementação de regras de negócio, otimização de consultas e índices, investigação de incidentes em produção e desenvolvimento de ferramentas para automação de processos.

Minha experiência anterior com C# e .NET em sistemas logísticos contribuiu para meu interesse pela relação entre aplicações, bancos de dados e arquitetura de software.

Nos meus projetos pessoais, procuro investigar problemas técnicos, comparar alternativas, medir resultados e compreender os impactos das decisões de engenharia.

## Áreas de atuação

- SQL Server, T-SQL e Database Performance.
- Desenvolvimento backend com C# e .NET.
- Modelagem de dados e regras de negócio.
- Automação de processos e produtividade de desenvolvimento.
- Investigação de incidentes e troubleshooting.
- Desenvolvimento de software assistido por inteligência artificial.

## Projetos em destaque

### [ProdutosAPI](https://github.com/xleofarias/ProdutosAPI)

Laboratório de engenharia backend, arquitetura orientada a eventos, infraestrutura cloud e performance de aplicações.

Principais experiências:

- Cache distribuído com Redis e invalidação por versionamento de chaves.
- Processamento assíncrono com MassTransit e Azure Service Bus.
- Migração de infraestrutura para Azure.
- CI/CD com GitHub Actions e autenticação OIDC.
- Análise de custos, latência e consistência.
- Benchmark de estratégias de paginação.

#### Performance Benchmark

Experimento local com 100 mil produtos, utilizando k6 e cache desativado.

| Estratégia | Latência p95 |
|---|---:|
| Offset profundo | 136,65 ms |
| Keyset pagination | 12,12 ms |

**Redução de aproximadamente 91,1% na latência p95 entre os endpoints avaliados.**

O experimento considera os contratos reais dos endpoints, incluindo diferenças na contagem de registros, e não apenas a execução isolada das consultas SQL.

[Metodologia e resultados completos](https://github.com/xleofarias/ProdutosAPI/blob/master/docs/PERFORMANCE.md)

### [Asynchronous Report Generator](https://github.com/xleofarias/SistemaRelatorios)

Projeto que explora o padrão Asynchronous Request-Reply para processamento de tarefas em segundo plano.

- Recebimento de solicitações via REST API.
- Retorno HTTP 202 Accepted.
- Comunicação assíncrona entre API e Worker.
- Acompanhamento do estado das solicitações.
- Persistência e execução em contêineres.

**Stack:** ASP.NET Core, RabbitMQ, MassTransit, PostgreSQL e Docker.

## AI-Assisted Software Engineering

Utilizo inteligência artificial como ferramenta de aprendizado, planejamento, desenvolvimento e revisão de software.

Experimento diferentes metodologias de trabalho com ChatGPT e Codex:

- Desenvolvimento manual com IA como mentora técnica.
- Desenvolvimento assistido por múltiplos agentes.
- Divisão de responsabilidades e delegação de tarefas.
- Organização e transferência de contexto.
- Revisão de código e validação de entregas.
- Controle de escopo e complexidade.

Busco compreender os benefícios, riscos e limitações dessas abordagens, mantendo a responsabilidade humana pelas decisões técnicas.

## Tecnologias

| Área | Tecnologias |
|---|---|
| Database | SQL Server, T-SQL, PostgreSQL |
| Backend | C#, .NET, ASP.NET Core, EF Core, ADO.NET |
| Messaging & Cache | RabbitMQ, Azure Service Bus, MassTransit, Redis |
| Cloud & DevOps | Azure, Docker, GitHub Actions |
| Automation | Python |
| Testing & Benchmarking | xUnit, Moq, k6 |

## Atualmente estudando e explorando

- Database Lifecycle Management (DLM) — gerenciamento e evolução de bancos de dados.
- Schema Drift — identificação e investigação de divergências entre ambientes.
- Database DevOps — versionamento e automação de alterações em bancos de dados.
- Arquitetura e confiabilidade de sistemas distribuídos.
- Agentic Development — desenvolvimento de software com agentes de IA.
- Modelagem de sistemas financeiros através do [LedgerAPI](https://github.com/xleofarias/LedgerAPI), projeto em desenvolvimento.

## Minha abordagem de engenharia

**Understand → Build → Measure → Validate → Document**

Acredito que compreender um problema, investigar alternativas e validar resultados são partes fundamentais do desenvolvimento de software.

## Formação

Análise e Desenvolvimento de Sistemas — UNISANTA.

Nas horas livres, também desenvolvo jogos e experimento novas tecnologias.

[Voltar ao início](#leonardo-farias-das-neves)

---

# English

## About Me

I am a mid-level SQL Server Developer with experience in enterprise ERP, WMS, and TMS systems.

My work involves implementing business rules, optimizing queries and indexes, investigating production incidents, and developing tools to automate processes.

My previous experience with C# and .NET in logistics systems contributed to my interest in the relationship between applications, databases, and software architecture.

In my personal projects, I aim to investigate technical problems, compare alternatives, measure results, and understand the impact of engineering decisions.

## Areas of Focus

- SQL Server, T-SQL, and database performance.
- Backend development with C# and .NET.
- Data modeling and business rules.
- Process automation and developer productivity.
- Incident investigation and troubleshooting.
- AI-assisted software development.

## Featured Projects

### [ProdutosAPI](https://github.com/xleofarias/ProdutosAPI)

A backend engineering lab focused on event-driven architecture, cloud infrastructure, and application performance.

Key experiences:

- Distributed caching with Redis and version-based cache invalidation.
- Asynchronous processing with MassTransit and Azure Service Bus.
- Infrastructure migration to Azure.
- CI/CD with GitHub Actions and OIDC authentication.
- Analysis of costs, latency, and consistency.
- Benchmarking different pagination strategies.

#### Performance Benchmark

A local experiment with 100,000 products, using k6 with caching disabled.

| Strategy | p95 Latency |
|---|---:|
| Deep offset pagination | 136.65 ms |
| Keyset pagination | 12.12 ms |

**Approximately 91.1% lower p95 latency between the evaluated endpoints.**

The experiment considers the actual endpoint contracts, including differences in record counting, rather than isolated SQL query execution alone.

[Full methodology and results](https://github.com/xleofarias/ProdutosAPI/blob/master/docs/PERFORMANCE.md)

### [Asynchronous Report Generator](https://github.com/xleofarias/SistemaRelatorios)

A project exploring the Asynchronous Request-Reply pattern for background task processing.

- Request handling through a REST API.
- HTTP 202 Accepted responses.
- Asynchronous communication between the API and a background worker.
- Request status tracking.
- Data persistence and containerized services.

**Stack:** ASP.NET Core, RabbitMQ, MassTransit, PostgreSQL, and Docker.

## AI-Assisted Software Engineering

I use artificial intelligence as a tool for learning, planning, developing, and reviewing software.

I experiment with different workflows using ChatGPT and Codex:

- Manual development with AI as a technical mentor.
- Multi-agent assisted development.
- Separation of responsibilities and task delegation.
- Context organization and transfer.
- Code review and validation of deliverables.
- Scope and complexity management.

My goal is to understand the benefits, risks, and limitations of these approaches while maintaining human responsibility for technical decisions.

## Technologies

| Area | Technologies |
|---|---|
| Database | SQL Server, T-SQL, PostgreSQL |
| Backend | C#, .NET, ASP.NET Core, EF Core, ADO.NET |
| Messaging & Cache | RabbitMQ, Azure Service Bus, MassTransit, Redis |
| Cloud & DevOps | Azure, Docker, GitHub Actions |
| Automation | Python |
| Testing & Benchmarking | xUnit, Moq, k6 |

## Currently Learning and Exploring

- Database Lifecycle Management (DLM) — database management and evolution.
- Schema Drift — detecting and investigating differences between environments and their expected state.
- Database DevOps — version control and automation of database changes.
- Distributed systems architecture and reliability.
- Agentic Development — software development with AI agents.
- Financial domain modeling through [LedgerAPI](https://github.com/xleofarias/LedgerAPI), a project currently in development.

## My Engineering Approach

**Understand → Build → Measure → Validate → Document**

I believe that understanding a problem, exploring alternatives, and validating results are fundamental parts of software development.

## Education

Degree in Systems Analysis and Development — UNISANTA.

In my spare time, I also develop games and experiment with new technologies.

[Back to top](#leonardo-farias-das-neves)
