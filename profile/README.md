# Mazotech Sistemas

Engenharia de plataformas SaaS multi-tenant, agentes de IA e automações operacionais em Python e FastAPI para pequenas e médias empresas e projetos de impacto social.

Fundada por [Gabriel Matozo](https://matozo.com.br) em Indaiatuba, SP.

## Arquitetura compartilhada (`mazo-core` + `mazo-ui`)

Em vez de manter um repositório isolado por cliente, os sistemas da Mazotech operam sobre uma base única e agnóstica a nicho:

- **Núcleo backend (`mazo-core` + FastAPI):** webhooks, autenticação JWT, isolamento por tenant, filas assíncronas com Celery e Redis, integração WhatsApp (Evolution API e Meta Cloud API) e cobrança recorrente via Pix/Asaas.
- **Agentes com estado:** grafos de triagem e atendimento construídos em LangGraph, desacoplados da camada HTTP para absorver picos de mensagens.
- **Dados e entrega:** PostgreSQL (com `pgvector` e PgBouncer), interface compartilhada em Next.js (`mazo-ui`) e composição declarativa por nicho via `docker compose include:` e `brand.json`, operando 10 verticais comerciais sem forks de código.

## Produção e impacto social

- **[Mazo Cesta Solidária](https://mazotech-cesta-solidaria.vercel.app):** gestão de doações, estoque, simulador em PDF, banco Supabase e pipeline agendado no GitHub Actions para atualização automática de preços.

## Estudos de caso técnicos

- [Arquitetura SaaS Multi-Tenant e Agentes IA (WhatsApp)](https://matozo.com.br/projects/mazo-whatsapp-saas/)
- [Sistemas PME e Impacto Social](https://matozo.com.br/projects/mazo-pme-systems/)
- Contato: `contato.gmatozo@gmail.com`
