# Promo Studio

Vídeos promocionais com mockups 3D de telemóvel, renderizados e exportados (MP4) no próprio browser.
Site estático: não precisa de servidor, base de dados nem build.

## Publicar no Vercel

### Opção A — pela linha de comandos (a mais rápida)
```bash
npm i -g vercel
cd promo-studio-vercel
vercel          # primeira vez: responde às perguntas (framework: Other)
vercel --prod   # publicar em produção
```

### Opção B — pelo GitHub
1. Cria um repositório e faz push desta pasta.
2. Em vercel.com/new, importa o repositório.
3. Framework Preset: **Other**. Build Command e Output Directory ficam vazios. Deploy.

## Estrutura
- `index.html` — a aplicação inteira (cenas → pré-visualização → editor → exportação)
- `vendor/` — three.js r128, GLTFLoader e mp4-muxer (sem dependência de CDNs)
- `models/iphone15pro.glb` — modelo 3D do iPhone 15 Pro
- `vercel.json` — cache longa para modelos e bibliotecas

## Notas
- A exportação MP4 usa WebCodecs (Chrome, Edge e Safari recentes).
- O modelo tem ~10 MB. Se não o quiseres, apaga `models/` e a linha `window.__HAS_MODEL` do `index.html`.
- Para testar localmente: `npx serve .` (abre o index.html por HTTP; não funciona com file://).
