# Unidade IV (05/11) — Criação de Agentes de IA

> **Disciplina:** Tendências em Inteligência Artificial / Ciência da Computação — UDF  
> **Docente:** Profa. Kadidja Valéria  
> **Estudante:** Gustavo Negreiros  
> **Projeto Aplicado:** HelpDesk AI 2.0 — NexusTech S.A.  
> **Demonstração ao Vivo:** [https://sztsu.github.io/helpdesk-ai/](https://sztsu.github.io/helpdesk-ai/)  
> **Código-Fonte do Agente:** [assets/agent.js no repositório oficial](https://github.com/sztsu/helpdesk-ai/blob/main/assets/agent.js)

---

## 1. Diferenciação: Modelo Generativo Estático vs. Agente Autônomo

Na primeira etapa do projeto (v1.0), utilizamos um **Modelo Generativo em disparo único** (Google Forms -> Make -> Gemini -> E-mail). Para a atividade de **05/11**, evoluímos o sistema para um **Agente Autônomo de 4 Camadas** capaz de manter estado, decidir quando precisa de esclarecimento humano, consultar base de conhecimento interna (RAG) e executar ferramentas estruturadas:

| Critério | Modelo Generativo Estático (v1.0) | Agente Autônomo HelpDesk AI (v2.0) |
| :--- | :--- | :--- |
| **Controle de Fluxo** | Disparo único (*single-turn*). | Diálogo multi-turno: retém contexto (`pendingClarification`) e pede detalhes em relatos vagos. |
| **Memória** | *Stateless* (sem estado). | 3 dimensões: Curto Prazo (RAM), Médio Prazo (histórico/reincidência) e Longo Prazo (RAG). |
| **Ação (Tools)** | Apenas devolve texto. | Invoca 6 ferramentas estruturadas com entrada/saída JSON auditável. |
| **Segurança e Resiliência** | Depende só do texto do prompt. | Filtro PII (*Privacy by Design*), Guardrails Adversariais e Fallback automático em `HTTP 503`. |

---

## 2. Arquitetura de 4 Camadas Implementada

```mermaid
flowchart LR
    L1["Camada 1: Percepção\nperceiveAndSanitize()\nMascara CPF, Senha, API Key"] --> L2["Camada 2: Memória 3D\nCurto (12 turnos)\nMédio (Histórico/LGPD)\nLongo (6 Manuais RAG)"]
    L2 --> L3["Camada 3: Planejamento\nGuardrails Adversariais\nControle Multi-Turno\nEquidade / Reincidência"]
    L3 --> L4["Camada 4: Ação (Tools)\nsearch_knowledge_base\nevaluate_business_sla\ncreate_ticket / fallback"]
```

### Ferramentas (Tools) Executadas pelo Agente
1. `sanitize_pii(text)`: redacta dados sensíveis (CPF, cartão, senha, chave de API e e-mail pessoal) antes de qualquer processamento.
2. `search_knowledge_base(query, sector)`: busca semântica ponderada na base interna (`KB-NOC-01` a `KB-SEC-06`) para evitar alucinações.
3. `evaluate_business_sla(sector, severity, recurrence)`: calcula categoria, prioridade (`P1`–`P4`), prazo de SLA (`15 min` a `24h`) e fila (`N1`/`N2`).
4. `create_ticket(payload)`: persiste o protocolo (`HD-2026-NNN`) e grava evento na trilha de *Accountability*.
5. `query_ticket_status(ticketId)`: consulta status ao vivo quando o colaborador informa um protocolo no chat.
6. `activate_fallback_contingency(error)`: mantém 100% de disponibilidade caso a API Google Gemini retorne `HTTP 503` ou `HTTP 429`.

---

## 3. Referência Técnica Completa
* Documentação detalhada da arquitetura, DER e contratos JSON: [`docs/03_arquitetura_agente_e_dados.md`](https://github.com/sztsu/helpdesk-ai/blob/main/docs/03_arquitetura_agente_e_dados.md).
* Telemetria em tempo real das 4 camadas visível no painel lateral de [`https://sztsu.github.io/helpdesk-ai/?demo=chat`](https://sztsu.github.io/helpdesk-ai/?demo=chat).
