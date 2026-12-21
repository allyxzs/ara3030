# Contributing to ARA 3030 — Dreamer · Tales

Thank you for helping the Dreamer grow. This is a local-first, trilingual (EN/PT/ES) agent: a single `index.html` page, documentation in `docs/`, examples in `examples/`, and tests in `tests/run.mjs`.

## Ground rules
- **Local-first always.** No accounts, no analytics, no network calls that carry user text. A feature that needs a server needs a discussion first.
- **i18n parity.** Every user-facing string exists in English, Portuguese and Spanish. If you add a label, prompt or paragraph in one language, add it in all three, in `index.html`, the READMEs and `docs/guide.md`.
- **Keep the role.** ARA 3030 is the Dreamer: dreams, bedtime images and fantasy seeds turned into gentle tales. Changes should deepen that role, not turn it into a generic chatbot.
- **Small, focused commits.** One concern per commit, with a clear message such as `Add Portuguese dream-journal tips`.

## Running the tests
```sh
node tests/run.mjs
```
The test script checks that the required files exist, that the three READMEs and the guide keep language parity markers, and that the page stays self-contained. Run it before every pull request; CI runs the same command on push and pull requests.

## Making a change
1. Fork and branch from `main`.
2. Edit `index.html` for behaviour, `docs/guide.md` for usage guidance, `examples/scenarios.md` for new scenarios.
3. Update `CHANGELOG.md` under an *Unreleased* heading.
4. Run `node tests/run.mjs` and open `index.html` locally in all three languages.
5. Open a pull request describing what changed, why, and how you verified it in EN, PT and ES.

## Style
Plain HTML/CSS/JS, no build step, no dependencies. Prefer clear names, accessible labels and keyboard-friendly controls. Tales and examples should be kind, specific and safe for a bedtime audience.

## Português (resumo)
Contribua mantendo o princípio local-first, a paridade trilíngue (EN/PT/ES) e o papel do Sonhador. Rode `node tests/run.mjs` antes do pull request e atualize o `CHANGELOG.md`.

## Español (resumen)
Contribuye manteniendo el principio local-first, la paridad trilingüe (EN/PT/ES) y el papel del Soñador. Ejecuta `node tests/run.mjs` antes del pull request y actualiza el `CHANGELOG.md`.
