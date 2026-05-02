# 🚨 CRITICAL: Variáveis de Ambiente Faltando no Render

**Status:** Frontend está online mas Backend não consegue inicializar  
**Causa:** Variáveis de ambiente não estão setadas no Render Dashboard

---

## 🔴 PROBLEMA IDENTIFICADO

```
Frontend rodando: ✅ https://mercado-cotacao-frontend.onrender.com
Backend API: ❌ Retornando erro
Dashboard: ❌ Network Error ao tentar carregar dados
```

---

## 📋 VARIÁVEIS QUE PRECISAM SER SETADAS NO RENDER

### 🔧 Backend Service: `mercado-cotacao-backend`

**Acesso:** https://dashboard.render.com → mercado-cotacao-backend → Environment

Você PRECISA adicionar estas variáveis:

```
🔴 CRÍTICAS (Sem estas o backend não funciona):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1️⃣ DATABASE_URL
   Tipo: Secret (não sincronizar com git)
   Valor: postgresql://[usuario]:[senha]@[host]:5432/[database]
   Exemplo: postgresql://user123:pass@db.supabase.co:5432/postgres
   
2️⃣ DIRECT_URL
   Tipo: Secret
   Valor: postgresql://[usuario]:[senha]@[host]:5432/[database]?schema=public
   Nota: Mesmo que DATABASE_URL, pode incluir ?schema=public
   
3️⃣ JWT_SECRET
   Tipo: Secret
   Valor: uma string longa e aleatória (mínimo 32 caracteres)
   Exemplo: aB3$xK9!mL2@nP7#qR8$tU1%vW4^xY9&zZ
   
4️⃣ FRONTEND_URL
   Tipo: Environment
   Valor: https://mercado-cotacao-frontend.onrender.com
   
5️⃣ CORS_ORIGIN
   Tipo: Environment
   Valor: https://mercado-cotacao-frontend.onrender.com

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🟡 JÁ CONFIGURADAS (Remover estas se "sync: true"):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

• NODE_ENV = production
• PORT = 3001
```

---

### 🎨 Frontend Service: `mercado-cotacao-frontend`

**Acesso:** https://dashboard.render.com → mercado-cotacao-frontend → Environment

Adicione:

```
1️⃣ VITE_API_URL
   Valor: https://mercado-cotacao-backend.onrender.com/api
```

---

## 🚀 COMO ADICIONAR AS VARIÁVEIS

### Passo 1: Ir ao Render Dashboard
1. Acesse https://dashboard.render.com
2. Clique em **`mercado-cotacao-backend`**
3. Clique em **`Environment`** (lado esquerdo)

### Passo 2: Adicionar Variáveis
Para cada variável:
1. Clique em **`+ Add Environment Variable`**
2. Insira o nome (ex: `DATABASE_URL`)
3. Insira o valor
4. Escolha o tipo:
   - **Secret** para senhas/tokens (não aparece em logs)
   - **Environment** para valores públicos

### Passo 3: Salvar e Fazer Deploy
1. Click **`Save Changes`**
2. Render vai pedir para fazer **Redeploy**
3. Click **`Redeploy`** para aplicar as mudanças

---

## 🔍 ONDE CONSEGUIR OS VALORES

### DATABASE_URL e DIRECT_URL

Se estiver usando **Supabase**:

1. Acesse https://supabase.com/dashboard
2. Clique no seu projeto
3. Clique em **`Settings`** → **`Database`**
4. Procure por **`Connection string`**
5. Selecione a opção **`URI`**
6. Copie a string

Exemplo:
```
postgresql://postgres.abc123:passwordhere@db.supabase.co:5432/postgres
```

Se está em outra hospedagem (AWS RDS, Heroku, etc), procure a string de conexão lá.

### JWT_SECRET

Gere uma string aleatória segura:

