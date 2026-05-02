# 🚀 HEROKU DEPLOYMENT - CONFIGURAÇÕES COMPLETAS

**Aplicação:** Mercado Cotação MVP  
**Data:** 2026-03-06  
**Status:** ✅ Pronto para Heroku Deploy

---

## ⚙️ 1. ENVIRONMENT VARIABLES - BACKEND

Configure no Heroku Dashboard → Settings → Config Vars:

```
DATABASE_URL=postgresql://postgres.xjfuaqtgwlmspsmpytni:2gJt0140JB50pyyo@aws-0-us-west-2.pooler.supabase.com:5432/postgres?sslmode=require&pgbouncer=true&connection_limit=20
```

```
DIRECT_URL=postgresql://postgres:2gJt0140JB50pyyo@db.xjfuaqtgwlmspsmpytni.supabase.co:5432/postgres?sslmode=require
```

```
JWT_SECRET=sua_chave_secreta_super_segura_aqui_mude_em_producao
```

```
NODE_ENV=production
```

```
PORT=3001
```

```
FRONTEND_URL=https://seu-frontend-heroku-app.herokuapp.com
```

```
CORS_ORIGIN=https://seu-frontend-heroku-app.herokuapp.com
```

---

## ⚙️ 2. ENVIRONMENT VARIABLES - FRONTEND

Configure no Heroku Dashboard → Settings → Config Vars:

```
VITE_API_URL=https://seu-backend-heroku-app.herokuapp.com/api
```

```
NODE_ENV=production
```

---

## 📦 3. PROCFILE - BACKEND

Criar arquivo `Procfile` na raiz:

```
web: npm start
release: npx prisma migrate deploy
```

---

## 📦 4. PROCFILE - FRONTEND

Criar arquivo `Procfile` na pasta frontend (`frontend/Procfile`):

```
web: npm run preview
```

---

## 🔧 5. BUILDPACKS

### Para Backend:
No Heroku Dashboard → Settings → Buildpacks, adicione na ordem:

**1. Node.js**
```
heroku/nodejs
```

**2. (Opcional) Python** (se precisar scripts Python)
```
heroku/python
```

### Para Frontend:
No Heroku Dashboard → Settings → Buildpacks:

**1. Node.js**
```
heroku/nodejs
```

---

## 🏗️ 6. DYNO TYPE

Recomendado para iniciar:

```
Eco Dyno (gratuito com créditos)
ou
Standard-1x (produção)
```

**RAM necessária:**
- Backend: Mínimo 512 MB
- Frontend: Mínimo 512 MB

---

## 📄 7. PACKAGE.JSON - SCRIPTS

Backend deve ter em `backend/package.json`:

```json
{
  "scripts": {
    "dev": "ts-node src/index.ts",
    "build": "tsc",
    "start": "node dist/src/index.js",
    "postinstall": "prisma generate"
  }
}
```

