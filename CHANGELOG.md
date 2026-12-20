# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/). Sem tags no repositório; a versão é
a do `package.json`.

## [1.0.0] — 2026-03-22

### Adicionado

- Primeira versão do SandecoBot: cliente do WhatsApp pelo `whatsapp-web.js`, com login por QR Code no terminal.
- Comandos com prefixo configurável (`!`): `!oi`, `!links` e `!ai` (IA), `!help`, `!search`, `!sharelink`, `!clear`,
  `!history` e `!info` (utilitários) e `!addlink` e `!rmlink` (administração, só nos chats de `PROMO_CHATS`).
- Base de links e conhecimento em `data/data.json` (`src/dataManager.js`).
- Importação do histórico exportado do grupo: `npm run import-history` para um `.zip` ou `.txt` e `src/massImport.js`
  para uma pasta, lendo também `.docx`.
- Provedores de IA por `AI_PROVIDER`: Groq, Hugging Face, OpenRouter e Ollama local (padrão), com temperatura e
  limite de tokens configuráveis.
