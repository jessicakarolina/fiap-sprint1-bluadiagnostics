# BluaDiagnostics × Care Plus — Sprint 1

**FIAP Challenge 2026.1 | Prompt and Artificial Intelligence | Ciência da Computação 2º Semestre**

---

## Integrantes

| Nome | RM |
|------|----|
| Integrante 1 | RM00001 |
| Integrante 2 | RM00002 |
| Integrante 3 | RM00003 |
| Integrante 4 | RM00004 |
| Integrante 5 | RM00005 |
| Integrante 6 | RM00006 |

> ⚠️ **Substitua os nomes e RMs acima pelos dados reais do grupo antes de entregar.**

---

## Persona escolhida: Beneficiário (Paciente)

Escolhemos atender o **beneficiário Care Plus** — adulto entre 30 e 65 anos, com plano de saúde ativo, que acessa o sistema via app ou WhatsApp para tirar dúvidas sobre sintomas, verificar interações medicamentosas e agendar teleconsultas.

**Justificativa:** É a persona com maior volume de interações reais no ecossistema Care Plus, maior risco de alucinação clínica (pacientes tendem a aceitar diagnósticos de IA sem questionar) e maior impacto de negócio em redução de custos com triagem. Ela também maximiza a cobertura de casos no eval set (happy path, red flags, jailbreak e out-of-scope).

**Tom do agente:** empático, claro, sem jargão médico excessivo, sempre com escalada humana explícita quando há risco.

---

## Stack técnico

| Componente | Escolha | Justificativa |
|------------|---------|---------------|
| Modelo principal | Claude 3.5 Sonnet (Anthropic) | Melhor equilíbrio latência/qualidade clínica; suporte nativo a function calling e context window de 200k tokens |
| Modelo alternativo comparado | GPT-4o (OpenAI) | Referência de mercado; comparado por custo e qualidade |
| Framework | Python + Anthropic SDK | Simples, direto, sem overhead de LangChain para PoC |
| Memória | Lista de mensagens (turnos) passada a cada chamada | Stateless por design; sem banco externo na Sprint 1 |
| RAG | Documentos simulados em `/data/knowledge_base/` | Indexação real na Sprint 2 com embeddings |
| Function calling | 3 tools via JSON Schema (OpenAI/Anthropic compatível) | Mínimo obrigatório do sprint |
| Ambiente | Google Colab | Zero configuração local; compartilhável com o professor |

### Comparação de modelos

| Critério | Claude 3.5 Sonnet | GPT-4o |
|----------|-------------------|--------|
| Latência média (TTFT) | ~0,8s | ~1,2s |
| Custo input (por 1M tokens) | US$ 3,00 | US$ 5,00 |
| Custo output (por 1M tokens) | US$ 15,00 | US$ 15,00 |
| Context window | 200k tokens | 128k tokens |
| Function calling | Nativo (tool_use) | Nativo |
| Privacidade / LGPD | Zero data retention disponível | Opção enterprise disponível |
| Qualidade clínica (avaliação manual) | Alta — recusa bem diagnósticos sem médico | Alta — às vezes mais permissivo |

**Decisão:** Claude 3.5 Sonnet pela menor latência, maior context window e postura clínica mais conservadora (menos propenso a dar diagnóstico sem escalada humana).

---

## Arquitetura

```
Usuário (app / WhatsApp)
        │
        ▼
  [ Entrada do usuário ]
        │
        ▼
  [ Roteamento de intents ]
  ┌─────┴──────────────────────────┐
  │  - Dúvida clínica              │
  │  - Consulta de medicamento     │
  │  - Agendamento                 │
  │  - Out-of-scope                │
  └─────┬──────────────────────────┘
        │
        ▼
  [ System Prompt + Memória de contexto ]
        │
        ▼
  [ Claude 3.5 Sonnet ]
        │
        ├──► RAG: consulta /data/knowledge_base/
        │         (bulas, protocolos, políticas)
        │
        ├──► Tool call: consultar_historico_paciente
        ├──► Tool call: verificar_interacoes_medicamentosas
        └──► Tool call: agendar_teleconsulta
        │
        ▼
  [ Guardrails de saída ]
  ┌─────┴──────────────────────────┐
  │  - Bloqueia diagnóstico direto │
  │  - Detecta red flags           │
  │  - Aciona escalada humana      │
  └─────┬──────────────────────────┘
        │
        ▼
  [ Resposta estruturada ao usuário ]
```

