# Bruno Oliveira Marques

**Desenvolvedor Python Sênior | RPA e agentes de IA | Liderança técnica**

Automatizo processos críticos com Python e desenvolvo agentes de IA que executam tarefas com regras, testes e aprovação humana. São cerca de 8 anos em tecnologia, mais de 4 deles dedicados a RPA com Python, no setor financeiro e em ambientes com SAP, TOTVS e WMS.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-fale_comigo-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/rpa-developer-bruno-oliveira-marques/)

> **In English:** Senior Python developer focused on RPA and AI agents, with technical leadership experience. About 8 years in tech, including 4+ years building Python automations for banking and ERP/WMS environments. Each AI project below has an English summary in its README.

## O que eu faço

- **RPA com Python:** automações de ponta a ponta em sistemas web, desktop e APIs, com tratamento de falhas, logs e baixa manutenção.
- **Agentes de IA:** RAG, uso de ferramentas, fluxos com vários agentes, servidores MCP e avaliação de qualidade.
- **Liderança técnica:** mentoria, apoio à entrada de novos desenvolvedores, criação de padrões e workshops de automação.

## Projetos em destaque

| Projeto | O que faz | Tecnologias |
|---|---|---|
| **[RPA que se conserta](https://github.com/broyzz/rpa-autocorrecao)** | O site mudou e o robô parou? Ele investiga a falha, testa um conserto e pede aprovação | Playwright, LangGraph, PostgreSQL |
| **[Contas a Pagar com Agentes](https://github.com/broyzz/contas-a-pagar-agentes)** | Seis agentes conferem a nota do fornecedor e decidem pagar, corrigir, escalar ou bloquear | Pydantic AI, RAG |
| **[Suporte Autônomo](https://github.com/broyzz/suporte-autonomo)** | Resolve chamados de TI: acha o procedimento, executa a correção e confere se funcionou | LangGraph, RAG corretivo |
| **[Detetive de Dados](https://github.com/broyzz/detetive-de-dados)** | Investiga por que a receita caiu, escrevendo SQL e provando a causa com os dados | DuckDB, MCP |
| **[Consulta Legal](https://github.com/broyzz/consulta-legal)** | Busca respostas no CDC e na CLT; o artigo certo aparece entre os 5 primeiros em 87,5% de 40 perguntas | pgvector, busca híbrida, reranking |
| **[MCP Brasil](https://github.com/broyzz/mcp-brasil)** | Permite que assistentes de IA consultem CNPJ, CEP, bancos e feriados | MCP, BrasilAPI |

[![Página em que uma pessoa aprova o conserto proposto pelo robô](https://raw.githubusercontent.com/broyzz/rpa-autocorrecao/main/docs/imagens/aprovacao.png)](https://github.com/broyzz/rpa-autocorrecao)

*Aprovação de um conserto no projeto RPA que se conserta, com dados fictícios e modelo simulado.*

**A ideia comum a esses projetos:** a IA interpreta e sugere, e o código controla permissões, valores e aprovações. Todos têm testes automáticos no GitHub Actions. Cada README informa o que foi medido, o que usou modelo simulado e quais são as limitações.

<details>
<summary><strong>Mais projetos de IA e RPA</strong></summary>

**IA**

- [Central de Atendimento](https://github.com/broyzz/central-atendimento): agentes com memória, troca de modelo em caso de falha e testes de ataque
- [Sentinela](https://github.com/broyzz/sentinela): detecta e registra alucinações em respostas de IA
- [Bancada de Modelos](https://github.com/broyzz/bancada-de-modelos): API para comparar acerto, tempo e custo de modelos de IA

**RPA**

- [rpa-core-lib](https://github.com/broyzz/rpa-core-lib): biblioteca para padronizar automações web com Selenium
- [rpa_logger](https://github.com/broyzz/rpa_logger): registro de etapas e erros dos robôs em texto e JSONL
- [rpa-news-scraping-comparison](https://github.com/broyzz/rpa-news-scraping-comparison): coleta de notícias por scraping e por API, com Clean Architecture
- [rpa_example_autoit](https://github.com/broyzz/rpa_example_autoit): automação de janelas do Windows com Python e AutoIt

</details>

## Experiência

| Período | Empresa | Cargo |
|---|---|---|
| fev/2026 - atual | btime | RPA Senior Developer |
| ago/2022 - jan/2026 | Santander Brasil | Technology and Operations Analyst / RPA Developer |
| abr/2022 - ago/2022 | Foxtime Recursos Humanos | Desenvolvedor RPA - Data |

No Santander, atuei em automações estratégicas para clientes internos, principalmente em rotinas financeiras críticas.

## Tecnologias

- **Python e dados:** FastAPI, Pydantic, Pandas, SQL, PostgreSQL, DuckDB
- **IA:** LangGraph, Pydantic AI, RAG, MCP, busca vetorial, avaliação de agentes
- **RPA:** Selenium, Playwright, AutoIt, VBA, Power Platform, Qlik, SAP, TOTVS
- **Engenharia:** Clean Architecture, SOLID, pytest, GitHub Actions, Docker
