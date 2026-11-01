# Projeto Prático Integrador: HelpDesk AI (NexusTech S.A.)

> **Disciplina:** Tendências em Ciência da Computação / Inteligência Artificial  
> **Instituição:** Centro Universitário do Distrito Federal (UDF)  
> **Docente:** Profa. Kadidja Valéria  
> **Integrantes:** Gustavo Negreiros e João Pedro Alves  
> **Repositório Oficial do Projeto:** [github.com/sztsu/helpdesk-ai](https://github.com/sztsu/helpdesk-ai)  

---

## 1. Visão Geral e Links de Acesso Rápido

O **HelpDesk AI** é o protótipo funcional desenvolvido como projeto integrador da disciplina, aplicando de forma combinada os três paradigmas de desenvolvimento contemporâneos: **No Code**, **Low Code** e **Vibecode**. 

Para manter o histórico de commits íntegro e a documentação detalhada preservada, o projeto possui um repositório dedicado com o código-fonte dos slides, histórico de versões e evidências operacionais.

| Recurso Oficial | Link de Acesso | Descrição |
| :--- | :--- | :--- |
| **Repositório Oficial** | [sztsu/helpdesk-ai](https://github.com/sztsu/helpdesk-ai) | Repositório Git com histórico de desenvolvimento, código e documentação |
| **Formulário de Entrada (No Code)** | [Google Forms — NexusTech S.A.](https://docs.google.com/forms/d/e/1FAIpQLScvJ9kLyNEA24scTzgwMxT70fgD8yKDRmFDDphdJrqPS7DXJA/viewform?usp=publish-editor) | Portal de abertura de chamados com seleção dos 5 setores corporativos |
| **Planilha de Governança (Database)** | [Google Sheets — Fila de Tickets](https://docs.google.com/spreadsheets/d/1wQwLty4UdgL0f-Vay306g_o7PP_l3d6vIycTtGo4vec/edit?usp=sharing) | Base central de dados com classificação da IA e formatação condicional |
| **Apresentação em Slides (PDF 16:9)** | [Apresentacao_HelpDesk_AI.pdf](Apresentacao_HelpDesk_AI.pdf) | Slides executivos no padrão editorial técnico (12 slides em dark mode) |
| **Apresentação Interativa (HTML)** | [pitch_deck.html no GitHub](https://github.com/sztsu/helpdesk-ai/blob/main/slides/pitch_deck.html) | Deck interativo 100% offline para navegação direta pelo browser |

---

## 2. O Cenário Corporativo: NexusTech S.A.

O sistema foi modelado para a empresa hipotética **NexusTech S.A.**, que opera com 5 departamentos corporativos distintos. Em vez de utilizar uma fila única linear tradicional (onde chamados críticos aguardam atrás de dúvidas simples), o HelpDesk AI executa uma **Triagem Sensível ao Negócio (*Business-Aware Triage*)**, onde o mesmo sintoma técnico recebe prioridades e SLAs completamente diferentes conforme o setor:

| Setor Corporativo | Impacto de Negócio | Prioridade Alvo | SLA Base | Fila Padrão | Exemplo de Incidente |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Operações e NOC** | Altíssimo (serviços a clientes finais) | **P1 / P2** | 15 min – 1h | Nível 2 Infraestrutura | Queda de cluster ou perda de pacotes |
| **2. Financeiro e Faturamento** | Alto (fluxo de caixa e notas fiscais) | **P1 / P2** | 30 min – 2h | Nível 2 Sistemas | Erro ao emitir NF-e ou trava no ERP |
| **3. Engenharia e Desenvolvimento** | Médio/Alto (esteiras CI/CD e deploy) | **P2 / P3** | 1h – 4h | Nível 2 Infra/Sistemas | Bloqueio de chave SSH ou falha de build |
| **4. Comercial e Atendimento (CX)** | Médio (vendas externas e suporte) | **P2 / P3** | 2h – 6h | Nível 1 / Nível 2 | Áudio picotando no VoIP ou lentidão no CRM |
| **5. Recursos Humanos e Administrativo** | Moderado (operações internas) | **P3 / P4** | 4h – 24h | Nível 1 Suporte | Impressora departamental offline |

---

## 3. O Tripé Tecnológico

```mermaid
flowchart LR
    A["No Code\n(Google Forms & Sheets)\nEntrada e Banco Central"] --> B["Low Code\n(Make.com)\nOrquestração e Eventos"]
    B --> C["Vibecode\n(Gemini Flash via API)\nInferência e JSON Schema"]
    C --> B
    B --> D["Entrega Imediata\n(Gmail)\nGuia de Autoatendimento"]
    B --> E["Governança\n(Sheets Update)\nCores Condicionais"]
```

1. **No Code (Google Forms + Google Sheets):** Portal de submissão estruturado com validação de campos obrigatórios e seleção fechada de setor; persistência em nuvem com colunas de governança atualizadas automaticamente.
2. **Low Code (Make.com):** Conecta 5 módulos encadeados (`Watch New Rows` -> `Generate a response` -> `Parse JSON` -> `Update a Row` -> `Send an email`), gerenciando autenticação OAuth2 e deserialização de atributos atômicos.
3. **Vibecode (Google Gemini Flash via Engenharia de Prompt):** Substitui árvores de decisão estáticas por raciocínio semântico contextual. Retorna um payload estrito em formato JSON contendo Categoria, Prioridade, SLA, Fila e um Guia de Autoatendimento de 3 passos seguros para o colaborador.

---

## 4. Reflexão Crítica (Exigência da Disciplina)

### 3 Vantagens Comprovadas:
1. **Priorização Orientada ao Negócio:** Elimina a subjetividade do solicitante, garantindo que áreas financeiramente críticas recebam atendimento em minutos.
2. **Redução Drástica do SLA em Nível 1:** O colaborador recebe em menos de 30 segundos um roteiro de 3 passos práticos para tentar solucionar o problema antes da intervenção humana.
3. **Custo Zero de Infraestrutura e Time-to-Market:** O protótipo completo foi implementado e validado em poucas horas utilizando exclusivamente as camadas gratuitas das ferramentas (Google, Make e Gemini API).

### 3 Limitações Técnicas:
1. **Risco de Diagnóstico Genérico em Relatos Curtos:** Relatos vagos podem levar a respostas genéricas (mitigado no prompt por cláusula de contingência que rebaixa para P3 e solicita dados complementares).
2. **Cotas de Uso e Disponibilidade da API:** Limite de 1.000 operações no plano gratuito do Make e intermitência com erro `HTTP 503 (High Demand)` enfrentada durante testes de pico na API pública do Gemini.
3. **Privacidade e LGPD:** Em ambiente de produção real, dados de chamados exigem camada de anonimização (Data Masking) e instâncias privadas para conformidade estrita com a LGPD.

---

## 5. Divisão de Responsabilidades no Grupo

| Integrante | Atribuições Principais |
| :--- | :--- |
| **Gustavo Negreiros** | Modelagem da empresa NexusTech S.A., criação do Google Forms, estruturação da planilha no Sheets e elaboração da Engenharia de Prompt Vibecode (System Instructions e schema JSON). |
| **João Pedro Alves** | Orquestração do fluxo no Make.com (5 nós e deserialização com Parse JSON), conexões OAuth2 com Gmail, execução e validação dos casos de teste (P1, P2 e P3) e estruturação dos slides executivos. |

---

> Para consultar o memorial descritivo completo com o cumprimento dos 24 itens do checklist da professora, acesse [docs/etapas_desenvolvimento.md](https://github.com/sztsu/helpdesk-ai/blob/main/docs/etapas_desenvolvimento.md) no repositório oficial.
