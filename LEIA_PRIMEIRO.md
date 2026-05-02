# 🚀 CÓPIA MVP MERCADO COTAÇÃO - PARA VERDETE IA

**Data de Criação:** 08 de Março de 2026  
**Status:** Pronto para Verdete IA implementar  
**Tamanho do Trabalho:** ~40-50 horas de desenvolvimento

---

## ⚡ AÇÃO IMEDIATA

**LEIA PRIMEIRO:**
```
📄 PROMPT_VERDETE_IA_COMPLETO.md
```

Este arquivo contém:
- ✅ Contexto completo do projeto
- ✅ Todas as 4 funções principais explicadas
- ✅ Lógica dos dois painéis (Cliente & Fornecedor)
- ✅ Checklist técnico completo
- ✅ Instruções de implementação
- ✅ Estrutura de pastas esperada
- ✅ Variáveis de ambiente
- ✅ Como proceder (ordem exata)

**NÃO COMECE NADA antes de ler esse arquivo completamente.**

---

## 📋 O QUE FAZER (RESUMO RÁPIDO)

1. **Leia** `PROMPT_VERDETE_IA_COMPLETO.md` (40 min)
2. **Clone/Extraia** este zip na sua máquina
3. **Instale dependências:** `npm install` na raiz e subpastas
4. **Implemente:**
   - Services (rfq, proposal, ranking, order, socket)
   - ClientDashboard (5 seções)
   - SupplierDashboard (5 seções)
   - Voice Input (adicional)
5. **Teste** localmente (`npm run dev`)
6. **Build** (`npm run build`)
7. **Push** para GitHub (`git push origin main`)
8. **Reporte** quando pronto

---

## 📁 ESTRUTURA ENCONTRADA

```
Cópia MVP Mercado Cotação/
├── PROMPT_VERDETE_IA_COMPLETO.md   ← LEIA ISTO PRIMEIRO
├── README.md (este arquivo)
│
├── backend/
│   ├── src/
│   │   ├── index.ts (Express + Socket.IO)
│   │   ├── routes/ (54+ endpoints prontos)
│   │   ├── services/ (IA ranking pronta)
│   │   └── prisma/ (24 modelos)
│   ├── package.json
│   └── dist/ (compilado)
│
├── frontend/
│   ├── src/
│   │   ├── pages/ (4 páginas base)
│   │   ├── components/ (componentes base)
│   │   ├── services/ (API client)
│   │   └── types/ (tipos TS)
│   ├── package.json
│   └── vite.config.ts
│
├── package.json (raiz - monorepo)
├── render.yaml (deploy Render)
└── ... outras docs
```

---

## 🏃 COMEÇAR AGORA

### Passo 1: Extrair ZIP
```bash
unzip "Cópia MVP Mercado Cotação.zip" -d ~/projects/
cd ~/projects/mercado-cotacao-mvp
```

### Passo 2: Ler Prompt Completo
```bash
# Abra em seu editor favorito:
PROMPT_VERDETE_IA_COMPLETO.md
```

**Tempo sugerido:** 40-50 minutos leitura atenta

### Passo 3: Instalar Dependências
```bash
npm install                    # Raiz
cd backend && npm install      # Backend
cd ../frontend && npm install  # Frontend
```

### Passo 4: Verificar Backend
```bash
cd backend
npm run build    # Deve compilar sem erros
npm run dev      # Deve rodar em http://localhost:3001
```

### Passo 5: Verificar Frontend
```bash
cd frontend
npm run dev      # Deve rodar em http://localhost:5173
```

### Passo 6: Começar Implementação
- Siga os PRIORIDADEs no `PROMPT_VERDETE_IA_COMPLETO.md`
- Implemente services primeiro
- Depois componentes
- Teste cada feature

---

## 🎓 CONTEXTO QUICK

**Este projeto é:**
- ✅ Uma plataforma enterprise de **Gestão de Cotações em Leilão**
- ✅ Backend pronto 100% (Express + Prisma + IA ranking)
- ✅ Frontend 50% (estrutura OK, precisa refino)
- ✅ Hospedado em Render + Supabase
- ✅ Dois painéis: Cliente e Fornecedor

