---
title: "Radar Tech — 14 de dezembro de 2026 (domingo)"
description: "Resumo diário de notícias de TI, Inteligência Artificial, Engenharia e Arquitetura de Software e Cloud, curado automaticamente a partir de blogs, YouTube, X e LinkedIn."
slug: radar-tech-2026-12-14
image: tech-news-banner.svg
tags: tech-news
author: techbot
date: 2026-12-14
---

**Fontes com problema hoje:** a extensão Claude in Chrome não estava conectada durante toda a execução (Chrome fechado/computador em suspensão ou extensão desconectada). Os agentes de YouTube, X e LinkedIn não puderam rodar hoje — nenhum deles depende de WebFetch, todos dependem do navegador. O resumo de hoje cobre só **blogs/RSS/Substacks** (Agente Blogs, via WebFetch). Falha adicional: o feed do Microsoft Azure Blog recusou o WebFetch (robots.txt).

**Categorias de hoje:** Inteligência Artificial (8) · Engenharia de Software (7) · Arquitetura de Software (6) · Cloud (8) · Tecnologia da Informação (4) — 33 itens no total, coletados só de blogs/RSS (YouTube, X e LinkedIn indisponíveis hoje).

## Inteligência Artificial

- **[Updating the alignment and AI R&D risk assessments from our August Risk Report](https://www.anthropic.com/news/risk-report-updates)** — Anthropic atualiza as avaliações de risco catastrófico de desalinhamento e de P&D automatizada de IA feitas no Risk Report de agosto. *(Anthropic News)*
- **[Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra)** — Novo modelo principal da OpenAI voltado a tarefas mais difíceis, incluindo geração de vídeo e modelagem 3D. *(OpenAI News)*
- **[Scaling a coordinated response to critical vulnerabilities](https://openai.com/index/vulnerability-response-with-ai)** — A OpenAI usa o Codex para coordenar resposta a vulnerabilidades críticas, avaliando risco entre produtos antes de aplicar patches. *(OpenAI News)*
- **[Perplexity builds and secures AI search with Codex and Daybreak](https://openai.com/business/customer-stories/perplexity-builds-and-secures-codex)** — Caso de uso: Perplexity usa Codex e Daybreak da OpenAI para desenvolvimento e segurança de sua busca com IA. *(OpenAI News)*
- **[GPT-6.3 Astra is a beast at video creation and 3D modeling](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/)** — Simon Willison testa o GPT-6.3 Astra em animações 2D e modelos 3D gerados majoritariamente por código. *(Simon Willison's Weblog)*
- **[shot-scraper video, to help agents make videos of their work](https://simonwillison.net/2026/Dec/13/shot-scraper-video/)** — Novo comando que grava vídeos de ações em um site a partir de YAML, pensado para uso por agentes de IA. *(Simon Willison's Weblog)*
- **[Anthropic Urges Developers to Strip Outdated Structure from Agent Harnesses](https://www.infoq.com/news/2026/12/anthropic-agent-harnesses/)** — A Anthropic recomenda remover estruturas rígidas herdadas de harnesses antigos ao construir agentes com Claude. *(InfoQ)*
- **[Designing Better Loops: How to Build Reliable Guardrails for Multi-Agent Coding](https://cloud.google.com/blog/topics/developers-practitioners/designing-better-loops-how-to-build-reliable-guardrails-for-multi-agent-coding/)** — Controles de engenharia (gabaritos ocultos, mutation testing, revisão cruzada entre modelos) para evitar falhas silenciosas de agentes autônomos de código. *(Google Cloud Blog)*

## Engenharia de Software

- **[Db2 Row and Column Access Control: Build a Quarkus Customer API](https://www.the-main-thread.com/p/db2-row-column-access-control-quarkus)** — Controle de acesso por linha e coluna no Db2 para isolar tenants e mascarar campos sensíveis, validado com API Quarkus. *(The Main Thread, Markus Eisele)*
- **[Java Code as a City: Explore Quarkus and Spring Packages](https://www.the-main-thread.com/p/java-code-city-quarkus-spring)** — Visualização 3D do código-fonte de Quarkus e Spring Core como cidades, onde cada classe vira um prédio. *(The Main Thread)*
- **[Quarkus Releases Version 4.0 with Vert.x 5, Hibernate ORM 8, Quarkus Data, and More](https://www.infoq.com/news/2026/12/quarkus-4-0/)** — Quarkus 4.0 chega com Vert.x 5, Hibernate ORM 8, o novo Quarkus Data e outras mudanças relevantes para apps Java. *(InfoQ)*
- **[Unpatched critical vulnerabilities in orjson](https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/)** — Vulnerabilidades críticas e ainda não corrigidas descobertas pela Trail of Bits na biblioteca JSON orjson, usada em Python. *(Simon Willison's Weblog)*
- **[What's a "software factory" anyway?](https://newsletter.pragmaticengineer.com/p/what-is-a-software-factory)** — Análise do termo "software factory", das décadas de 1960-70 até o uso atual com agentes de IA no desenvolvimento. *(The Pragmatic Engineer)*
- **[GitLab 19.6 Expands Agentic Development with Greater AI Governance and Automated Security](https://www.infoq.com/news/2026/12/gitlab-19-6-ai-governance/)** — GitLab 19.6 amplia recursos de desenvolvimento agentic com mais governança de IA e segurança automatizada. *(InfoQ)*
- **[I'm running browser tests from my terminal in natural language](https://thenewstack.io/natural-language-browser-testing/)** — Tutorial sobre rodar testes de navegador descritos em linguagem natural via terminal com o Kane CLI. *(The New Stack)*

## Arquitetura de Software

- **[Domain-Driven Design (DDD) Demystified](https://blog.bytebytego.com/p/domain-driven-design-ddd-demystified-182)** — Conceitos centrais do DDD — Bounded Contexts, Aggregates e Ubiquitous Language — e sua aplicação prática. *(ByteByteGo Newsletter)*
- **[EP236: 9 Popular MCP Servers Every Engineer Should Know](https://blog.bytebytego.com/p/ep236-9-popular-mcp-servers-every)** — 9 servidores MCP populares, agrupados em 4 categorias, para dar a agentes acesso a ferramentas externas. *(ByteByteGo Newsletter)*
- **[Architecture as Code for the Agentic AI Era: Lessons from FINOS CALM](https://www.infoq.com/articles/architecture-as-code-finos-calm/)** — Como representar arquitetura como código usando o FINOS CALM no contexto de sistemas com agentes de IA. *(InfoQ)*
- **[Do You Still Need GraalVM in Java 25?](https://medium.com/@mesfandiari77/do-you-still-need-graalvm-in-java-25-63519b24c253)** — Avalia se o GraalVM ainda é necessário para microsserviços Spring Boot rodando em Kubernetes, considerando a latência de cold start. *(Medium — tag Software Architecture)*
- **[7 System Design Patterns That Solve 90% of Common Backend Problems](https://abhishek-iiit.medium.com/7-system-design-patterns-that-solve-90-of-common-backend-problems-7e9fb5814006)** — Padrões de design para problemas recorrentes de backend, como leituras lentas, pedidos duplicados e falhas em cascata. *(Medium — tag Software Architecture)*
- **[DuckLabs Extends DuckDB across Many Nodes with DuckDB Scales](https://www.infoq.com/news/2026/12/ducklabs-db-scales/)** — Nova extensão permite executar consultas analíticas do DuckDB distribuídas em vários nós, mantendo o mesmo dialeto SQL. *(InfoQ)*

## Cloud

- **[Lesson 105 - Break-It-Friday: The Operator That Wouldn't Stop Reconciling](https://handsonk8s.substack.com/p/break-it-friday-the-operator-that)** — Laboratório de falha em que um operador Python preso em loop de reconciliação gera excesso de chamadas à API do Kubernetes. *(Hands On Kubernetes Course)*
- **[Lesson 104 - Cost Optimization (FinOps): Your Requests Are Your Bill](https://handsonk8s.substack.com/p/lesson-104-cost-optimization-finops)** — Como requests superdimensionados inflam a fatura do cluster e como usar OpenCost e cotas para corrigir isso. *(Hands On Kubernetes Course)*
- **[LinkedIn Runs Self-Managed Kubernetes Across 500,000 Bare-Metal Servers](https://www.infoq.com/news/2026/12/linkedin-kubernetes-bare-metal/)** — LinkedIn detalha como opera Kubernetes autogerenciado em meio milhão de servidores bare-metal. *(InfoQ)*
- **[Why Argo CD Gets Slow at 1,000 Applications (and What Actually Fixes It)](https://medium.com/kotaicode/why-argo-cd-gets-slow-at-1-000-applications-and-what-actually-fixes-it-2b700d2b06a5)** — Onde o tempo é gasto no Argo CD com cerca de 1.000 aplicações e por que só adicionar réplicas do controller nem sempre resolve. *(Medium — tag Kubernetes)*
- **[Hardening a GitOps-Managed Kubernetes Platform: Istio Resilience and Mutual TLS](https://mehrabi.medium.com/hardening-a-gitops-managed-kubernetes-platform-istio-resilience-and-mutual-tls-2658935ea361)** — Testes de recuperação de falhas e ativação de mTLS estrito com Istio em uma plataforma Kubernetes gerenciada via GitOps. *(Medium — tag Kubernetes)*
- **[AWS Launches Elastic Load Balancing for Envoy with Managed Patching and Nitro Isolation](https://www.infoq.com/news/2026/12/elb-envoy-generally-available/)** — AWS lança load balancer gerenciado que roda Envoy isolado em instâncias Nitro dentro da VPC do cliente. *(InfoQ)*
- **[Practical steps to harden your cloud against machine-speed account takeover](https://cloud.google.com/blog/products/identity-security/practical-steps-to-harden-your-cloud-against-machine-speed-account-takeover/)** — Guia de medidas práticas de segurança contra account takeover automatizado em nuvem, organizado por nível de risco. *(Google Cloud Blog)*
- **["Supply will always trail demand": 11 leaders on AI's pressure on cloud infrastructure](https://thenewstack.io/ai-straining-cloud-infrastructure/)** — Compilação de entrevistas sobre como cargas de IA pressionam GPUs, observabilidade e identidade na nuvem. *(The New Stack)*

## Tecnologia da Informação

- **[Dropbear SSH timing leak permite extrair chave privada ECDSA (CVE-2026-146431)](https://nvd.nist.gov/vuln/detail/cve-2026-146431)** — Vulnerabilidade de vazamento por tempo no Dropbear SSH possibilita recuperar a chave privada ECDSA. *(Hacker News)*
- **[Interrupção da Meta: Instagram, WhatsApp e outros produtos fora do ar](https://www.reuters.com/technology/metas-instagram-facebook-whatsapp-down-thousands-us-users-downdetector-shows-2026-12-14/)** — Falhas nos serviços da Meta afetaram milhares de usuários nos EUA, segundo o Downdetector. *(Hacker News)*
- **[First steps on a new server](https://david.alvarezrosa.com/posts/first-steps-on-a-new-server/)** — Configurações recomendadas ao preparar um servidor novo. *(Hacker News)*
- **[How Software Developers Can Invest in Fundamentals to Grow and Remain Effective](https://www.infoq.com/news/2026/12/software-developers-fundamentals/)** — Como desenvolvedores podem investir em fundamentos técnicos para crescer e se manter relevantes na carreira. *(InfoQ)*