Frontend deve ter em `frontend/package.json`:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "start": "vite preview"
  }
}
```

---

## 🗂️ 8. STRUCTURE HEROKU DEPLOY

Se usando Heroku Multi app (recomendado):

### Backend App
- Nome: `seu-projeto-backend`
- Build Command: `npm install && npm run build`
- Start: `npm start` (via Procfile)
- Environment: DATABASE_URL, DIRECT_URL, JWT_SECRET, etc

### Frontend App
- Nome: `seu-projeto-frontend`
- Build Command: `cd frontend && npm install && npm run build`
- Start: `npm run preview` (via Procfile)
- Environment: VITE_API_URL

---

## 🔌 9. ALTERNATIVA: Single App (Monorepo)

Se rodar tudo em um único app Heroku:

### Package.json (raiz)
```json
{
  "name": "mercado-cotacao-mvp",
  "version": "1.0.0",
  "engines": {
    "node": "18.x"
  },
  "scripts": {
    "install": "npm install && cd backend && npm install && cd ../frontend && npm install",
    "start": "cd backend && npm start",
    "build": "cd backend && npm run build && cd ../frontend && npm run build"
  }
}
```

### Procfile (raiz - monorepo)
```
web: cd backend && npm start
release: cd backend && npx prisma migrate deploy
worker: cd frontend && npm run preview
```

---

## 📋 10. DEPLOYMENT CHECKLIST HEROKU

### Antes de Deploy:

- [ ] Git URL copiada
- [ ] Heroku CLI instalado (`heroku login`)
- [ ] Aplicação criada em Heroku (`heroku create seu-app-name`)
- [ ] Git remoto adicionado (`heroku git:remote -a seu-app-name`)

### Durante Deploy:

- [ ] Environment variables configuradas no Dashboard
- [ ] Buildpacks adicionados corretamente
- [ ] Procfiles criados na raiz
- [ ] Package.json scripts corretos

### Deploy Command:
```bash
git push heroku main
```

### Ou (se não está conectado):
```bash
heroku create seu-app-name
heroku buildpacks:add heroku/nodejs
heroku config:set DATABASE_URL="..."
heroku config:set DIRECT_URL="..."
heroku config:set JWT_SECRET="..."
git push heroku main
```

---

## 📊 11. VERIFICAÇÃO PÓS-DEPLOY

### Ver Logs:
```bash
heroku logs --tail
```

### Ver Variáveis Configuradas:
```bash
heroku config
```

### Rodar Migrate:
```bash
heroku run "npx prisma migrate deploy"
```

### Conectar ao Banco (se necessário):
```bash
heroku run "npx prisma studio"
```

---

## 🔑 12. CREDENCIAIS SUPABASE

Database credentials (já incluídas acima):

**PostgreSQL Pooler (para app):**
```
Host: aws-0-us-west-2.pooler.supabase.com
Port: 5432
Database: postgres
User: postgres
Password: 2gJt0140JB50pyyo
```

**PostgreSQL Direct (para migrations):**
```
Host: db.xjfuaqtgwlmspsmpytni.supabase.co
Port: 5432
Database: postgres
User: postgres
Password: 2gJt0140JB50pyyo
```

---

## ⚠️ 13. PONTOS CRÍTICOS

### ❌ NÃO FAÇA:

- ❌ Committar `.env` no Git
- ❌ Incluir `node_modules/` no Git
- ❌ Incluir `dist/` no Git (será gerado no build)
- ❌ Usar localhost em variáveis
- ❌ Deixar JWT_SECRET padrão em produção

### ✅ FAÇA:

- ✅ Use `.gitignore` para ignorar node_modules, dist, .env
- ✅ Configure variables no Heroku Dashboard
- ✅ Use HTTPS em FRONTEND_URL e CORS_ORIGIN
- ✅ Teste migrations antes de push
- ✅ Monitore logs após deploy

---

## 🚀 14. PASSO-A-PASSO FINAL

### 1. Conectar ao Heroku:
```bash
heroku login
```

### 2. Criar App(s):
```bash
heroku create seu-projeto-backend
heroku create seu-projeto-frontend
```

### 3. Adicionar Git Remote:
```bash
heroku git:remote -a seu-projeto-backend
```

### 4. Configurar Variáveis (Backend):
```bash
heroku config:set DATABASE_URL="postgresql://..."
heroku config:set DIRECT_URL="postgresql://..."
heroku config:set JWT_SECRET="sua_chave_secreta"
heroku config:set NODE_ENV="production"
heroku config:set FRONTEND_URL="https://seu-projeto-frontend.herokuapp.com"
```

### 5. Configurar Variáveis (Frontend):
```bash
heroku config:set VITE_API_URL="https://seu-projeto-backend.herokuapp.com/api"
```

### 6. Deploy:
```bash
git push heroku main
```

### 7. Ver Status:
```bash
heroku logs --tail
heroku apps
heroku config
```

---

## 📞 15. TROUBLESHOOTING

### App não inicia:
```bash
heroku logs --tail
```

### Erro de banco de dados:
```bash
heroku run "npx prisma migrate deploy"
heroku run "npx prisma db push --force-reset"
```

### Port mismatch:
Verificar se `PORT=3001` está configurado ou se app escuta em `process.env.PORT`

### CORS error:
Verificar `CORS_ORIGIN` matching com `FRONTEND_URL`

### 404 em API:
Verificar `VITE_API_URL` pointing corretamente para backend

---

**Status:** ✅ Pronto para Heroku Deploy  
**Próximo Passo:** Executar passo-a-passo acima

---

Gerado: 2026-03-06
