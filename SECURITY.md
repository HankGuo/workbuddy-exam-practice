# Security Policy

WorkBuddy Exam Practice is a **static, single-file, offline quiz app**. The whole
app is one self-contained `index.html`; there is no server, no backend and no
network call in the quiz path.

## Supported versions

| Version | Supported |
|---|---|
| `main` (latest release) | ✅ |
| Older commits | ❌ |

## Reporting a vulnerability

Please open a **private security advisory** on GitHub (Security → Report a
vulnerability) rather than a public issue. Include the reproduction path and
the commit you tested.

You can expect an acknowledgement within 72 hours and an assessment within 7
days.

## Scope and threat model

This app holds no credentials and talks to no server. The realistic risks are
all in the browser: something injected into the page could read or rewrite the
local study data.

In scope:

- **XSS through question or answer content** — the question bank is rendered
  into `innerHTML`. Every field that reaches the DOM must be escaped, and any
  path that skips escaping is a report.
- **Prototype pollution** through parsed question data reaching `Object`
  prototypes.
- **Unsafe `innerHTML` assignment of user-supplied notes** — the notes feature
  writes free text; it must be escaped before it is rendered.
- **A local file being served with an executable content type** or otherwise
  turning a static page into a script-execution vector.

Out of scope:

- Vulnerabilities in `puppeteer-core` or in the Chrome it drives. Those belong
  upstream.
- The `_verify.js`, `_shots.js` and `e2e.js` development scripts — they are
  local tooling that hard-code a Chrome path and a local server, they are not
  part of the shipped app, and they never run in CI.

## Data

Study progress (the wrong-answer book and notes) is stored in the browser's
`localStorage` on the user's own device. Nothing is transmitted.

## Supported runtimes

Any modern browser. The test harness runs on Node.js 18+ and needs no
dependencies.
