# 💻 Exemplos de Código Completos

## 📋 Índice

1. [Agente Básico (Mastra/TypeScript)](#agente-básico-mastra)
2. [Agente com Ferramenta (Mastra)](#agente-com-ferramenta-mastra)
3. [Agente Básico (Python Puro)](#agente-básico-python)
4. [Agente com Múltiplas Ferramentas](#agente-com-múltiplas-ferramentas)
5. [Frontend React Customizado](#frontend-react-customizado)

---

## 🟦 Agente Básico (Mastra)

**Arquivo:** `src/mastra/agents/assistente-basico.ts`

```typescript
import { openai } from "@ai-sdk/openai";
import { Agent } from "@mastra/core/agent";

export const assistenteBasico = new Agent({
  name: "Assistente Básico",
  instructions: `
    Você é um assistente útil que responde perguntas em português do Brasil.
    Seja amigável, educado e conciso nas respostas.
    Se não souber algo, admita honestamente.
  `,
  model: openai("gpt-4o-mini"),
  tools: {}, // Sem ferramentas por enquanto
});
```

**Como usar:**

1. Crie o arquivo acima
2. Registre em `src/mastra/index.ts`:

```typescript
import { Mastra } from "@mastra/core/mastra";
import { assistenteBasico } from "./agents/assistente-basico";

export const mastra = new Mastra({
  agents: { assistenteBasico },
});
```

3. Rode: `pnpm dev`
4. Acesse: `http://localhost:4111/assistente-basico`

---

## 🛠️ Agente com Ferramenta (Mastra)

### **Passo 1: Criar a Ferramenta**

**Arquivo:** `src/mastra/tools/calculadora.ts`

```typescript
import { createTool } from "@mastra/core/tools";
import { z } from "zod";

export const calculadoraTool = createTool({
  id: "calculadora",
  description: "Realiza operações matemáticas básicas (soma, subtração, multiplicação, divisão)",
  inputSchema: z.object({
    operacao: z.enum(["soma", "subtracao", "multiplicacao", "divisao"])
      .describe("Tipo de operação matemática"),
    numero1: z.number().describe("Primeiro número"),
    numero2: z.number().describe("Segundo número"),
  }),
  execute: async ({ input }) => {
    const { operacao, numero1, numero2 } = input;

    let resultado: number;
    switch (operacao) {
      case "soma":
        resultado = numero1 + numero2;
        break;
      case "subtracao":
        resultado = numero1 - numero2;
        break;
      case "multiplicacao":
        resultado = numero1 * numero2;
        break;
      case "divisao":
        if (numero2 === 0) {
          throw new Error("Divisão por zero não é permitida");
        }
        resultado = numero1 / numero2;
        break;
    }

    return {
      operacao,
      numero1,
      numero2,
      resultado,
      mensagem: `${numero1} ${operacao} ${numero2} = ${resultado}`
    };
  },
});
```

### **Passo 2: Criar o Agente**

**Arquivo:** `src/mastra/agents/agente-calculadora.ts`

```typescript
import { openai } from "@ai-sdk/openai";
import { Agent } from "@mastra/core/agent";
import { calculadoraTool } from "../tools/calculadora";

export const agenteCalculadora = new Agent({
  name: "Assistente de Matemática",
  instructions: `
    Você é um assistente especializado em ajudar com cálculos matemáticos.

    Quando o usuário pedir para fazer uma conta, use a ferramenta 'calculadora'.
    Sempre explique o resultado de forma clara e educativa.

    Exemplos de perguntas que você pode responder:
    - "Quanto é 25 + 37?"
    - "Divida 100 por 4"
    - "Multiplique 7 por 8"
  `,
  model: openai("gpt-4o-mini"),
  tools: { calculadoraTool }, // ← Ferramenta registrada aqui
});
```

### **Passo 3: Registrar**

**Arquivo:** `src/mastra/index.ts`

```typescript
import { Mastra } from "@mastra/core/mastra";
import { agenteCalculadora } from "./agents/agente-calculadora";

export const mastra = new Mastra({
  agents: { agenteCalculadora },
});
```

### **Testar:**

```bash
pnpm dev

# No chat, digite:
# "Quanto é 45 + 28?"
# O agente vai usar a ferramenta automaticamente!
```

---

## 🐍 Agente Básico (Python)

**Arquivo:** `server.py`

```python
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse
from pydantic import BaseModel
from typing import List, Dict, Any, Optional
import uuid

app = FastAPI()

# Modelos de dados
class Message(BaseModel):
    role: str
    content: str

class RunAgentInput(BaseModel):
    messages: List[Message]
    run_id: str
    thread_id: str
    state: Optional[Dict[str, Any]] = None

# Encoder simples para SSE
class EventEncoder:
    def __init__(self, accept: str = "text/event-stream"):
        self.accept = accept

    def encode(self, event: dict) -> str:
        if self.accept == "text/event-stream":
            event_type = event["type"]
            data = str(event)
            return f"event: {event_type}\ndata: {data}\n\n"
        return ""

# Rota principal
@app.post("/")
async def agentic_chat(input_data: RunAgentInput, request: Request):
    encoder = EventEncoder(accept=request.headers.get("accept", "text/event-stream"))

    async def event_generator():
        # 1. Evento: RUN_STARTED
        yield encoder.encode({
            "type": "RUN_STARTED",
            "run_id": input_data.run_id,
            "agent_name": "Meu Agente Python"
        })

        # 2. Evento: TEXT_MESSAGE_START
        message_id = str(uuid.uuid4())
        yield encoder.encode({
            "type": "TEXT_MESSAGE_START",
            "message_id": message_id,
            "agent_name": "Meu Agente Python",
            "role": "assistant"
        })

        # 3. Evento: TEXT_MESSAGE_CONTENT
        # Aqui você pode integrar com OpenAI, Anthropic, etc.
        ultima_mensagem = input_data.messages[-1].content
        resposta = f"Você disse: '{ultima_mensagem}'. Sou um agente Python simples!"

        yield encoder.encode({
            "type": "TEXT_MESSAGE_CONTENT",
            "message_id": message_id,
            "content": resposta
        })

        # 4. Evento: TEXT_MESSAGE_END
        yield encoder.encode({
            "type": "TEXT_MESSAGE_END",
            "message_id": message_id
        })

        # 5. Evento: RUN_FINISHED
        yield encoder.encode({
            "type": "RUN_FINISHED",
            "run_id": input_data.run_id
        })

    return StreamingResponse(
        event_generator(),
        media_type="text/event-stream"
    )

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

**Instalar e Rodar:**

```bash
# Instalar dependências
pip install fastapi uvicorn pydantic

# Rodar servidor
python server.py

# Acesso: http://localhost:8000
```

---

## 🔧 Agente com Múltiplas Ferramentas

**Exemplo:** Agente que busca clima, moeda e faz cálculos

**Arquivo:** `src/mastra/tools/index.ts`

```typescript
import { createTool } from "@mastra/core/tools";
import { z } from "zod";

// Tool 1: Buscar Clima
export const climaTool = createTool({
  id: "buscar_clima",
  description: "Busca informações de clima para uma cidade",
  inputSchema: z.object({
    cidade: z.string().describe("Nome da cidade em português"),
  }),
  execute: async ({ input }) => {
    // Em produção, use uma API real como OpenWeatherMap
    const climas = {
      "sao paulo": { temperatura: 25, condicao: "ensolarado", umidade: 60 },
      "rio de janeiro": { temperatura: 30, condicao: "parcialmente nublado", umidade: 70 },
      "curitiba": { temperatura: 18, condicao: "chuvoso", umidade: 80 },
    };

    const cidade_lower = input.cidade.toLowerCase();
    const clima = climas[cidade_lower] || {
      temperatura: 22,
      condicao: "dados não disponíveis",
      umidade: 50
    };

    return clima;
  },
});

// Tool 2: Converter Moeda
export const moedaTool = createTool({
  id: "converter_moeda",
  description: "Converte valores entre moedas (BRL, USD, EUR)",
  inputSchema: z.object({
    valor: z.number().describe("Valor a ser convertido"),
    de: z.enum(["BRL", "USD", "EUR"]).describe("Moeda de origem"),
    para: z.enum(["BRL", "USD", "EUR"]).describe("Moeda de destino"),
  }),
  execute: async ({ input }) => {
    // Taxas fictícias (em produção, use API real)
    const taxas = {
      BRL: 1,
      USD: 5.5,
      EUR: 6.0,
    };

    const valor_brl = input.valor * taxas[input.de];
    const resultado = valor_brl / taxas[input.para];

    return {
      valor_original: input.valor,
      moeda_original: input.de,
      valor_convertido: resultado.toFixed(2),
      moeda_destino: input.para,
    };
  },
});

// Tool 3: Calcular Idade
export const idadeTool = createTool({
  id: "calcular_idade",
  description: "Calcula a idade de uma pessoa baseado no ano de nascimento",
  inputSchema: z.object({
    ano_nascimento: z.number().describe("Ano de nascimento"),
  }),
  execute: async ({ input }) => {
    const ano_atual = new Date().getFullYear();
    const idade = ano_atual - input.ano_nascimento;

    return {
      ano_nascimento: input.ano_nascimento,
      ano_atual,
      idade,
      mensagem: `Pessoa nascida em ${input.ano_nascimento} tem ${idade} anos em ${ano_atual}`
    };
  },
});
```

**Agente que usa todas as ferramentas:**

```typescript
import { openai } from "@ai-sdk/openai";
import { Agent } from "@mastra/core/agent";
import { climaTool, moedaTool, idadeTool } from "../tools";

export const agenteCompleto = new Agent({
  name: "Assistente Multifuncional",
  instructions: `
    Você é um assistente completo que pode:
    1. Informar o clima de cidades brasileiras
    2. Converter valores entre moedas (BRL, USD, EUR)
    3. Calcular idades baseado no ano de nascimento

    Use as ferramentas disponíveis quando apropriado.
    Sempre responda em português do Brasil de forma clara e amigável.
  `,
  model: openai("gpt-4o-mini"),
  tools: {
    climaTool,
    moedaTool,
    idadeTool,
  },
});
```

**Testar:**

```bash
pnpm dev

# Perguntas para testar:
# - "Qual é o clima em São Paulo?"
# - "Converta 100 dólares para reais"
# - "Quantos anos tem alguém nascido em 1990?"
```

---

## ⚛️ Frontend React Customizado

**Arquivo:** `src/app/page.tsx`

```typescript
'use client';

import { useState } from 'react';
import { HttpAgent } from '@ag-ui/client';

export default function ChatPage() {
  const [messages, setMessages] = useState<Array<{role: string, content: string}>>([]);
  const [input, setInput] = useState('');
  const [loading, setLoading] = useState(false);

  const agent = new HttpAgent({
    url: 'http://localhost:4111/agenteCompleto',
  });

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!input.trim() || loading) return;

    const userMessage = { role: 'user', content: input };
    setMessages(prev => [...prev, userMessage]);
    setInput('');
    setLoading(true);

    let assistantMessage = { role: 'assistant', content: '' };

    try {
      const stream = agent.run({
        messages: [...messages, userMessage],
        thread_id: 'thread-123',
        run_id: `run-${Date.now()}`,
      });

      stream.subscribe({
        next: (event) => {
          if (event.type === 'TEXT_MESSAGE_CONTENT') {
            assistantMessage.content += event.content;
            setMessages(prev => {
              const newMessages = [...prev];
              if (newMessages[newMessages.length - 1]?.role === 'assistant') {
                newMessages[newMessages.length - 1] = { ...assistantMessage };
              } else {
                newMessages.push({ ...assistantMessage });
              }
              return newMessages;
            });
          }
        },
        complete: () => {
          setLoading(false);
        },
        error: (err) => {
          console.error('Erro:', err);
          setLoading(false);
        },
      });
    } catch (error) {
      console.error('Erro ao enviar mensagem:', error);
      setLoading(false);
    }
  };

  return (
    <div className="flex flex-col h-screen max-w-2xl mx-auto p-4">
      <h1 className="text-2xl font-bold mb-4">Chat com Agente AG-UI</h1>

      {/* Área de mensagens */}
      <div className="flex-1 overflow-y-auto mb-4 space-y-4">
        {messages.map((msg, idx) => (
          <div
            key={idx}
            className={`p-3 rounded-lg ${
              msg.role === 'user'
                ? 'bg-blue-500 text-white ml-auto max-w-[80%]'
                : 'bg-gray-200 mr-auto max-w-[80%]'
            }`}
          >
            <strong>{msg.role === 'user' ? 'Você' : 'Agente'}:</strong>
            <p>{msg.content}</p>
          </div>
        ))}
        {loading && (
          <div className="bg-gray-200 p-3 rounded-lg mr-auto max-w-[80%]">
            Digitando...
          </div>
        )}
      </div>

      {/* Input */}
      <form onSubmit={handleSubmit} className="flex gap-2">
        <input
          type="text"
          value={input}
          onChange={(e) => setInput(e.target.value)}
          placeholder="Digite sua mensagem..."
          className="flex-1 border rounded-lg px-4 py-2"
          disabled={loading}
        />
        <button
          type="submit"
          disabled={loading}
          className="bg-blue-500 text-white px-6 py-2 rounded-lg hover:bg-blue-600 disabled:opacity-50"
        >
          Enviar
        </button>
      </form>
    </div>
  );
}
```

---

## 🎯 Como Usar Estes Exemplos

### 1. **Copiar e Colar**
Copie o código que você quer e cole nos arquivos correspondentes do seu projeto.

### 2. **Instalar Dependências**
```bash
pnpm install
```

### 3. **Configurar .env**
```bash
# .env
OPENAI_API_KEY=sk-sua-chave-aqui
```

### 4. **Rodar**
```bash
pnpm dev
```

---

## 📚 Recursos Adicionais

- **Mais exemplos:** `/typescript-sdk/integrations/`
- **Documentação:** https://docs.ag-ui.com
- **Guia completo:** `/home/user/ag-ui/GUIA-PORTUGUES.md`

---

**🎉 Bons estudos! Copie, cole e customize à vontade!**
