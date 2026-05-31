# Implementation Log

> Kort en bondig logboek van wat er per Claude-sessie is gebeurd. Nieuwste bovenaan. Eén entry per sessie.

## Format

```
## YYYY-MM-DD — <korte titel>
- Wat: 1-3 bullets met de concrete wijzigingen
- Waarom: 1 zin context (alleen als niet uit de wijzigingen blijkt)
- Volgende stap: optioneel, 1 zin
```

---

## 2026-05-31 - NewDefault documentatie toegevoegd
- Wat: `Docs/NewDefault/` aangemaakt met brand notes, originele bronnen en opgeschoonde logo-assets.
- Wat: `Docs/NewDefault/design-system.html` toegevoegd als visuele preview voor NewDefault-voorstellen en agency-assets.
- Waarom: NewDefault-styling blijft beschikbaar op verzoek zonder te botsen met klant- of projecthuisstijlen.

## 2026-05-31 - AGENTS en gedeelde skills gemigreerd
- Wat: `AGENTS.md` is bron van waarheid geworden; `CLAUDE.md` is wrapper met `@AGENTS.md`.
- Wat: `.agents/skills/` is de skills-bron; `.claude/skills/` verwijst ernaar via junction.
- Volgende stap: test een nieuwe Claude Code- en Codex-sessie op het laden van dezelfde instructies.

## 2026-04-15 — Dependencies-doc toegevoegd
- Wat: nieuwe `Docs/dependencies.md` met Playwright MCP install, graphify repo, en placeholder-lijst voor overige deps (Node/pnpm, Playwright browsers, Supabase/Vercel/gh CLI, MCP servers, fonts, env keys).
- Waarom: centrale plek om externe tools en MCP servers te loggen zodat een nieuwe machine reproduceerbaar is.
