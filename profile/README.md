# Mazotech Sistemas

Software house e fábrica de software multi-produto em Indaiatuba, SP. Transformamos rotinas operacionais de pequenas e médias empresas em sistemas comerciais, automações de WhatsApp/Pix, integrações e soluções com IA ([mazotech.com.br](https://mazotech.com.br) · [Catálogo](https://mazotech.com.br/solucoes)).

Fundada por [Gabriel Matozo](https://matozo.com.br).

## Arquitetura da Fábrica (Hub de 17 Submódulos)

Em vez de clonar repositórios por cliente ou segmento, a Mazotech opera uma arquitetura produto-primeiro orquestrada por um hub central (`mazotech`) e `registry.yaml` único:

- **14+ produtos em múltiplos arquétipos:**
  - **7 serviços FastAPI canônicos** (`mazo-cobranca`, `mazo-avaliacoes`, `mazo-fidelidade`, `mazo-comanda`, `mazo-encomendas`, `mazo-orcamento-express` e `mazo-pet-salao`) gerados via `tools/fabrica/novo.py` com SQLite por tenant, `APScheduler`, rate-limit de login e suítes Pytest + Behave (BDD).
  - **Plataformas PostgreSQL + Next.js & IA:** `mazo-nexus` (ERP/CRM com `pgvector` e Redis), `mazo-inbox` (central WhatsApp multi-tenant), `mazo-whatsapp-saas` (FastAPI async, LangGraph, Celery/Redis e isolamento anti-IDOR por `organization_id`), `mazo-oficina-pro` (sidecar WhatsApp), `mazo-fit`, `mazo-print-cost` e `mazo-insta-automation` (worker headless Graph API).
- **Bibliotecas compartilhadas e emissor:** `mazo-core` (JWT HS256 fail-fast, bcrypt, adaptadores WhatsApp com HMAC SHA-256 e lembretes) e `@mazotech/ui` (Tailwind 3/4) pinados por commit; `gen_apps.py` emite `compose.yml` (`include:`) e `compose.override.yaml` em 10 verticais sem forks de código; `prepara_tenant.py` e `gates.sh` validam segredos, higiene e testes antes do push.
- **Portal Edge:** Next.js 16 + Tailwind 4 no Cloudflare Workers ([mazotech.com.br](https://mazotech.com.br)) com testes Vitest, Cucumber.js e Playwright E2E.

## Impacto social e produção

- **[Mazo Cesta Solidária](https://mazotech-cesta-solidaria.vercel.app):** gestão de doações, estoque no Supabase (RLS), simulador em PDF e pipeline agendado no GitHub Actions para atualização automática de preços.
- **Mazotech Missões:** backoffice em PostgreSQL para gestão de ciclos, roteirização e visitas de campo.

## Links

- Site comercial: [mazotech.com.br](https://mazotech.com.br)
- Soluções e nichos: [mazotech.com.br/solucoes](https://mazotech.com.br/solucoes)
- Estudo de caso técnico: [Fábrica Multi-Produto Mazotech](https://matozo.com.br/projects/mazo-whatsapp-saas/)
- Contato: `contato@mazotech.com.br` | `contato.gmatozo@gmail.com`