**Opção 1 (Online):**
- Acesse https://www.uuidgenerator.net/ (gere 2 UUIDs)
- Combine: `uuid1uuid2`
- Exemplo: `a1b2c3d4-e5f6-47g8-h9i0-j1k2l3m4n5o6a1b2c3d4-e5f6-47g8-h9i0-j1k2l3m4n5o6`

**Opção 2 (Node):**
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Saída: `a1b2c3d4e5f6789...` (copie isso)

---

## ⚠️ CHECKLIST FINAL

Antes de fazer o deploy, certifique-se que:

### Backend (`mercado-cotacao-backend`):
- [ ] `DATABASE_URL` foi setada (tipo: Secret)
- [ ] `DIRECT_URL` foi setada (tipo: Secret)
- [ ] `JWT_SECRET` foi setada (tipo: Secret)
- [ ] `FRONTEND_URL` = `https://mercado-cotacao-frontend.onrender.com` (type: Environment)
- [ ] `CORS_ORIGIN` = `https://mercado-cotacao-frontend.onrender.com` (type: Environment)
- [ ] `NODE_ENV` = `production`
- [ ] `PORT` = `3001`

### Frontend (`mercado-cotacao-frontend`):
- [ ] `VITE_API_URL` = `https://mercado-cotacao-backend.onrender.com/api`

### Depois:
- [ ] Click **`Redeploy`** no Backend
- [ ] Click **`Redeploy`** no Frontend
- [ ] Aguarde ~5 minutos para ambos ficarem "Live"
- [ ] Teste: https://mercado-cotacao-frontend.onrender.com/login

---

## 🔗 LINKS IMPORTANTES

```
Render Dashboard:
https://dashboard.render.com

Backend Service (Configurar env):
https://dashboard.render.com/services/[ID]

Frontend Service (Configurar env):
https://dashboard.render.com/services/[ID]

Supabase (Pegar DATABASE_URL):
https://supabase.com/dashboard
```

---

## ✅ TESTE FINAL

Depois de setadas as variáveis e fazer redeploy, teste:

### 1. Backend Health Check
```bash
curl https://mercado-cotacao-backend.onrender.com/health
```

Esperado:
```json
{
  "status": "ok",
  "database": {
    "connected": true,
    "message": "Connected to Supabase..."
  }
}
```

### 2. Frontend Acesso
```
https://mercado-cotacao-frontend.onrender.com
```

Esperado:
- ✅ Página de login carrega
- ✅ Campos de email/senha visíveis
- ✅ Sem erros no console (F12)

### 3. Login com Credenciais Reais
```
Email: seu_email_registrado@example.com
Senha: sua_senha_real
```

Esperado:
- ✅ Login bem-sucedido
- ✅ Redirecionamento para Dashboard
- ✅ Dashboard carrega com dados reais

---

## 🆘 TROUBLESHOOTING

### Erro: "ECONNREFUSED" ou "Cannot connect to database"
**Solução:** `DATABASE_URL` está incorreta. Verifique no Supabase.

### Erro: "CORS error" no Frontend Console
**Solução:** `FRONTEND_URL` ou `CORS_ORIGIN` não está correto. Deve ser exatamente: `https://mercado-cotacao-frontend.onrender.com`

### Erro: "Invalid JWT secret"
**Solução:** `JWT_SECRET` não foi setada ou está vazia.

### Backend Logs Mostram "Connection timeout"
**Solução:** DATABASE_URL está correta? Tente colocar `?pgbouncer=true` no final da URL.

---

## 📞 PRÓXIMAS AÇÕES

1. **Agora:** Ir para Render Dashboard e adicionar as variáveis
2. **Depois:** Fazer Redeploy dos serviços
3. **Em 5 min:** Testar https://mercado-cotacao-frontend.onrender.com
4. **Se funcionar:** Todo o site estará pronto com dados reais!

**Tempo estimado:** 10-15 minutos

---

**Documentado em:** 07 de Março de 2026  
**Status:** ⏰ Aguardando configuração de variáveis de ambiente  
**Próximo:** Após setadas as variáveis, fazer Redeploy
