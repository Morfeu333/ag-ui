# 🚀 Guia Completo AG-UI em Português

> **Para iniciantes que vêm do n8n e querem aprender a criar agentes de IA**

---

## 📖 Índice

1. [O que é AG-UI?](#o-que-é-ag-ui)
2. [Configuração Inicial](#configuração-inicial)
3. [Conceitos Fundamentais](#conceitos-fundamentais)
4. [Explorando o Dojo (Demos Interativas)](#explorando-o-dojo)
5. [Seu Primeiro Agente](#seu-primeiro-agente)
6. [Próximos Passos](#próximos-passos)

---

## 🤔 O que é AG-UI?

**AG-UI** é um protocolo que permite conectar **agentes de IA** (backends) a **interfaces de usuário** (frontends) de forma padronizada.

### Analogia com n8n:

| n8n | AG-UI |
|-----|-------|
| **Workflow** | **Agente** |
| **Nodes** (Email, HTTP, Database) | **Events** (mensagens, tools, state) |
| **Webhook** (entrada) | **Endpoint HTTP** (entrada) |
| **Output** (saída de dados) | **Stream de Events** (saída de eventos) |

### Exemplo Visual:

```
┌─────────────────┐          ┌──────────────────┐
│  Seu Frontend   │  ◄─────  │  Protocolo AG-UI │
│  (React, Next)  │  HTTP/   │  (16 tipos de    │
│                 │  SSE     │   eventos)       │
└─────────────────┘          └──────────────────┘
                                      ▲
                                      │
                             ┌────────┴────────┐
                             │  Seu Agente de  │
                             │  IA (Python,    │
                             │  TypeScript)    │
                             └─────────────────┘
```

**Resumo:** Seu agente emite eventos (texto, ferramentas, estado), e o AG-UI entrega esses eventos para o frontend em tempo real.

---

## ⚙️ Configuração Inicial

### Pré-requisitos:

- **Node.js 18+** (https://nodejs.org)
- **pnpm** (gerenciador de pacotes mais rápido)
- **Python 3.9+** (opcional, para exemplos Python)

### Passo 1: Instalar pnpm

```bash
npm install -g pnpm
```

### Passo 2: Clonar e Instalar o Repositório

```bash
# Se você ainda não clonou o repositório:
git clone https://github.com/CopilotKit/ag-ui.git
cd ag-ui/typescript-sdk

# Instalar dependências
pnpm install
```

### Passo 3: Executar o AG-UI Dojo

O **Dojo** é uma aplicação web com exemplos práticos de todos os frameworks suportados:

```bash
cd apps/dojo
pnpm dev
```

**Acesse:** http://localhost:3000

✅ Você verá uma interface com dezenas de exemplos interativos!

---

## 📚 Conceitos Fundamentais

### 1. Eventos (Events)

AG-UI funciona com **16 tipos de eventos**. Os principais são:

| Evento | Quando usar | Exemplo |
|--------|-------------|---------|
| `RUN_STARTED` | Início da execução do agente | "O agente começou a processar" |
| `TEXT_MESSAGE_START` | Início de uma mensagem | "Vou te explicar..." |
| `TEXT_MESSAGE_CONTENT` | Conteúdo da mensagem (streaming) | "O clima está..." |
| `TEXT_MESSAGE_END` | Fim da mensagem | "...ensolarado!" |
| `TOOL_CALL_START` | Agente vai chamar uma ferramenta | "Vou buscar o clima..." |
| `TOOL_CALL_END` | Ferramenta executada | "Clima encontrado!" |
| `RUN_FINISHED` | Agente terminou | "Execução completa" |

### 2. Agentes (Agents)

Um **agente** no AG-UI é qualquer código que:

1. Recebe uma entrada (`RunAgentInput`)
2. Processa com IA (LLM)
3. Emite eventos AG-UI
4. Retorna uma stream de eventos

**Estrutura básica:**

```typescript
class MeuAgente extends AbstractAgent {
  run(input: RunAgentInput): Observable<BaseEvent> {
    // 1. Recebe mensagens do usuário
    // 2. Processa com IA
    // 3. Emite eventos
    return eventStream;
  }
}
```

### 3. Transporte

AG-UI suporta múltiplos meios de comunicação:

- **SSE (Server-Sent Events)** - Padrão, funciona com HTTP
- **WebSockets** - Para comunicação bidirecional
- **HTTP Binary** - Para mensagens binárias

---

## 🎮 Explorando o Dojo

O Dojo está rodando em **http://localhost:3000**. Vamos explorar:

### Exemplos Disponíveis:

1. **Agentic Chat** - Chat básico com agente de IA
2. **Human in the Loop** - Agente pede aprovação do usuário
3. **Generative UI** - Agente cria interfaces dinâmicas
4. **Tool-Based UI** - Ferramentas que renderizam UI
5. **Shared State** - Estado compartilhado entre frontend e agente

### Como usar:

1. Clique em qualquer demo (ex: "LangGraph - Agentic Chat")
2. Digite uma mensagem no chat
3. Observe a resposta do agente
4. Clique em "View Source" para ver o código!

**Dica:** Explore os exemplos do **Mastra** (mais simples) ou **Server Starter** (mais básico).

---

## 🛠️ Seu Primeiro Agente

Vamos criar um agente simples do zero! Existem 3 caminhos:

### Opção A: CLI Automática (Recomendado)

```bash
# Cria um projeto completo com templates
npx create-ag-ui-app meu-primeiro-agente

# Escolha:
# - Framework: Mastra (mais fácil para iniciantes)
# - Template: Agentic Chat
```

Isso cria um projeto completo com frontend + backend pronto para rodar!

---

### Opção B: Exemplo Mastra (TypeScript)

**Mastra** é o framework mais parecido com n8n (visual, simples).

#### 1. Criar o agente:

```typescript
// src/mastra/agents/meu-agente.ts
import { openai } from "@ai-sdk/openai";
import { Agent } from "@mastra/core/agent";

export const meuAgente = new Agent({
  name: "Assistente Simples",
  instructions: `
    Você é um assistente útil que responde perguntas em português.
    Seja amigável e conciso.
  `,
  model: openai("gpt-4o-mini"), // ou outro modelo
  tools: {}, // Adicione ferramentas aqui
});
```

#### 2. Expor via HTTP:

```typescript
// src/index.ts
import { Mastra } from "@mastra/core/mastra";
import { meuAgente } from "./mastra/agents/meu-agente";

const mastra = new Mastra({
  agents: { meuAgente },
});

// Inicia servidor na porta 4111
mastra.serve({ port: 4111 });
```

#### 3. Rodar:

```bash
pnpm dev
```

**Pronto!** Seu agente está em `http://localhost:4111/meu-agente`

---

### Opção C: Exemplo Python Puro (Sem Framework)

Se você quer entender **exatamente** como AG-UI funciona, comece do zero:

#### 1. Instalar dependências:

```bash
cd typescript-sdk/integrations/server-starter/server/python
poetry install
```

#### 2. Ver o código (já pronto):

```python
# server/python/example_server/server.py
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse
from ag_ui.encoder import EventEncoder
from ag_ui.events import (
    RunStartedEvent,
    TextMessageStartEvent,
    TextMessageContentEvent,
    TextMessageEndEvent,
    RunFinishedEvent,
)

app = FastAPI()

@app.post("/")
async def agentic_chat(input_data: RunAgentInput, request: Request):
    encoder = EventEncoder(accept=request.headers.get("accept"))

    async def event_generator():
        # 1. Avisa que começou
        yield encoder.encode(RunStartedEvent(
            run_id=input_data.run_id,
            agent_name="Meu Agente"
        ))

        # 2. Inicia mensagem
        message_id = "msg-123"
        yield encoder.encode(TextMessageStartEvent(
            message_id=message_id,
            agent_name="Meu Agente"
        ))

        # 3. Envia conteúdo (pode ser em partes para streaming)
        yield encoder.encode(TextMessageContentEvent(
            message_id=message_id,
            content="Olá! Sou seu agente de IA."
        ))

        # 4. Finaliza mensagem
        yield encoder.encode(TextMessageEndEvent(
            message_id=message_id
        ))

        # 5. Avisa que terminou
        yield encoder.encode(RunFinishedEvent(
            run_id=input_data.run_id
        ))

    return StreamingResponse(
        event_generator(),
        media_type="text/event-stream"
    )
```

#### 3. Rodar:

```bash
poetry run dev
```

**Agente rodando em:** `http://localhost:8000`

#### 4. Testar no Dojo:

Abra o Dojo (localhost:3000), vá em "Custom Agent" e cole a URL `http://localhost:8000`

---

## 🎯 Próximos Passos

### 1. Adicionar Ferramentas (Tools)

Ferramentas permitem que o agente execute ações (buscar clima, consultar database, etc.)

**Exemplo Mastra:**

```typescript
// src/mastra/tools/clima-tool.ts
import { createTool } from "@mastra/core/tools";
import { z } from "zod";

export const climaTool = createTool({
  id: "buscar_clima",
  description: "Busca o clima de uma cidade",
  inputSchema: z.object({
    cidade: z.string().describe("Nome da cidade"),
  }),
  execute: async ({ context, input }) => {
    // Lógica para buscar clima (API externa)
    const clima = await fetch(`https://api.weather.com/${input.cidade}`);
    return clima.json();
  },
});

// Adicione ao agente:
export const meuAgente = new Agent({
  name: "Agente do Clima",
  tools: { climaTool }, // ← Aqui!
  // ...
});
```

### 2. Adicionar UI Generativa

Envie componentes React/Vue diretamente do agente:

```typescript
// No backend (Mastra):
yield encoder.encode(GenerativeUIEvent({
  component: "WeatherCard",
  props: { temperature: 25, city: "São Paulo" }
}));

// No frontend (React):
<WeatherCard temperature={25} city="São Paulo" />
```

### 3. Adicionar Estado Compartilhado

Sincronize estado entre frontend e backend:

```typescript
// Backend envia estado:
yield encoder.encode(StateSnapshotEvent({
  state: { contador: 0, tema: "dark" }
}));

// Frontend recebe e atualiza:
const [state, setState] = useState({ contador: 0, tema: "dark" });
```

### 4. Explorar Frameworks Avançados

Quando estiver confortável:

- **LangGraph** - Máquinas de estado complexas
- **CrewAI** - Múltiplos agentes trabalhando juntos
- **Pydantic AI** - Python produtivo e tipado

---

## 📖 Recursos Úteis

| Recurso | Link | Descrição |
|---------|------|-----------|
| **Documentação Oficial** | https://docs.ag-ui.com | Guias completos |
| **Dojo Online** | https://dojo.ag-ui.com | Demos ao vivo |
| **Discord** | https://discord.gg/Jd3FzfdJa8 | Comunidade |
| **GitHub** | https://github.com/CopilotKit/ag-ui | Código fonte |
| **Exemplos** | `/typescript-sdk/integrations/` | Códigos prontos |

---

## 🆘 Problemas Comuns

### Erro: "Command not found: pnpm"
```bash
npm install -g pnpm
```

### Erro: "Port 3000 already in use"
```bash
# Mata o processo na porta 3000
lsof -ti:3000 | xargs kill -9

# Ou use outra porta
pnpm dev -- -p 3001
```

### Erro: "Cannot find module '@ag-ui/core'"
```bash
cd typescript-sdk
pnpm install
```

### Dúvidas sobre n8n vs AG-UI

**n8n é para automações gerais** (email, databases, webhooks).
**AG-UI é para agentes conversacionais de IA** (chat, UI generativa, ferramentas).

Se você quer criar **agentes de IA que conversam com usuários**, AG-UI é a escolha certa!

---

## ✅ Checklist de Aprendizado

- [ ] Instalei pnpm e Node.js 18+
- [ ] Rodei o Dojo e explorei 3+ exemplos
- [ ] Entendi o conceito de "eventos" no AG-UI
- [ ] Criei meu primeiro agente (qualquer opção A, B ou C)
- [ ] Testei meu agente no Dojo ou frontend
- [ ] Li a documentação oficial (pelo menos "Introduction")
- [ ] Adicionei uma ferramenta (tool) ao meu agente
- [ ] Explorei um framework (Mastra ou outro)

---

## 🎓 Desafio Final

**Crie um agente de IA que:**

1. Responde perguntas sobre um tópico (ex: futebol, culinária)
2. Usa pelo menos 1 ferramenta (ex: buscar informações de API)
3. Funciona no Dojo local

**Tempo estimado:** 30-60 minutos

---

## 🚀 Próximo Nível

Quando dominar o básico:

1. **Deploy** - Coloque seu agente em produção (Vercel, Railway)
2. **Frontend Customizado** - Crie sua própria UI com React
3. **Múltiplos Agentes** - Use CrewAI para coordenar agentes
4. **Integração com n8n** - Crie um middleware AG-UI ↔ n8n

---

**Bom aprendizado! 🎉**

Se tiver dúvidas, abra uma issue no GitHub ou pergunte no Discord da comunidade AG-UI.
