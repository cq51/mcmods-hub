# MC Mods Hub — deploy GitHub + Render

Estrutura:

```
index.html        pagina de mods (mods.html renomeado pra abrir na raiz)
tela.html         pagina de login Discord (em ingles, envia pro bot)
bot/              bot discord.js (opcional subir junto)
render.yaml       blueprint do Render (Static Site)
```

## 1. Subir pro GitHub

1. GitHub -> **New repository** -> nome tipo `mcmods-hub` -> Public ou Private -> Create.
2. Na pagina do repo: **Add file -> Upload files** -> arrasta o conteudo desta pasta (`index.html`, `tela.html`, `render.yaml`, pasta `bot/`).
3. **Commit changes**.

Ou via terminal:

```bash
git init
git add .
git commit -m "mc mods hub"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/mcmods-hub.git
git push -u origin main
```

## 2. Deploy no Render (site)

1. Render Dashboard -> **New +** -> **Static Site** (ou **Blueprint** se quiser usar o `render.yaml`).
2. Conecta o repositorio `mcmods-hub`.
3. Config:
   - **Name:** `mcmods-hub` (ou outro)
   - **Branch:** `main`
   - **Root Directory:** vazio (ou `.`)
   - **Build Command:** vazio
   - **Publish Directory:** `.`
4. **Create Static Site**.
5. Em ~1 min o site fica em `https://SEU-SITE.onrender.com` (e o login em `/tela.html`).

## 3. Bot (escolhe um)

### Opcao A — Bot-Hosting.net (24h, sem dormir)

1. Sobe a pasta `bot/` (ou o zip `bot-hosting-upload.zip`).
2. Variaveis de ambiente:
   ```
   DISCORD_TOKEN=...
   OWNER_ID=...
   LOG_CHANNEL_ID=1584274793346240726
   ALLOWED_ORIGIN=*
   ```
3. Start: `npm start` (ou `node index.js`).
4. Pega o subdominio publico (ex: `https://xxxx.apps.bot-hosting.cloud`) e testa `/health`.

### Opcao B — Render Web Service (free, dorme em ~15 min)

1. Render -> **New +** -> **Web Service** -> conecta o mesmo repo.
2. **Root Directory:** `bot`
3. **Build Command:** `npm install`
4. **Start Command:** `npm start`
5. Environment -> adiciona `DISCORD_TOKEN`, `OWNER_ID`, `LOG_CHANNEL_ID`, `ALLOWED_ORIGIN=*`.
6. Deploy -> URL `https://SEU-BOT.onrender.com/log`.

Obs: no Render free o servico dorme apos ~15 min sem uso; a primeira requisicao pode demorar ~30-50s pra acordar.

## 4. Apontar o site pro bot

No `tela.html` (e so no repo do GitHub, depois commit):

```js
var LOG_ENDPOINT = "http://localhost:3000/log";
// troca por:
var LOG_ENDPOINT = "https://SEU-BOT-PUBLICO/log";
```

Exemplos:
- Bot-Hosting: `https://xxxx.apps.bot-hosting.cloud/log`
- Render: `https://SEU-BOT.onrender.com/log`

## 5. Teste final

1. Abre `https://SEU-SITE.onrender.com`
2. Clica **Download** em qualquer item -> **Log In** -> abre `/tela.html`
3. Digita email/senha -> **Log In**
4. Chega o embed no teu canal do Discord (`LOG_CHANNEL_ID`).

Teste rapido do bot: abrir `https://SEU-BOT-PUBLICO/health` -> `{"ok":true,"ready":true}`.
