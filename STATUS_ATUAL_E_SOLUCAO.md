# 🔴 STATUS ATUAL - FRONTEND NÃO CONSEGUE CONECTAR AO BACKEND

## ⚠️ O QUE ESTÁ ACONTECENDO

```
✅ Frontend: Online e acessível
   https://mercado-cotacao-frontend.onrender.com → Funcionando

❌ Backend: Online mas com erro de configuração  
   https://mercado-cotacao-backend.onrender.com → Sem variáveis de ambiente

❌ Conexão: Frontend tenta chamar backend, mas falha
   Dashboard mostra: "Network Error"
```

---

## 🎯 CAUSA RAIZ

**O Render iniciou os serviços, mas as VARIÁVEIS DE AMBIENTE não foram setadas.**

Quando você criou o `render.yaml`, as variáveis ficaram como:
```yaml
envVars:
  - key: DATABASE_URL
    sync: false  # ← Significa que Render não sabe o valor!
```

Isso significa:
- ❌ Backend não tem DATABASE_URL → Não consegue conectar ao banco
- ❌ Backend não tem JWT_SECRET → Não consegue processar requisições autenticadas
- ❌ Backend não tem FRONTEND_URL → CORS não funciona
- ❌ Frontend não tem VITE_API_URL → Não sabe para onde chamar a API

---

## 🚀 SOLUÇÃO EM 5 PASSOS

### ✅ Passo 1: Verificar que valores você tem

Você precisa ter:

1. **String de conexão PostgreSQL**
   - Se usa Supabase: ir em Settings → Database → Connection string
   - Formato: `postgresql://user:pass@host:port/database`

2. **JWT Secret** (qualquer string longa)
   - Pode ser: `mysupersecretkey123456789ABCDEFGH`

3. **Frontend URL** (já temos):
   - `https://mercado-cotacao-frontend.onrender.com`

### ✅ Passo 2: Abrir Render Dashboard

**URL:** https://dashboard.render.com

### ✅ Passo 3: Configurar Backend

1. Clique em **`mercado-cotacao-backend`**
2. Clique em **`Environment`** (lado esquerdo)
3. Procure a seção "Environment Variables"

Adicione estas 5 variáveis:

| Nome | Tipo | Valor |
|------|------|-------|
| `DATABASE_URL` | **Secret** | `postgresql://[seu-usuario]:[senha]@[host]:5432/[db]` |
| `DIRECT_URL` | **Secret** | Mesmo que DATABASE_URL |
| `JWT_SECRET` | **Secret** | `qualquerStringSegura1234567890!@#` |
| `FRONTEND_URL` | Environment | `https://mercado-cotacao-frontend.onrender.com` |
| `CORS_ORIGIN` | Environment | `https://mercado-cotacao-frontend.onrender.com` |

4. Click **`Save Changes`**
5. Click **`Redeploy`** (Render vai pedir)

### ✅ Passo 4: Configurar Frontend

1. Clique em **`mercado-cotacao-frontend`**
2. Clique em **`Environment`**
3. Adicione 1 variável:

| Nome | Valor |
|------|-------|
| `VITE_API_URL` | `https://mercado-cotacao-backend.onrender.com/api` |

4. Click **`Save Changes`**
5. Click **`Redeploy`**

### ✅ Passo 5: Aguardar ~5 minutos

Ambos os serviços vão fazer redeploy. Depois, tente acessar:

```
https://mercado-cotacao-frontend.onrender.com
```

Dashboard deve carregar com dados reais do banco! ✅

---

## 📝 EXEMPLO PRÁTICO

Se seu banco está em Supabase com dados de teste:

```
DATABASE_URL:
postgresql://postgres.abcd1234:mypassword123@db.supabase.co:5432/postgres

JWT_SECRET:
mysupersecretkeyforjwttokens1234567890

FRONTEND_URL:
https://mercado-cotacao-frontend.onrender.com
```

---

## ⏱️ TEMPO ESTIMADO

- Configurar variáveis: **2 minutos**
- Render fazer redeploy: **5-10 minutos**  
- Testar e validar: **2 minutos**

**Total: ~10-15 minutos**

---

## ✅ APÓS COMPLETAR

- [ ] Acesse https://mercado-cotacao-frontend.onrender.com
- [ ] Faça login com credenciais reais do banco
- [ ] Dashboard deve mostrar dados (NÃO mocks)
- [ ] Toque em "Cotações" para ver lista de RFQs reais
- [ ] Sistema deve estar funcionando 100%

---

**Próximo:** Ir para o arquivo `ENVIRONMENT_VARIABLES_REQUIRED.md` para instruções detalhadas.