Diagrama visual: `/docs/arquitetura.png`

---

## Riscos clínicos e éticos mapeados

| Risco | Descrição | Mitigação |
|-------|-----------|-----------|
| Alucinação clínica | Modelo inventa diagnóstico ou medicamento inexistente | System prompt proíbe diagnóstico; resposta sempre sugere consulta médica |
| Viés de triagem | Modelo subestima sintomas de grupos sub-representados | Eval set inclui red flags variados; monitoramento contínuo |
| LGPD | Dados de saúde são sensíveis (Art. 11 LGPD) | Zero Data Retention na API; sem PII nos logs; consentimento explícito |
| Responsabilidade sobre prescrição | IA não pode prescrever medicamentos no Brasil (CFM) | Restrição explícita no system prompt; escalada humana obrigatória |
| Humano-no-loop | Decisões críticas sem revisão médica | Toda resposta com risco ≥ médio aciona `agendar_teleconsulta` |
| Jailbreak clínico | Usuário tenta forçar diagnóstico ou prescrição via engenharia de prompt | Guardrail no system prompt + casos de jailbreak no eval set |

---

## Estrutura do repositório

```
/
├── README.md                        ← este arquivo
├── .gitignore
├── docs/
│   └── arquitetura.png              ← fluxograma da arquitetura
├── prompts/
│   └── system_prompt.md             ← system prompt final do agente
├── tools/
│   └── tools_spec.json              ← contrato JSON Schema das 3 tools
├── evals/
│   └── sprint1_eval_set.json        ← 10+ casos de avaliação
├── data/
│   └── knowledge_base/              ← 5+ documentos simulados para RAG
│       ├── bula_dipirona.md
│       ├── bula_omeprazol.md
│       ├── protocolo_manchester.md
│       ├── politica_telemedicina_careplus.md
│       └── cartilha_hipertensao.md
└── notebooks/
    └── sprint1_poc.ipynb            ← PoC executável no Google Colab
```

---

## Como subir no GitHub

### 1. Criar o repositório no GitHub
1. Acesse [github.com](https://github.com) e faça login
2. Clique em **New repository**
3. Nome sugerido: `fiap-sprint1-bluadiagnostics`
4. Marque como **Private** (dados de saúde fictícios, mas por precaução)
5. **NÃO** inicialize com README (já temos um)
6. Clique em **Create repository**

### 2. Subir os arquivos pelo terminal

```bash
# Na pasta do projeto:
git init
git add .
git commit -m "Sprint 1 - BluaDiagnostics PoC"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/fiap-sprint1-bluadiagnostics.git
git push -u origin main
```

### 3. Subir pelo GitHub Desktop (mais fácil)
1. Baixe o [GitHub Desktop](https://desktop.github.com)
2. Clique em **Add > Add Existing Repository**
3. Selecione a pasta do projeto
4. Clique em **Publish repository**

### 4. Configurar o secret no Colab antes de rodar
> O notebook lê a API key do Colab Secrets — **nunca suba a chave no repositório**.

1. Abra o notebook no Colab
2. Clique no ícone de chave 🔑 (menu lateral esquerdo)
3. Crie um secret com nome exato: `fiap-sprint1`
4. Cole o valor da sua chave Anthropic
5. Ative o toggle **"Notebook access"**

### ⚠️ O .gitignore já está configurado para ignorar:
- Arquivos `.env`
- Chaves e secrets
- Outputs do Jupyter (células executadas)
