# AUXÍLIO VIP — Deploy no Vercel

## Estrutura do projeto
```
auxilio-vip/
├── api/
│   └── chat.js        ← função que faz a chamada à API com segurança
├── public/
│   └── index.html     ← seu app
└── vercel.json        ← configuração do Vercel
```

## Como fazer o deploy

### 1. Crie uma conta no Vercel
Acesse: https://vercel.com e crie conta (pode usar GitHub/Google)

### 2. Instale o Vercel CLI (opcional — ou use o site)
```
npm i -g vercel
```

### 3. Suba o projeto
- Acesse https://vercel.com/new
- Clique em "Upload" ou conecte com GitHub
- Suba a pasta `auxilio-vip`

### 4. Adicione a variável de ambiente (IMPORTANTE)
No painel do Vercel:
- Vá em **Settings → Environment Variables**
- Adicione:
  - **Name:** `ANTHROPIC_API_KEY`
  - **Value:** sua chave `sk-ant-...`
- Clique em **Save**

### 5. Re-deploy
Após salvar a variável, clique em **Redeploy**.

### Pronto! 🚀
Seu app estará online em um link como: `https://auxilio-vip.vercel.app`