**O que você precisa fazer:**
- ✅ Refinar frontend para padrão enterprise
- ✅ Conectar painel cliente ao backend
- ✅ Conectar painel fornecedor ao backend
- ✅ Implementar WebSocket (stream ao vivo)
- ✅ Implementar voice input (adicional)
- ✅ Implementar 4 funções principais (Leilão, Stream, Ranking IA, Pedidos)

**Resultado final:**
- ✅ Produto pronto para produção
- ✅ Dois painéis 100% funcionais
- ✅ Conexões todas teste (cliente ↔ backend ↔ fornecedor)
- ✅ Deploy em Render rodando
- ✅ Database Supabase integrado

---

## 📚 DOCUMENTAÇÃO DISPONÍVEL

Dentro deste zip você encontrará:

| Arquivo | O que é |
|---------|---------|
| `PROMPT_VERDETE_IA_COMPLETO.md` | **Instruções completas** (LEIA PRIMEIRO) |
| `backend/README.md` | Documentação das rotas backend |
| `backend/prisma/schema.prisma` | Modelo do banco (24 tabelas) |
| `frontend/package.json` | Dependências (React, Vite, Axios, etc.) |
| Vários `*.md` | Documentação histórica |

---

## 🔐 VARIÁVEIS RENDER (Já Configuradas)

Backend terá acesso a:
- `DATABASE_URL` → Supabase PostgreSQL
- `JWT_SECRET` → Para tokens
- `FRONTEND_URL` → Para CORS

Frontend terá:
- `VITE_API_URL` → URL do backend (https://mercado-cotacao-backend.onrender.com/api)

---

## ✅ CHECKLIST ANTES DE COMEÇAR

- [ ] Leu `PROMPT_VERDETE_IA_COMPLETO.md` completamente
- [ ] Entendeu as 4 funções (Leilão, Stream, Ranking, Pedidos)
- [ ] Entendeu arquitetura (dois painéis)
- [ ] Sabe que backend é READ-ONLY (não mexer)
- [ ] Tem Node.js 18+ instalado localmente
- [ ] Tem Git configurado

Se tudo OK → Comece!

---

## 📞 ESTRUTURA DO PROMPT

O arquivo `PROMPT_VERDETE_IA_COMPLETO.md` está organizado assim:

1. **Instruções para Verdete IA** (início)
2. **Status Atual** (o que existe)
3. **Arquitetura Atual** (backend + frontend + banco)
4. **As 4 Funções Principais** (Leilão, Stream, Ranking, Pedidos)
5. **Lógica Painéis** (Cliente e Fornecedor - 5 seções cada)
6. **Detalhes Implementação** (rotas, services, tipos)
7. **PROMPT COMPLETO** (instruções exatas)
8. **Deploy Info** (Render + Supabase)

---

## 🎯 OBJETIVO FINAL

Quando terminar, o sistema deve:

✅ **Cliente consegue:**
- Criar leilão (manual OU por voz)
- Ver propostas chegando em tempo real
- Ver ranking IA calculado
- Selecionar fornecedor
- Gerar pedido automaticamente

✅ **Fornecedor consegue:**
- Ver leilões abertos
- Enviar proposta com preço/prazo
- Ver seu ranking em tempo real
- Receber notificação quando ganhar
- Aceitar/rejeitar pedido
- Rastrear entrega

✅ **Sistema:**
- Padrão enterprise (visual 1 milhão)
- Responsivo (mobile + tablet + desktop)
- Sem erros TypeScript
- Build sem warnings
- Deploy automático em Render

---

## 🚀 ÚLTIMA VERIFICAÇÃO

Antes de mergulhar:

```bash
# Certifique-se que está na pasta do projeto:
cd "Cópia MVP Mercado Cotação"

# Backend existe?
ls backend/src/index.ts

# Frontend existe?
ls frontend/src/main.tsx

# Package.json raiz existe?
ls package.json

# Se tudo OK → abra PROMPT_VERDETE_IA_COMPLETO.md
```

---

## 💪 BORA LÁ!

Você tem tudo que precisa. O prompt é completíssimo. Siga à risca.

**Dúvidas?** Leia o prompt novamente. 99% das respostas estão lá.

**Pronto?** Comece pela PRIORIDADE 1 no prompt.

---

**Criado com ❤️ para Verdete IA**  
**Data:** 08 de Março de 2026  
**Status:** Pronto para desenvolvimento
