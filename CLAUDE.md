# CLAUDE.md — Vallore Gestões

> Guia de contexto para o assistente de IA (Claude) trabalhar neste repositório.
> Leia este arquivo inteiro antes de sugerir qualquer código, arquitetura ou decisão técnica.
> Procure na pasta skills/ o arquivo correspondente a parte do sistema que iremos mexer, se for no frontend utilize skills/vue-SKILL.md e se for no backend utilize skills/laravel-SKILL.md. Sempre leva em consideração a skills/security-SKILL.md para aplicar as melhores práticas de segurança.

---

## 1. O Projeto

**Vallore Gestões** é uma plataforma SaaS/ERP White Label Multi-tenant voltada para o agronegócio.

O objetivo central é substituir uma operação hoje fragmentada entre Google Drive, ClickUp, Notion e WhatsApp por um único sistema com identidade própria para cada cliente, mantendo a equipe Vallore com visibilidade centralizada de toda a operação.

**Versão do escopo:** v2.0 — 27/03/2026

---

## 2. Stack Tecnológica

| Camada | Tecnologia |
|---|---|
| Backend | PHP 8.2 + Laravel 11 (API REST) |
| Frontend | Vue.js 3 (Composition API) + Vue Router |
| HTTP Client | Axios |
| Estilização | Tailwind CSS |
| Banco de Dados | MySQL — Arquitetura Multi-tenant |
| Autenticação | Laravel Sanctum / JWT |
| Hospedagem | VPS KVM2 — Hostinger (Ubuntu 22.04 LTS) |
| Armazenamento (MVP) | Disco local da VPS (100 GB NVMe SSD) |
| Armazenamento (escala) | Cloudflare R2 (S3-compatible) ou Backblaze B2 |

---

## 3. Arquitetura Multi-tenant

Este é o ponto mais crítico do projeto. Todas as decisões de código devem respeitar o isolamento entre tenants.

### Estratégia de isolamento
- Isolamento por `tenant_id` em **todas** as tabelas do banco de dados.
- Middleware Laravel validando o contexto do tenant em **cada requisição** — nenhuma rota autenticada pode existir sem passar por esse middleware.
- Seed de configurações White Label (nome, logo, cores) por empresa na criação do tenant.

### Regra de ouro
> **Nunca** escreva uma query sem scope de tenant. Use Global Scopes do Eloquent para garantir isso automaticamente nos Models.

### Hierarquia de acessos

| Perfil | Nível | Escopo |
|---|---|---|
| **Master** | Super Admin (Vallore) | Acesso global — todas as empresas |
| **ADM do Cliente** | Tenant Admin | Apenas sua empresa — gestão completa |
| **Colaborador** | Membro da Empresa | Módulos liberados pelo ADM — permissão granular |

Usar **Policies** e **Gates** do Laravel para controle granular. Nunca fazer checagem de permissão inline no controller — sempre via Policy.

---

## 4. Módulos do Sistema

### Entrega 1 — Core e MVP

| Módulo | Prioridade | Status |
|---|---|---|
| Infraestrutura Base (VPS, CI/CD, DB, Auth) | Crítica | — |
| Gestão de Usuários (CRUD + perfis + permissões) | Crítica | — |
| White Label (nome + logo por tenant) | Alta | — |
| Processos e Tarefas (manuais, etapas, tarefas vinculadas) | Alta | — |
| Armazenamento e Busca (upload + tags + full-text search) | Alta | — |
| Matriz de Treinamentos (colaborador × processo × histórico) | Média | — |
| Módulo de Suporte (tickets — substitui WhatsApp) | Baixa | — |

### Entrega 2 — Expansão e Inteligência

| Módulo | Complexidade | Status |
|---|---|---|
| Organograma Dinâmico (Vue3-tree-chart) | Média | — |
| Chat Interno Contextual (real-time, vinculado a tarefas) | Alta | — |
| Dashboards Gerenciais (KPIs por tenant) | Alta | — |
| Migração de armazenamento para provedor externo | Opcional | — |

---

## 5. Decisões Arquiteturais Importantes

### 5.1 Autenticação
- Laravel Sanctum para tokens de API (stateless).
- Rate limiting habilitado em todas as rotas da API.
- Nunca armazenar senhas ou tokens de serviços de terceiros em texto plano.

