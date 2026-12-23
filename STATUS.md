# STATUS: cite-path

> Working state for agents. Read at the start of every session, update before you finish (session protocol: `../../../../AGENTS.md`). Lifecycle and deployment facts (track, live URL, host, published version) live in `../../../STATUS.md`, row **cite-path**. Durable rules live in `AGENTS.md`.

_Last updated: 2026-12-23 by Claude (Claude Code)_

## Snapshot

| Field | Value |
| :--- | :--- |
| Stage | Live (Pre-release) |
| Version | 0.2.0 (source: `package.json`) |
| Branch | main |
| Lifecycle row | `../../../STATUS.md` → cite-path |

## Current focus

- None set yet. Take it from Arif's request and record it here.

## In progress

- None recorded.

## Waiting on Arif

- None recorded.

## Next up

- [ ] Graduate toward a stable 1.0 based on user feedback (portfolio target).

## Known issues

- None recorded.

## Session log

### 2026-12-23 · Claude (Claude Code) · Security dependency updates
- Changed: Combines Dependabot PRs #3, #4 and #5, which edit the same lockfile. Updates vite, tinypool and vitest 5.
- Verified: typecheck, build and all tests pass; `npm audit` reports 0 vulnerabilities. No version bump: only dev tools changed.

### 2026-12-23 · Claude (Claude Code) · Release skill sync
- Changed: synced the `release-mcp-package` skill from the workspace master. The Glama step now says to check the build steps for a fixed npm version. Updated the GitHub description and topics.
- Release: 0.2.0 is live on npm, GitHub, the MCP Registry and Glama. The Glama build step was still installing `citepath@0.1.3`; it now installs 0.2.0.
- Verified: `sync_kits.sh --check` is clean. Docs only, no code change.

### 2026-12-23 · Claude (Claude Code) · Release 0.2.0
- Changed: bumped `package.json`, `package-lock.json` and `server.json` (both fields) to 0.2.0, with Arif's approval. Ships the HTML parser replacement and limits below. Minor bump because `content_selector` no longer accepts jQuery extras.
- Verified: lint, typecheck, build, unit and integration tests, e2e, eval and production audit.
- Release: tag `v0.2.0` runs `release.yml`; Glama is released by hand after npm.

### 2026-12-23 · Claude (Claude Code) · HTML parser replaced, limits added
- Changed: `src/indexing/html.ts` uses `parse5` 8 and `css-select` 7 instead of `cheerio` (its old `parse5` and `domutils` have high severity advisories, no fixed cheerio exists). Pages over 512 levels deep or 300,000 elements are reported as failed and keep their stored version. Removed quadratic steps. Added `.github/dependabot.yml`.
- Behavior: `content_selector` takes standard CSS only; jQuery extras such as `:eq()` and `:first` no longer work.
- Verified: lint, typecheck, build, unit and integration tests (253), e2e (6), eval; `npm audit --omit=dev` is clean. Output is identical to 0.1.4 on 25 HTML files, 12 of them real docs pages.
- Follow ups: released as 0.2.0 (see entry above).

### 2026-12-13 · Claude (Cowork) · Agent setup
- Changed: created this `STATUS.md` from git history and `Web & Others/STATUS.md`; other agent files touched: AGENTS.md.
- Verified: not run (documentation only, no code changed).
- Follow ups: the open items above.
- Recent commits at setup time:
  - `2026-12-13 f5b21df chore(deps): resolve high/critical production vulnerabilities via npm audit fix`
  - `2026-12-13 4e72342 ci: standardize release/CI pipelines, validate server.json in CI, drop smithery mcpb`
  - `2026-10-20 15aeadd 0.1.4`
  - `2026-10-20 524cc4b MCP: rename search tool to search_passages and add glama.json`
  - `2026-10-16 fed1d09 README: add Glama MCP server badge`

## Earlier history

- None yet.
