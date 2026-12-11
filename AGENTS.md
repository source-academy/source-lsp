# Instructions for AI agents

## Commands

Use the scripts in `package.json` (npm; there are three `package.json`: the root, `client/` and `server/`; `npm install` at the root installs all of them). The Node version is in `.node-version`.

* Build: `npm run build` (`tsc` for the client, then esbuild for the server into `dist/`).
* Test: `npm test` (Mocha over `dist/tests`, so build first; 49 tests pass).
* Lint: `npm run lint` does not run today (ESLint 9 finds no configuration file), so there is no lint check. CI (`release.yaml`) only builds and publishes a release; it does not run the tests.
* `npm run docs` regenerates `server/src/docs/modules.json` from the published module documentation (`server/src/docs/build_docs.mjs`; it needs the network).
* The server runs in the Node of VS Code, so its `@types/node` follows `engines.vscode` (`^1.123.0`, the first VS Code with Node 24). Raise `engines.vscode` before raising the Node types.

## Comments

* Write no comment by default. Add one only to say why: a constraint, a non-obvious decision, a workaround, an invariant, or a trap.
* Never say what the code already says. Never tell history: no issue or pull request numbers (a TODO is the exception, below), review findings, "used to" or "previously". That belongs in the commit message and the pull request.
* No commented-out code. Delete it; git remembers.
* A TODO links an issue: `TODO(#123): ...`. This is the one place for an issue number in a comment, because the link is what keeps the TODO from rotting.
* When you change or delete code, fix or delete the comments about it.
* Generated, never hand-edited: `server/src/docs/modules.json` (written by `npm run docs`), `dist/`, `client/out` and `server/out` (build output)
* To clean up existing comments, follow the guide <https://docs.sourceacademy.org/developer/comment-cleanup> (source: `app/developer/comment-cleanup.md` in the `docs` repository).
