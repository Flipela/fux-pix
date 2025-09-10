# Caça‑Níqueis — Fux Pix (deploy grátis)

## Opção 1 — Vercel CLI (sem Git)
1. Instale Node.js 18+.
2. No terminal, entre na pasta do projeto e rode:
   ```bash
   npx vercel@latest
   # faça login se pedir, aceite os defaults
   npx vercel@latest --prod
   ```
3. O Vercel mostrará a **URL pública**. Pronto.

> Esta pasta já está pronta: `index.html` usa React + Tailwind via CDN, então não precisa build.

## Opção 2 — GitHub + Vercel (sem CLI)
1. Crie um repositório no GitHub e envie estes arquivos.
2. No painel do Vercel, clique **Add New Project → Import Git Repository** e selecione o repositório.
3. Como é um site **estático**, não precisa alterar nada (Vercel detecta automaticamente). Clique **Deploy**.
4. Pegue a **URL pública** ao final.

---

**Obs.**: Se quiser migrar para um app React com build (Vite), dá pra copiar este componente para `src/App.jsx` e usar `npm run build` (Output: `dist`). Mas para publicar rápido, este pacote está pronto.
