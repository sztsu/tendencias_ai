# Unidade IV (12/11) — Chatbot, Ferramentas de Chatbot e Especificação

> **Disciplina:** Tendências em Inteligência Artificial / Ciência da Computação — UDF  
> **Docente:** Profa. Kadidja Valéria  
> **Estudante:** Gustavo Negreiros  
> **Projeto Aplicado:** HelpDesk AI 2.0 — NexusTech S.A.  
> **Chatbot ao Vivo (GitHub Pages):** [https://sztsu.github.io/helpdesk-ai/](https://sztsu.github.io/helpdesk-ai/)

---

## 1. Comparativo de Ferramentas de Chatbot

Para selecionar a arquitetura ideal do chatbot corporativo da NexusTech S.A., avaliamos cinco alternativas considerando custo zero, transparência das 4 camadas do agente, privacidade PII pré-envio e facilidade de teste sem instalação local:

| Ferramenta | Paradigma | Pontos Fortes | Limitações para o Escopo do Projeto | Decisão |
| :--- | :--- | :--- | :--- | :--- |
| **Google Dialogflow CX** | Low Code / NLU Gerenciado | Fluxos visuais maduros e integração nativa com telefonia/GCP. | Exige faturamento (cartão) no GCP para recursos avançados e oculta o raciocínio interno das camadas. | Descartada |
| **Botpress** | Low Code + LLM | Conector visual de base de conhecimento e agentes prontos. | Cotas restritivas de mensagens/tokens no plano gratuito e dependência proprietária. | Descartada |
| **Typebot** | No Code / Open-Source | Interface web agradável e rápida de montar. | Voltado a fluxos determinísticos tipo formulário; não suporta filtro PII pré-rede nem auditoria *Aging*. | Descartada |
| **Rasa Open Source** | Code-First (Python) | Controle completo de NLU/políticas on-premise. | Exige instalação pesada de Python/Docker e servidor dedicado, impedindo execução em 1 clique no navegador. | Descartada |
| **Web Customizada (`index.html`) + Gemini API + Make** | Híbrida (No/Low/Vibecode + JS) | **Custo zero**, abertura imediata via **GitHub Pages**, mascaramento PII *antes* da rede, painel das 4 camadas ao vivo, fallback `HTTP 503` e 24 testes executáveis. | Persistência local no navegador na demo web (complementada pelo Google Sheets + Make da v1.0 e exportação JSON). | **Adotada** |

---

## 2. Especificação Completa do Chatbot

### 2.1 Classificação do Sistema
* **Tipo:** Aplicação Web híbrida (Chatbot conversacional + Agente Autônomo de 4 Camadas) integrada a esteira Low Code/No Code (Forms, Sheets, Make e Gmail).
* **Público-alvo:** Colaboradores dos 5 setores da NexusTech S.A., analistas de suporte N1/N2 e gestores/auditores.
* **Estágio:** Protótipo funcional v2.0 publicado em produção via GitHub Pages.

### 2.2 Requisitos Principais (Resumo)
* **Requisitos Funcionais (`RF-01` a `RF-12`):** atendimento conversacional por setor, sanitização automática de PII, esclarecimento multi-turno em relatos vagos, busca RAG (`KB-NOC-01` a `KB-SEC-06`), cálculo dinâmico de SLA, bloqueio adversarial, consulta de protocolo `HD-AAAA-NNN`, telemetria das 4 camadas, auditoria *Aging*, botão de contestação humana, limpeza LGPD e suíte de 24 testes.
* **Requisitos Não Funcionais (`RNF-01` a `RNF-08`):** latência `< 50 ms` no motor local (`0.53 ms/ticket` em carga), zero credenciais no Git (chave opcional só em `sessionStorage`), sanitização anti-XSS (`escapeHtml`), fallback automático em `HTTP 503` e arquitetura *Zero-Build*.

### 2.3 Fluxograma do Chatbot e Documentos Completos
* **Visão Geral, Escopo e Regras de Negócio:** [`docs/01_visao_geral_escopo_regras.md`](https://github.com/sztsu/helpdesk-ai/blob/main/docs/01_visao_geral_escopo_regras.md)
* **Requisitos, Histórias de Usuário, Fluxograma Mermaid e Wireframes:** [`docs/02_requisitos_e_fluxos.md`](https://github.com/sztsu/helpdesk-ai/blob/main/docs/02_requisitos_e_fluxos.md)
* **Arquitetura, Modelo de Dados (DER) e Contratos de API:** [`docs/03_arquitetura_agente_e_dados.md`](https://github.com/sztsu/helpdesk-ai/blob/main/docs/03_arquitetura_agente_e_dados.md)
* **Guia do Usuário e FAQ:** [`docs/07_guia_do_usuario_faq.md`](https://github.com/sztsu/helpdesk-ai/blob/main/docs/07_guia_do_usuario_faq.md)