### 5.2 Busca Inteligente por Tags
- Tabela pivot de tags + full-text search no MySQL via Eloquent.
- Ao criar uma tarefa com uma tag (ex: "conciliação"), o sistema deve sugerir documentos e processos relacionados automaticamente.

### 5.3 Armazenamento de Arquivos
- **MVP:** disco local da VPS (`storage/app`), gerenciado pelo Laravel Filesystem.
- **Escala:** migrar para Cloudflare R2 (preferencial — zero egress) ou Backblaze B2.
- **IMPORTANTE:** o código deve usar a abstração do Laravel Filesystem (`Storage::disk(...)`) desde o início, para que a troca de driver local → R2 seja apenas uma mudança de configuração, sem refatoração.
- **PROIBIDO:** integração com MEGA.nz por qualquer meio (API não oficial, credenciais armazenadas, etc.).

### 5.4 Chat em Tempo Real (Entrega 2)
- Laravel Broadcasting + WebSockets.
- Opções: **Laravel Reverb** (self-hosted, zero custo extra) ou **Pusher** (gerenciado, custo recorrente).
- Decisão a ser tomada no início da Entrega 2.

---

## 6. Convenções de Código

### Backend (Laravel)
- Seguir a estrutura padrão do Laravel — não criar camadas desnecessárias sem justificativa.
- Controllers finos: lógica de negócio em Services ou Actions.
- Sempre usar Form Requests para validação.
- Sempre usar Resources (API Resources) para formatar respostas JSON.
- Migrations devem ser reversíveis (`down()` implementado).
- Nunca usar `DB::statement` raw sem justificativa documentada.

### Frontend (Vue.js 3)
- Usar exclusivamente Composition API com `<script setup>`.
- Componentes em PascalCase, arquivos em kebab-case.
- Estado global via Pinia (não Vuex).
- Chamadas à API centralizadas em composables ou módulos de serviço — nunca Axios diretamente no componente.
- Tailwind CSS para estilização — evitar CSS custom desnecessário.

### Geral
- Commits semânticos: `feat:`, `fix:`, `refactor:`, `chore:`, `docs:`.
- **Nunca fazer commit ou push sem aprovação explícita do responsável pelo projeto.**
- Branches por feature: `feature/nome-do-modulo`.
- PRs obrigatórios para merge na `main`.

---

## 7. Infraestrutura

- **VPS:** Hostinger KVM2 — 2 vCPUs, 8 GB RAM, 100 GB NVMe SSD.
- **SO:** Ubuntu 22.04 LTS.
- **CI/CD:** a definir (sugestão: GitHub Actions → deploy via SSH).
- **Web server:** Nginx + PHP-FPM.
- **SSL:** Let's Encrypt (Certbot).

---

## 8. O que NÃO fazer

- ❌ Não integrar com MEGA.nz.
- ❌ Não fazer commit autônomo no repositório — sempre perguntar antes.
- ❌ Não criar queries sem scope de tenant.
- ❌ Não armazenar credenciais de terceiros em texto plano no banco.
- ❌ Não usar Vuex — usar Pinia.
- ❌ Não fazer lógica de negócio diretamente no Controller.
- ❌ Não usar `Options API` no Vue — sempre `Composition API`.
- ❌ Não hardcodar configurações de ambiente — sempre usar `.env`.

---

## 9. Contexto de Negócio

- Os usuários finais têm **baixa familiaridade tecnológica** — a UX deve ser simples, com fluxos curtos e mensagens de erro claras.
- A Vallore atua como **consultoria de gestão** para empresas do agronegócio — o sistema é a materialização do produto deles.
- O modelo de receita é **White Label**: cada empresa cliente enxerga o sistema como se fosse próprio mas as cores da Vallore continuam fixas.
- Escalabilidade deve ser pensada desde o início, mesmo que o MVP rode com poucos clientes.

---

## 10. Referências Rápidas

| Item | Referência |
|---|---|
| Proposta técnica | `docs/Proposta_de_escopo_V2_Vallore.md` |

*Este arquivo deve ser atualizado sempre que houver mudanças significativas de escopo, arquitetura ou convenções.*