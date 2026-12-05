# Contributing to WorkBuddy Exam Practice

An offline certification quiz app that ships as **one self-contained
`index.html`** — no build step, no server, no install.

## Development workflow

1. Edit `index.html` (the app and its styles) or `data.js` (the question bank).
2. Run the harness:
   ```bash
   npm test
   ```
   It runs the app's own JavaScript in a Node `vm` with a stubbed DOM and
   asserts on the rendered output. No browser, no network, no dependencies.
3. For a change to the question bank, also check that the app still renders:
   ```bash
   node _verify.js            # local, needs Chrome
   ```
   The `_verify.js`, `_shots.js` and `e2e.js` scripts are local tooling that
   hard-code a Chrome path and a local server. They are **not** part of CI.

## Continuous integration

CI runs on every push and pull request:

| Job | What it does |
|---|---|
| `Headless harness` | Runs `test_harness.js` and syntax-checks every `.js` file. |

The harness exits non-zero when an assertion fails or the script throws, so a
broken build fails the job.

## Test harness rules

- **A failing assertion must exit non-zero.** The harness used to print
  `HAS FAILURES` and still exit 0, which made it useless as a gate.
- **Do not hard-code the question count.** The bank grows; read `QUESTIONS.length`
  instead. A hard-coded 93 silently broke when the bank reached 133.
- **Assert on real function names.** `buildExplanation` never existed — the
  real builders are `buildAnswer`, `buildPlain` and `buildConcepts`. A test
  that references a missing function throws and takes the rest of the suite
  with it.

## Design rules

- **One file.** The point of the project is that the app works from a file://
  URL with no install. Do not introduce a bundler or a dependency.
- **The app must work offline.** No network call in the quiz path.
- **Escape everything that reaches `innerHTML`.** The question bank and the
  user's own notes both reach the DOM.
- **Do not weaken an assertion to make the harness pass.** Fix the code or fix
  the expectation deliberately — not by deleting the check.

## Commit messages

Use conventional prefixes, e.g. `feat:`, `fix:`, `docs:`, `test:`, `refactor:`.
One logical change per commit.

## Reporting security issues

Please open a private security advisory rather than a public issue — see
[SECURITY.md](./SECURITY.md).

## License

MIT — see [LICENSE](./LICENSE).
