# Contributing to ARA 2791 — Field Biologist · Turtles

## Principles
- **Local-first:** `index.html` works offline, no account, server, tracking or external requests; field data stays on the device.
- **Non-invasive biology:** guidance must respect permits; handling, tagging and sampling are out of scope.
- **i18n parity:** EN, pt-BR and es texts must stay equivalent in README files, `docs/guide.md` and scenarios.

## Development
Open `index.html` in a browser, then run:

```sh
node tests/run.mjs
```

Keep survey fields (effort, habitat, identification cues) consistent across languages, document new fields in the guide, and add a scenario example when behaviour changes.

## Data ethics
Never publish exact nest locations. Report injured turtles to authorised teams with distant photos, date, habitat and behaviour.
