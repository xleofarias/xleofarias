
# Leonardo Farias das Neves

**SQL Developer | .NET Backend Development | Database Performance**

[LinkedIn](https://www.linkedin.com/in/leonardo-farias-neves/) · [E-mail](mailto:leonardo.fariasnt@gmail.com)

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

**Redução de 91,1% na latência p95 entre os endpoints avaliados.**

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
| Testing | xUnit, Moq, k6 |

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

Análise e Desenvolvimento de Sistemas — UNISANTA, 2025.

Nas horas livres, também desenvolvo jogos e experimento novas tecnologias.
