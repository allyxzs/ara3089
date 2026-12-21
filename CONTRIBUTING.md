# Contributing to ARA 3089 · Fantasy Guide · Prophecies

Thank you for helping guide kinder, braver quests. This project is **local-first** and **trilingual (EN/PT/ES)**; contributions should protect both properties.

## Ground rules

- **Local-first, always.** No analytics, no trackers, no external fonts or scripts, no network calls for user data. A traveler's quest, choices and companions must never leave the browser unless the user explicitly exports them.
- **i18n parity.** Every user-facing string exists in English, Portuguese (pt-BR) and Spanish. If you add or change a string in one language, update the other two in the same change. Keep proper names and verbatim prophecy wording in their original language, with translations alongside.
- **Choice and consent.** The guide offers options and consequences; it never forces a single "correct" path, never punishes refusal, and always lets the traveler pause, rewind or end the quest. Keep scenes reflective and free of graphic harm.
- **Self-contained page.** `index.html` must keep working offline as a single file. New assets belong in `docs/` or `examples/` and are referenced relatively.

## Before you open a pull request

1. Run the test suite:

   ```bash
   node tests/run.mjs
   ```

   It verifies trilingual string parity, the Fantasy Guide / Prophecies metadata and that the page makes no external requests.
2. Open `index.html` locally and switch through EN, PT and ES. Check that no label is missing, truncated or left in the wrong language, and that a quest can be started, paused and resumed in each language.
3. If you touched documentation, update `docs/guide.md` in all three languages and keep `examples/scenarios.md` summaries in PT and ES in sync with the English scenarios.
4. Write commit messages in the imperative, one logical change per commit (for example: `Add orchard-path crossroads example`).

## Reporting issues

Describe the quest setup (prophecy, route, companions), which language you were using, and what you expected the guide to offer. Never paste private dream or family material into a public issue — reproduce the problem with an invented prophecy instead.

## Português (resumo)

Contribuições devem preservar o caráter **local-first** (sem rastreadores nem chamadas de rede com dados do usuário) e a **paridade i18n** entre EN, PT e ES. Antes de abrir um pull request, execute `node tests/run.mjs`, confira os três idiomas na página e mantenha guia e cenários sincronizados. O guia sempre oferece escolhas e consequências, respeita recusas e permite pausar, voltar ou encerrar a jornada.

## Español (resumen)

Las contribuciones deben preservar el carácter **local-first** (sin rastreadores ni llamadas de red con datos del usuario) y la **paridad i18n** entre EN, PT y ES. Antes de abrir un pull request, ejecuta `node tests/run.mjs`, revisa los tres idiomas en la página y mantén la guía y los escenarios sincronizados. La guía siempre ofrece elecciones y consecuencias, respeta las negativas y permite pausar, retroceder o terminar la travesía.
