# Contributing to ARA 2949 — Home Guardian · Repairs

Thanks for helping improve this local-first, trilingual (EN/PT/ES) home and everyday agent for preventive home guarding and early repair detection.

## Principles
- **Local-first:** `index.html` must work offline from a plain file or static hosting. No accounts, trackers, remote fonts, analytics, or required network calls. Inspection notes stay on the device unless the user exports them.
- **Prevention over panic:** guidance should help users notice early signs calmly, decide watch-vs-repair, and prepare for emergencies without alarmism.
- **Safety first:** gas, electrical, flooding, sewage, carbon-monoxide, and structural risks must direct users to professionals or emergency services.

## i18n parity
Every user-visible string, checklist, and scenario must exist in English, Portuguese (pt-BR), and Spanish with equivalent meaning. Update `README.md`, `README.pt-BR.md`, `README.es.md`, `docs/guide.md`, and in-page language data together. Keep placeholders and safety warnings consistent across all three.

## Run the tests
```sh
node tests/run.mjs
```
All checks must pass before a pull request. The suite verifies required files, trilingual markers, local-first constraints, and no placeholder text. Add or extend a check in `tests/run.mjs` for new features.

## Making changes
1. Small, focused changes; one concern per commit with a clear message.
2. No dependencies or build steps; plain HTML/CSS/JS and Markdown only.
3. Test with the network disabled and in all three languages.
4. Update `CHANGELOG.md` for user-visible changes.
5. Describe what changed, why, and how you tested it.

## Português
Mantenha o projeto local-first, sem contas nem rastreadores; preserve a paridade EN/PT/ES; rode `node tests/run.mjs` antes de enviar.

## Español
Mantén el proyecto local-first, sin cuentas ni rastreadores; conserva la paridad EN/PT/ES; ejecuta `node tests/run.mjs` antes de enviar.
