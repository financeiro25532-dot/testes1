# 🔐 ACESSO GIT & GITHUB - VERDETE IA

**Data:** 08 de Março de 2026  
**Propósito:** Permitir Verdete IA fazer deploy via Git push

---

## 📌 REPOSITÓRIO GITHUB

**URL do Repositório:**
```
https://github.com/gamesitiado3-byte/mercado-cotacao-mvp
```

**Informações:**
- Owner: gamesitiado3-byte
- Branch principal: `main`
- Visibility: Public
- Auto-deploy: Ativado (Render webhook)

---

## 🔑 COMO VERDETE IA DEVE ACESSAR

### Opção 1: SSH Key (Recomendado para Deploy Automático)

**1. Gerar SSH Key (se não tiver):**
```bash
ssh-keygen -t ed25519 -C "verdete-ia@mercado-cotacao.dev"
# Salvar em: ~/.ssh/id_ed25519
```

**2. Adicionar SSH Key no GitHub:**
- Ir para: https://github.com/settings/keys
- Clicar: "New SSH key"
- Colar conteúdo de `~/.ssh/id_ed25519.pub`
- Salvar

**3. Clonar Repositório:**
```bash
git clone git@github.com:gamesitiado3-byte/mercado-cotacao-mvp.git
cd mercado-cotacao-mvp
```

### Opção 2: HTTPS com Personal Access Token

**1. Criar Personal Access Token:**
- GitHub → Settings → Developer settings → Personal access tokens
- Scopes necessários: `repo` (full control of private repositories)
- Copiar token gerado

**2. Clonar com Token:**
```bash
git clone https://github.com/gamesitiado3-byte/mercado-cotacao-mvp.git
# Quando pedir password, usar o token como password
```

**3. Guardar Credenciais Localmente:**
```bash
git config --global credential.helper store
# Próximo push pedirá password (usar token), depois salva
```

---

## 🚀 WORKFLOW DE DESENVOLVIMENTO

### 1. Atualizar Local
```bash
cd mercado-cotacao-mvp
git pull origin main
```

### 2. Criar Branch (Opcional)
```bash
git checkout -b feature/meu-trabalho
# Ou trabalhar direto em main se preferir
```

### 3. Fazer Mudanças
```bash
# Editar arquivos frontend/
# npm install, npm run dev, etc
```

### 4. Commitar
```bash
git add .
git commit -m "feat: Implementar ClientDashboard - section 1"
```

### 5. Push para GitHub
```bash
git push origin main
# (ou git push origin feature/meu-trabalho se em branch)
```

### 6. Render Faz Deploy Automático
```
GitHub Push → Webhook acionado → Render rebuild & deploy
```

---

## 📊 PERMISSÕES NECESSÁRIAS

**Verdete IA precisa ter:**
- ✅ Push access ao repositório
- ✅ Ability to trigger webhooks (automático)
- ✅ Ability to read repository (clonar)

**Não precisa:**
- ❌ Admin access
- ❌ Delete repository
- ❌ Change settings
- ❌ Manage deployments (Render faz isso)

---

## 🔄 FLUXO DEPLOY AUTOMÁTICO

```
Verdete IA trabalha localmente
    ↓
Faz: git push origin main
    ↓
GitHub recebe push
    ↓
GitHub acionou webhook configurado em Render
    ↓
Render detecta novo código
    ↓
Render rebuild (npm install, npm run build)
    ↓
Render deploy novo código
    ↓
Site atualizado em https://mercado-cotacao-frontend.onrender.com
    ↓
Verdete IA vê mudanças ao vivo
```

---

## ✅ VERIFICAR SETUP

**1. Verificar Acesso:**
```bash
# SSH
ssh -T git@github.com
# Deve responder: "Hi gamesitiado3-byte! You've successfully authenticated..."

# HTTPS
git ls-remote https://github.com/gamesitiado3-byte/mercado-cotacao-mvp.git
# Deve listar branches
```

**2. Verificar Webhook:**
- GitHub → Repositório → Settings → Webhooks
- Deve ter webhook apontando para Render
- Histórico deve mostrar pushes sendo entregues

**3. Verificar Render:**
- Dashboard Render: https://dashboard.render.com
- Projeto: mercado-cotacao-frontend e mercado-cotacao-backend
- Environment: Production
- Auto-deploy: On

---

## 📋 CHECKLIST VERDETE IA

- [ ] Tem acesso GitHub (HTTPS ou SSH)
- [ ] Consegue clonar repositório
- [ ] Consegue fazer push (teste: `git push origin main`)
- [ ] Webhook funcionando (webhook delivery bem-sucedida no GitHub)
- [ ] Deploy automático acionado (verificar Render)
- [ ] Site atualizado com suas mudanças (em ~5 min)

---

## 🆘 TROUBLESHOOTING

### Erro: "Permission denied (publickey)"
```
→ SSH key não configurada corretamente
→ Solução: Refazer SSH Key setup acima
```

### Erro: "fatal: authentication failed"
```
→ Token expirado ou credenciais erradas
→ Solução: Recriar Personal Access Token
```

### Erro: "failed to push some refs to origin"
```
→ Branch desatualizado ou conflito
→ Solução: git pull origin main && git push origin main
```

### Deploy não acionou após push
```
→ Webhook pode não estar disparando
→ Verificar: GitHub → Repositório → Settings → Webhooks
→ Clicar no webhook e ver "Recent Deliveries"
```

---

## 📞 CONTATOS & LINKS

| Item | Link/Info |
|------|-----------|
| Repositório | https://github.com/gamesitiado3-byte/mercado-cotacao-mvp |
| Render Dashboard | https://dashboard.render.com |
| Frontend Deploy | https://mercado-cotacao-frontend.onrender.com |
| Backend Deploy | https://mercado-cotacao-backend.onrender.com/api |
| GitHub SSH Keys | https://github.com/settings/keys |
| GitHub Tokens | https://github.com/settings/tokens |

---

## 🎯 RESUMO RÁPIDO

1. **Clonar:**
   ```bash
   git clone git@github.com:gamesitiado3-byte/mercado-cotacao-mvp.git
   ```

2. **Trabalhar:**
   ```bash
   npm install
   npm run dev
   # Editar, testar, etc
   ```

3. **Enviar:**
   ```bash
   git add .
   git commit -m "feat: descrição"
   git push origin main
   ```

4. **Deploy:**
   - Automático em ~5 min via Render
   - Verificar em https://mercado-cotacao-frontend.onrender.com

---

**Setup Completo → Verdete IA está pronto para deploy!**

✅ Git acesso ✅ Deploy automático ✅ Workflow claro
