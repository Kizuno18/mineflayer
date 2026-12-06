---
name: mineflayer-workflow
description: Develop, test, lint, and submit clean upstream PRs for PrismarineJS/mineflayer. Use when editing Mineflayer bot plugins, packet handlers, version-specific behavior, TypeScript typings (index.d.ts), docs, or internal/external Mocha tests in mineflayer.
---

# Mineflayer Development & PR Workflow

`mineflayer` provides a high-level Node.js API for creating Minecraft bots across many Java Edition versions (`engines.node >= 22`, CI runs Node 24 + Java 25).

## Key Entrypoints & Layout

- `index.js`, `index.d.ts`: Package entrypoint and public TypeScript declarations.
- `lib/loader.js`, `lib/plugin_loader.js`, `lib/version.js`: Bot bootstrap, plugin registration, and `testedVersions` / `supportedVersions`.
- `lib/plugins/`: Core bot plugins (e.g., `team.js`, `entities.js`, `scoreboard.js`, `physics.js`, `inventory.js`).
- `lib/`: Shared data models (`team.js`, `scoreboard.js`, `bossbar.js`, `conversions.js`, `promise_utils.js`).
- `test/internalTest.js`: Fast offline mock-server tests looped over `mineflayer.testedVersions`.
- `test/externalTest.js`, `test/externalTests/`: Live vanilla server integration tests via `minecraft-wrap`.
- `docs/api.md`, `docs/README.md`: Documentation (`prepublishOnly` copies `docs/README.md` to `README.md`).

## Test & Lint Commands

Run lint and targeted tests before every commit:

```bash
npm run lint
npm run fix
npx mocha test/internalTest.js -g "1.20.4v" --exit
npm run mocha_test -- -g "1.21.4v"
npm test
```

- `npm run lint` runs `standard && standard-markdown` (both JS and Markdown code fences are checked).
- `npm test` triggers `pretest` (`npm run lint`) before `mocha --reporter ./test/common/durationsReporter.js --exit`.
- Filter by version with `-g "<version>v"` (matching CI's `npm run mocha_test -- --retries 3 -g "${v}v"`).

## Upstream Sync & PR Branch Workflow

1. Sync `master` from upstream before starting work:

```bash
git fetch upstream
git checkout -b fix/<short-slug> upstream/master
```

2. Keep each PR focused on a single bug or feature; never mix unrelated plugin edits or formatting churn.
3. Add a regression test in `test/internalTest.js` (preferred over slow external tests whenever packet-level mocking suffices) and verify across multiple protocol eras (pre-1.13, 1.13-1.20.x, 1.21+).
4. Push the topic branch to `origin` (`Kizuno18/mineflayer`) and open a PR targeting `PrismarineJS/mineflayer` `master`.

## Repo-Specific Gotchas

- **Multi-version test matrix & duration gate**: CI groups `lib/version.js` `testedVersions` and compares per-test timings against the slowest of `master`'s last 10 runs (`test/common/compareDurations.js`). Avoid unnecessary sleeps or timeouts in tests.
- **Event payload capture before deletion**: Capture object references before mutating state maps. In `lib/plugins/team.js`, deleting `teams[teamName]` before `bot.emit('teamRemoved', ...)` caused listeners to receive `undefined` instead of the removed `Team` instance.
- **Protocol-era packet branching**: Check `bot.supportFeature(...)` or `registry.version['>='](...)` when handling versioned packets (e.g., 1.20.3+ `scoreboard_score`/`reset_score` and NBT titles, 1.21.2+ `entity_teleport` relative flags, 1.21.6+ mapped team `mode` strings vs numeric modes).
- **Hot-path handler selection**: For high-frequency packets (such as `entity_teleport`), pick the version-specific handler once at plugin `inject()` time rather than branching on every packet.
- **Markdown lint**: Because `npm run lint` runs `standard-markdown`, any code snippet edited in `docs/` must also pass StandardJS rules.
