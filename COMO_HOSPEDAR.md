# 🚀 Como Hospedar sua Lista de Compras no Vercel

## ✅ O QUE VOCÊ PRECISA:

1. Conta no GitHub (gratuita)
2. Conta no Vercel (gratuita)
3. Este projeto

---

## 📋 PASSO A PASSO:

### **1. Criar Conta no GitHub** (se ainda não tiver)

1. Acesse: https://github.com
2. Clique em **"Sign up"**
3. Crie sua conta (gratuita)

### **2. Criar Repositório no GitHub**

1. Faça login no GitHub
2. Clique no **+** no canto superior direito
3. Selecione **"New repository"**
4. Nome: `rios-shopping-list`
5. Deixe como **Public**
6. Clique em **"Create repository"**

### **3. Fazer Upload dos Arquivos**

**Opção A - Pelo site (mais fácil):**
1. Na página do repositório, clique em **"uploading an existing file"**
2. Arraste TODOS os arquivos desta pasta
3. Clique em **"Commit changes"**

**Opção B - Por linha de comando:**
```bash
cd pasta-do-projeto
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/rios-shopping-list.git
git push -u origin main
```

### **4. Criar Conta no Vercel**

1. Acesse: https://vercel.com
2. Clique em **"Sign Up"**
3. Escolha **"Continue with GitHub"**
4. Autorize o Vercel

### **5. Deploy no Vercel**

1. No painel do Vercel, clique em **"Add New..."** → **"Project"**
2. Selecione o repositório **`rios-shopping-list`**
3. Clique em **"Import"**
4. **Framework Preset**: Vite
5. **Build Command**: `pnpm run build`
6. **Output Directory**: `dist`
7. Clique em **"Deploy"**

### **6. Aguardar Deploy**

- O Vercel vai instalar dependências e fazer build
- Leva cerca de 2-3 minutos
- Quando terminar, você terá um link tipo: `https://rios-shopping-list.vercel.app`

---

## 🎉 PRONTO!

Seu site está no ar! Compartilhe o link com sua equipe!

---

## ⚠️ IMPORTANTE SOBRE DADOS:

**Esta versão usa localStorage:**
- Cada pessoa vê sua própria lista
- Dados salvos no navegador
- Não há sincronização entre dispositivos

**Se quiser sincronização entre todos:**
- Precisa adicionar um banco de dados (Firebase, Supabase, etc.)
- Me avise que te ensino!

---

## 🔄 ATUALIZAR O SITE:

1. Faça mudanças nos arquivos
2. Faça commit no GitHub
3. O Vercel atualiza automaticamente!

---

## 📞 PROBLEMAS?

Se tiver algum erro, me avise e te ajudo! 😊

