# 🎯 LEIA-ME PRIMEIRO - Guia AG-UI em Português

**Bem-vindo ao AG-UI!** Este repositório agora tem documentação completa em português para você.

---

## 📚 Documentação Disponível

Criamos **4 documentos** para você aprender AG-UI do zero:

### 1. **LEIA-ME-PRIMEIRO.md** (este arquivo)
👉 Visão geral e índice de toda a documentação

### 2. **GUIA-PORTUGUES.md**
👉 Guia completo e didático sobre AG-UI
- O que é AG-UI?
- Como funciona?
- Conceitos fundamentais
- Frameworks disponíveis
- Comparação com n8n
- Recursos úteis

### 3. **PRIMEIROS-PASSOS.md**
👉 Tutorial prático passo a passo (45 minutos)
- Passo 1: Explorar o Dojo (15 min)
- Passo 2: Criar seu primeiro projeto (15 min)
- Passo 3: Personalizar o agente (15 min)
- Desafios práticos
- Checklist de conclusão

### 4. **EXEMPLOS-CODIGO.md**
👉 Códigos prontos para copiar e colar
- Agente básico (Mastra/TypeScript)
- Agente com ferramentas
- Agente Python puro
- Agente com múltiplas ferramentas
- Frontend React customizado

---

## 🚀 Por Onde Começar?

### Se você é TOTAL INICIANTE:

```
1. Leia: GUIA-PORTUGUES.md (20 min)
2. Siga: PRIMEIROS-PASSOS.md (45 min)
3. Copie código: EXEMPLOS-CODIGO.md (quando precisar)
```

### Se você JÁ SABE programação:

```
1. Abra o Dojo: http://localhost:3000
2. Explore 3-5 demos interativas
3. Copie código de EXEMPLOS-CODIGO.md
4. Rode: npx create-ag-ui-app meu-agente
```

### Se você QUER CONTRIBUIR:

```
1. Leia: CONTRIBUTING.md
2. Leia: CLAUDE.md (comandos de desenvolvimento)
3. Escolha uma issue no GitHub
```

---

## ✅ O que você JÁ TEM funcionando:

1. ✅ **Repositório instalado** (`/home/user/ag-ui`)
2. ✅ **Dependências instaladas** (2056 pacotes via pnpm)
3. ✅ **AG-UI Dojo rodando** em http://localhost:3000
4. ✅ **Documentação completa em português** (4 arquivos)

---

## 🎮 Acesse o Dojo AGORA

O **AG-UI Dojo** é uma aplicação web interativa com dezenas de exemplos funcionais.

**URL:** http://localhost:3000

**O que fazer:**
1. Abra o navegador
2. Clique em qualquer demo (recomendo "Mastra - Agentic Chat")
3. Digite uma mensagem e veja a resposta
4. Clique em "View Source" para ver o código

---

## 🗺️ Estrutura do Repositório

```
/home/user/ag-ui/
│
├── 📄 LEIA-ME-PRIMEIRO.md         ← Você está aqui!
├── 📄 GUIA-PORTUGUES.md           ← Guia completo teórico
├── 📄 PRIMEIROS-PASSOS.md         ← Tutorial prático passo a passo
├── 📄 EXEMPLOS-CODIGO.md          ← Códigos prontos para copiar
│
├── 📄 README.md                   ← Documentação oficial (inglês)
├── 📄 CLAUDE.md                   ← Guia de desenvolvimento
├── 📄 CONTRIBUTING.md             ← Como contribuir
│
├── 📁 typescript-sdk/
│   ├── 📁 apps/
│   │   └── 📁 dojo/               ← Aplicação de demos (rodando!)
│   ├── 📁 packages/               ← Pacotes core do AG-UI
│   └── 📁 integrations/           ← 13+ frameworks integrados
│       ├── mastra/                ← Framework mais fácil
│       ├── langgraph/
│       ├── crewai/
│       ├── pydantic-ai/
│       ├── server-starter/        ← Exemplo mais básico
│       └── ...
│
├── 📁 python-sdk/                 ← SDK Python
├── 📁 docs/                       ← Documentação (fonte do site)
└── 📁 sdks/                       ← SDKs de outras linguagens (Kotlin)
```

---

## 🎯 Próximos Passos (Escolha UM):

### Opção A: Aprendizado Guiado (Recomendado)
```bash
# 1. Abra o guia completo
cat GUIA-PORTUGUES.md

# 2. Siga o tutorial prático
cat PRIMEIROS-PASSOS.md

# 3. Explore o Dojo
open http://localhost:3000  # (ou acesse manualmente)
```

