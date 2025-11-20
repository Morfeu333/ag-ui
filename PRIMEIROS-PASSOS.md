# 🚀 Primeiros Passos Práticos

## ✅ O que você já tem funcionando:

1. ✅ Repositório instalado
2. ✅ Dependências instaladas
3. ✅ **AG-UI Dojo rodando em http://localhost:3000**

---

## 📋 Próximos 3 Passos (15 minutos cada):

### **PASSO 1: Explore o Dojo (15 min)**

O Dojo está rodando! Abra seu navegador e acesse:

```
http://localhost:3000
```

**O que fazer:**

1. **Clique em qualquer demo** (recomendo começar com "Mastra - Agentic Chat")
2. **Digite uma mensagem** no chat e veja a resposta do agente
3. **Clique em "View Source"** para ver o código por trás do agente
4. **Teste 3-5 demos diferentes** para entender as capacidades:
   - Agentic Chat (chat básico)
   - Human in the Loop (agente pede aprovação)
   - Tool-Based UI (ferramentas com interface)
   - Shared State (estado sincronizado)

**Resultado esperado:** Você vai entender como agentes AG-UI funcionam na prática.

---

### **PASSO 2: Crie Seu Primeiro Projeto (15 min)**

Vamos criar um projeto do zero usando a CLI oficial:

```bash
# Volte para o diretório principal
cd /home/user

# Crie um novo projeto AG-UI
npx create-ag-ui-app meu-primeiro-agente

# Durante a instalação, escolha:
# - Framework: Mastra (mais fácil)
# - Template: Agentic Chat
# - Package manager: pnpm
```

Depois de criado:

```bash
cd meu-primeiro-agente

# Instale dependências
pnpm install

# Configure sua API key da OpenAI (obrigatório)
cp .env.example .env
nano .env  # Adicione sua OPENAI_API_KEY

# Rode o projeto
pnpm dev
```

**O que vai acontecer:**

- Frontend (Next.js) vai rodar em `http://localhost:3000`
- Backend (Mastra) vai rodar em `http://localhost:4111`
- Você terá um chat funcional com um agente de IA!

**Resultado esperado:** Seu primeiro agente funcionando end-to-end.

---

### **PASSO 3: Personalize o Agente (15 min)**

Agora que você tem um projeto funcionando, vamos personalizá-lo:

**3.1. Edite as instruções do agente:**

```bash
# Abra o arquivo do agente
nano src/mastra/agents/agentic-chat.ts
```

Modifique o campo `instructions`:

```typescript
instructions: `
  Você é um assistente especializado em [SEU TÓPICO AQUI].
  Responda sempre em português do Brasil.
  Seja amigável e use exemplos práticos.
`
```

**3.2. Adicione uma ferramenta simples:**

Crie um arquivo `src/mastra/tools/exemplo-tool.ts`:

```typescript
import { createTool } from "@mastra/core/tools";
import { z } from "zod";

export const exemploTool = createTool({
  id: "calcular_dobro",
  description: "Calcula o dobro de um número",
  inputSchema: z.object({
    numero: z.number().describe("Número a ser dobrado"),
  }),
  execute: async ({ input }) => {
    return { resultado: input.numero * 2 };
  },
});
```

Depois, adicione a tool ao agente:

```typescript
import { exemploTool } from "../tools/exemplo-tool";

export const agenticChatAgent = new Agent({
  // ... configurações anteriores
  tools: { exemploTool }, // ← Adicione aqui
});
```

**3.3. Teste:**

```bash
# Reinicie o servidor
# Ctrl+C para parar, depois:
pnpm dev

# No chat, digite:
# "Qual é o dobro de 25?"
# O agente vai usar sua ferramenta!
```

**Resultado esperado:** Você entendeu como personalizar agentes e adicionar ferramentas.

---

## 🎯 Desafios Opcionais:

### **Desafio 1: Agente Multi-Ferramentas**

Adicione 3 ferramentas diferentes:
- Uma que busca dados de uma API pública (ex: clima, moeda)
- Uma que faz cálculos
- Uma que retorna informações estáticas (ex: lista de produtos)

### **Desafio 2: Explore Outro Framework**

Teste um dos outros frameworks disponíveis:

```bash
# Exemplos já prontos em:
cd /home/user/ag-ui/typescript-sdk/integrations

# Frameworks disponíveis:
# - langgraph (Python + FastAPI)
# - pydantic-ai (Python moderno)
# - crewai (múltiplos agentes)
# - llamaindex (RAG e busca)
```

Para rodar qualquer exemplo Python:

```bash
cd integrations/[nome-do-framework]/server/python
poetry install
poetry run dev
```

### **Desafio 3: Crie uma UI Generativa**

Faça o agente enviar um componente React customizado:

```typescript
// No backend, retorne um evento de UI generativa
// (veja exemplos em integrations/mastra/example/src/mastra/agents/tool-based-generative-ui.ts)
```

---

## 📚 Referências Rápidas:

### **Comandos Úteis:**

```bash
# Ver todos os processos rodando
ps aux | grep node

# Matar processo em uma porta específica
lsof -ti:3000 | xargs kill -9

# Reinstalar dependências
rm -rf node_modules && pnpm install

# Limpar cache de build
pnpm clean
```

### **Estrutura de Arquivos Importante:**

```
meu-primeiro-agente/
├── src/
│   ├── mastra/
│   │   ├── agents/       ← Seus agentes aqui
│   │   ├── tools/        ← Suas ferramentas aqui
│   │   └── index.ts      ← Configuração do Mastra
│   └── app/              ← Frontend Next.js
├── .env                  ← API keys (NUNCA commitar!)
└── package.json
```

### **Eventos AG-UI Mais Usados:**

| Evento | Quando usar |
|--------|-------------|
| `RUN_STARTED` | Agente começou a processar |
| `TEXT_MESSAGE_START` | Começou a escrever uma mensagem |
| `TEXT_MESSAGE_CONTENT` | Parte do conteúdo da mensagem |
| `TEXT_MESSAGE_END` | Terminou a mensagem |
| `TOOL_CALL_START` | Vai executar uma ferramenta |
| `TOOL_CALL_END` | Ferramenta executada |
| `RUN_FINISHED` | Agente terminou tudo |

---

## 🆘 Precisa de Ajuda?

### **Documentação:**
- **Guia Completo (PT-BR):** `/home/user/ag-ui/GUIA-PORTUGUES.md`
- **Docs Oficiais:** https://docs.ag-ui.com
- **Discord:** https://discord.gg/Jd3FzfdJa8

### **Erros Comuns:**

**"Module not found":**
```bash
pnpm install
```

**"Port already in use":**
```bash
lsof -ti:[PORTA] | xargs kill -9
```

**"API key not found":**
```bash
# Certifique-se de ter um arquivo .env com:
OPENAI_API_KEY=sk-...
```

---

## ✅ Checklist de Conclusão:

- [ ] Explorei pelo menos 3 demos no Dojo
- [ ] Criei meu primeiro projeto com `create-ag-ui-app`
- [ ] Configurei minha API key da OpenAI
- [ ] Testei o chat funcionando
- [ ] Personalizei as instruções do agente
- [ ] Adicionei pelo menos 1 ferramenta
- [ ] Li o GUIA-PORTUGUES.md completo

---

**🎉 Parabéns! Você completou os primeiros passos com AG-UI!**

**Próximo passo:** Leia a [documentação oficial](https://docs.ag-ui.com) para aprender sobre recursos avançados como UI generativa, múltiplos agentes, e deploy em produção.
