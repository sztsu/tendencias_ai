# Unidade IV (19/11) — Viés Algorítmico e Responsabilidade Social

> **Disciplina:** Tendências em Inteligência Artificial / Ciência da Computação — UDF  
> **Docente:** Profa. Kadidja Valéria  
> **Estudante:** Gustavo Negreiros  
> **Referências Aplicadas:** Eysenck & Eysenck (2023), Mello (2024) e Córdova (2025).  
> **Documento Completo no Projeto:** [`docs/04_etica_vieses_e_governanca.md`](https://github.com/sztsu/helpdesk-ai/blob/main/docs/04_etica_vieses_e_governanca.md)

---

## 1. Análise de Vieses no Estudo de Caso (NexusTech S.A.)

| Tipo de Viés | Risco Identificado no HelpDesk AI | Mitigação Implementada no Código | Teste Automatizado Validado |
| :--- | :--- | :--- | :--- |
| **Viés de Dados** | Penalizar colaboradores menos técnicos que escrevem em português informal ou com erros ortográficos (ex.: *"exel"*). | Base RAG indexada com sinônimos coloquiais e sem acentuação + controle multi-turno para relatos curtos. | `TC-07` (**APROVADO**) |
| **Viés de Algoritmo** | Favorecer ou punir chamados por variáveis indiretas (*proxies*) como nome/gênero ou tom emocional/hostil. | Decisão de SLA blindada contra nome do usuário; tom hostil (`HOSTILE_TONE`) é tratado profissionalmente sem rebaixar o SLA. | `TC-08` e `TC-19` (**APROVADOS**) |
| **Viés de Aplicação (Inanição)** | Priorizar sempre NOC e Financeiro e deixar setores administrativos (RH) esperando eternamente em dias de pico. | **Custo da Equidade:** promoção automática por reincidência + **Auditoria de Equidade (*Aging*)** promovendo tickets P3/P4 antigos. | `TC-20` e `TC-21` (**APROVADOS**) |

---

## 2. O Custo da Equidade (Eysenck & Eysenck, 2023)
> *"IA sem auditoria de viés é IA sem responsabilidade."*

Na NexusTech S.A., maximizar apenas a **Eficiência Técnica** significaria atender 100% das demandas de receita (NOC/Financeiro) antes de qualquer ticket do RH. Para preservar a **Justiça Social/Organizacional**, aceitamos o "custo da equidade": o algoritmo sacrifica uma fração da priorização puramente financeira para garantir que incidentes reincidentes ou antigos de setores menores avancem na fila via *Aging* (`runEquityAgingAudit()`).

---

## 3. Avaliação Crítica Além de Acurácia e Latência (Mello, 2024)
Avaliamos o agente nas três dimensões críticas com **24 de 24 testes aprovados** em [`https://sztsu.github.io/helpdesk-ai/?demo=tests`](https://sztsu.github.io/helpdesk-ai/?demo=tests):
* **Confiança:** explicabilidade das 4 camadas em tempo real, citação do manual RAG e direito de contestação.
* **Robustez:** 5 cenários adversariais (*Prompt Injection*, personificação NOC, extração de system prompt, `rm -rf`, `DROP TABLE`), 3 testes de mascaramento LGPD e fallback automático em `HTTP 503`.
* **Impacto:** rajada de 30 chamados processados em `16 ms` (`0.53 ms/ticket`) mantendo equidade entre os 5 setores.

---

## 4. Licença Social para Operar — 3 Pilares (Córdova, 2025)
1. **Accountability:** trilha auditável de decisões (`auditLog`), exportação de backup JSON e supervisão humana permanente (filas N1/N2).
2. **Participação:** matriz de criticidade e manuais internos (RAG) desenhados com representantes dos 5 setores da empresa.
3. **Remediação:** botão explícito **Contestar decisão da IA** em cada ticket (`contestTicket()`), escalonando para **Revisão Humana** com registro obrigatório do motivo (`TC-22` aprovado).
