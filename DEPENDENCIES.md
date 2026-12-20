# Dependency State

Last reviewed: 2026-12-20

State file for the `upgrade-deps` skill (rules: `~/.agents/custom-skills/upgrade-deps/SKILL.md`).
Full per-pass detail lives in `git log -p DEPENDENCIES.md pnpm-lock.yaml`.

## House rules

- **Package manager:** pnpm 12.29.0, pinned only in `packageManager` (`mise.toml` has no pnpm line; CI `pnpm/action-setup` reads `packageManager`). pnpm 12 records itself under `packageManagerDependencies` in `pnpm-lock.yaml`.
- **Runtime:** Node 26. `mise.toml` pins the major only (`node = "26"`, floats), `engines.node` is `>=26` and `engineStrict: true` in `pnpm-workspace.yaml`, CI `node-version: 26`. Node runs the `.ts` files directly (no build step). `@types/node` follows the Node major (`^26`).
- **Gate:** `pnpm-workspace.yaml` `minimumReleaseAge: 7200` (minutes, 5 days).
- **Green gate:** `pnpm lint` (`biome check . && tsc`) and `pnpm test` (`node --test tests/`, no network). CI also runs `pnpm audit --prod`.
- **Biome `$schema`** in `biome.jsonc` names the Biome version: move it with `biome migrate --write` whenever `@biomejs/biome` moves, or Biome prints a schema-mismatch info line.
- **Deploy:** nothing deploys. GitHub Pages serves `docs/` from `main`; no package is published (`private: true`).
- **Public repo.** Keep the Supadata badge and referral link in the README and `docs/index.md` (see `knowledge/video-to-obsidian.md`).

## Why these packages are here

### `@supadata/js`

The official Supadata SDK: transcript and metadata calls. Its types are wrong in places, so `src/supadata.ts` parses every response with zod.

### Smaller additions

| Package | Range | Why |
| ------- | ----- | --- |
| `@supadata/js` | `^1.4.0` | Supadata SDK; see above. |
| `zod` | `^4.6.7` | Parses every Supadata response. |
| `@biomejs/biome` | `^2.6.11` | Lint and format (`pnpm lint`). |
| `@types/node` | `^26.6.12` | Node 26 types; follows the runtime major. |
| `typescript` | `^7.0.2` | `tsc` typecheck only; Node runs the `.ts` files. |

## Major Upgrades Blocked

None.

## Open security advisories

None. Re-checked 2026-12-20 (`pnpm audit`: no known vulnerabilities).

## Active supply-chain exceptions

- `typescript` 7.1.2 and its `@typescript/typescript-*` platform packages (published 2026-12-17) came in on 2026-12-21 inside the 5-day gate: Edu's exception for this round. `pnpm-workspace.yaml` `minimumReleaseAgeExclude` names both at 7.1.2 exactly, because pnpm 12 checks the lockfile against the gate on every frozen install. Remove both entries on or after 2026-12-23.

## Last upgrade pass (2026-12-20)

**Gate exception, 2026-12-21:** `typescript` 7.0.2 -> 7.1.2. See Active supply-chain exceptions.

Base `73954d6` (`main`), gate 5 days, no PR (manual run, local branch `chore/deps-upgrade` only). First pass: this file is new.

**Upgraded**

| Package | From | To | Notes |
| ------- | ---- | -- | ----- |
| `@biomejs/biome` | 2.6.6 | 2.6.11 | `biome.jsonc` `$schema` moved with it. |
| `@types/node` | 26.6.6 | 26.6.12 | |
| `pnpm` | 12.15.0 | 12.29.0 | `packageManager`. 12.30.x was inside the gate. |

**Majors landed:** none. Action pins: `actions/setup-node` v7.1.0 to v7.2.0, `pnpm/action-setup` v6.1.0 to v6.1.1, both by SHA.

**Skipped this round**

| Package | Wanted | Reason |
| ------- | ------ | ------ |
| `pnpm` | 12.30.1 | Published 2026-12-17, inside the gate until 2026-12-22. |

**Nested refresh:** `pnpm update` no-op. **Security:** `pm audit-fix` exit 0, "0 vulnerabilities remain".

**Still outdated after this pass:** `pnpm` 12.30.1, inside the gate (Skipped).

**LLM models:** none; the CLI calls no model (Supadata is a transcript API).

**Tested:** `pnpm lint` exit 0, `pnpm test` 17 passed, 0 failed.

## Upgrade history

- **2026-12-20**: first pass: minor+patches + `pnpm` 12.29.0 + action pins

## Known Warnings

- Biome 2.6.11 `lint/suspicious/noUnnecessaryConditions` warns 8 times on the `switch` in `fromSupadataError` (`src/supadata.ts:206-219`), calling each `case` of the `z.enum` value unreachable. The enum holds every one of those values, so this is a false positive of the new rule; warnings only, `pnpm lint` still exits 0. Biome 2.6.6 did not warn.