### Opção B: Criar Projeto Agora
```bash
# Saia do repositório AG-UI
cd /home/user

# Crie seu primeiro projeto
npx create-ag-ui-app meu-primeiro-agente

# Escolha:
# - Framework: Mastra
# - Template: Agentic Chat
# - Package manager: pnpm

# Entre no projeto
cd meu-primeiro-agente

# Configure sua chave da OpenAI
cp .env.example .env
nano .env  # Adicione: OPENAI_API_KEY=sk-...

# Rode
pnpm install
pnpm dev

# Frontend: http://localhost:3000
# Backend: http://localhost:4111
```

### Opção C: Explorar Exemplos
```bash
# Veja todos os frameworks disponíveis
ls -la typescript-sdk/integrations/

# Rode um exemplo específico (ex: Mastra)
cd typescript-sdk/integrations/mastra/server/typescript
pnpm install
pnpm dev

# Teste no Dojo: http://localhost:3000
```

---

## 🆘 Precisa de Ajuda?

### Documentação:
- **GUIA-PORTUGUES.md** - Conceitos e fundamentos
- **PRIMEIROS-PASSOS.md** - Tutorial prático
- **EXEMPLOS-CODIGO.md** - Códigos prontos
- **Docs Oficiais** - https://docs.ag-ui.com

### Comunidade:
- **Discord** - https://discord.gg/Jd3FzfdJa8
- **GitHub Issues** - https://github.com/CopilotKit/ag-ui/issues
- **Twitter** - https://x.com/CopilotKit

### Erros Comuns:

**"Cannot find module"**
```bash
cd typescript-sdk
pnpm install
```

**"Port 3000 already in use"**
```bash
lsof -ti:3000 | xargs kill -9
pnpm dev
```

**"API key not found"**
```bash
# Crie arquivo .env com:
echo "OPENAI_API_KEY=sk-sua-chave-aqui" > .env
```

---

## 🎓 Ordem de Leitura Recomendada

Para **iniciantes totais** (vem do n8n):

```
1. LEIA-ME-PRIMEIRO.md          ← (5 min) Você está aqui!
2. GUIA-PORTUGUES.md            ← (20 min) Entenda os conceitos
3. Explore o Dojo               ← (15 min) http://localhost:3000
4. PRIMEIROS-PASSOS.md          ← (45 min) Tutorial prático
5. EXEMPLOS-CODIGO.md           ← (quando precisar de código)
```

Para **desenvolvedores experientes**:

```
1. LEIA-ME-PRIMEIRO.md          ← (5 min)
2. Explore o Dojo               ← (10 min)
3. EXEMPLOS-CODIGO.md           ← (10 min) Copie e cole código
4. npx create-ag-ui-app         ← (crie seu projeto)
5. Docs oficiais                ← (recursos avançados)
```

---

## 📊 Frameworks Disponíveis (Escolha um para começar)

| Framework | Dificuldade | Melhor para | Linguagem |
|-----------|-------------|-------------|-----------|
| **Mastra** | ⭐ Fácil | Iniciantes TypeScript | TypeScript |
| **Server Starter** | ⭐ Fácil | Aprender o protocolo | Python/TS |
| **Pydantic AI** | ⭐⭐ Média | Python moderno | Python |
| **LangGraph** | ⭐⭐⭐ Avançado | Máquinas de estado | Python |
| **CrewAI** | ⭐⭐⭐ Avançado | Múltiplos agentes | Python |

**Recomendação para n8n users:** Comece com **Mastra** (TypeScript) ou **Server Starter** (Python).

---

## ✅ Checklist de Início

- [ ] Li este arquivo (LEIA-ME-PRIMEIRO.md)
- [ ] Acessei o Dojo em http://localhost:3000
- [ ] Explorei pelo menos 2 demos no Dojo
- [ ] Escolhi qual framework vou usar
- [ ] Li o GUIA-PORTUGUES.md OU PRIMEIROS-PASSOS.md
- [ ] Criei meu primeiro projeto OU rodei um exemplo

---

## 🎉 Você está pronto!

**Tudo que você precisa está neste repositório:**

✅ Dojo interativo rodando
✅ 4 documentos em português
✅ 13+ frameworks prontos para usar
✅ Centenas de exemplos de código
✅ Comunidade ativa no Discord

**Escolha seu próximo passo acima e comece a criar agentes de IA incríveis!**

---

**Dúvidas? Abra uma issue ou pergunte no Discord:** https://discord.gg/Jd3FzfdJa8

**Bom aprendizado! 🚀**
