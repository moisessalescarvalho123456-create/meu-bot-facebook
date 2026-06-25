# 🤖 Facebook Bot com IA (Claude)

Bot para atendimento no Facebook Messenger com inteligência artificial.

---

## 📁 Arquivos do projeto

```
facebook-bot/
├── app.py            # Código principal do bot
├── requirements.txt  # Bibliotecas necessárias
├── Procfile          # Comando de inicialização (Render)
└── README.md         # Este arquivo
```

---

## 🚀 Como configurar no Render

### 1. Suba no GitHub
- Crie um repositório no GitHub
- Faça upload de todos os arquivos

### 2. Crie o serviço no Render
- Acesse [render.com](https://render.com)
- Clique em **New > Web Service**
- Conecte seu repositório GitHub
- Configure:
  - **Build Command:** `pip install -r requirements.txt`
  - **Start Command:** `gunicorn app:app`

### 3. Adicione as variáveis de ambiente no Render
Vá em **Environment** e adicione:

| Variável | Valor |
|----------|-------|
| `PAGE_ACCESS_TOKEN` | Token da sua Página do Facebook |
| `VERIFY_TOKEN` | Uma senha que você inventar (ex: `meubot123`) |
| `APP_SECRET` | App Secret do seu app Meta |
| `ANTHROPIC_API_KEY` | Sua chave da API da Anthropic |

### 4. Configure o Webhook no Meta
- Acesse [developers.facebook.com](https://developers.facebook.com)
- Vá no seu App > Messenger > Webhooks
- URL do Webhook: `https://SEU-APP.onrender.com/webhook`
- Verify Token: o mesmo que você colocou no Render
- Assine os eventos: `messages`

---

## 🔑 Como pegar cada credencial

**PAGE_ACCESS_TOKEN:**
- Meta for Developers > Seu App > Messenger > Configurações > Tokens de acesso à página

**APP_SECRET:**
- Meta for Developers > Seu App > Configurações > Básico > Segredo do app

**ANTHROPIC_API_KEY:**
- Acesse [console.anthropic.com](https://console.anthropic.com)
- API Keys > Create Key

---

## ✅ Testando
Após configurar tudo, mande uma mensagem para sua Página do Facebook e o bot responderá automaticamente!
