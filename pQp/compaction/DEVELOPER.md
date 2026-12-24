# Developer / PR review guide: Compaction thresholds + skill adherence (consolidated)

Base: `upstream/dev` @ `8d3fd1b49f` · Branches: `compaction-thresholds` @ `90735f9b7f`,
`compaction-skills` @ `4557c43e9c` (stacked on thresholds). This guide replaces the
per-package guides in `pQp/compaction-thresholds/DEVELOPER.md` and
`pQp/skill-adherence/DEVELOPER.md` (old base `publish/…` @ `84968efb94`).

## Summary for review

Two stacked, local-only core changes:

1. **Thresholds** — effective trigger `E = min(B, T)`. `B` (`calculateCeiling`) stays
   the absolute upper bound; `T` comes from one optional source. No request option,
   no provider API field, no change to native compaction, `keep`, `summarize`, or
   `context-usage`.
2. **Skill adherence** — after summary compaction, selected loaded skills are
   re-injected verbatim as durable synthetic messages under a fixed wrapper. A
   two-guard ladder (share 10/25/50% on one denominator, plus `total >= E`) prevents
   a re-injection loop. Modes `off` (default), `big`, `custom`; subagents opt-in only.
   No new table, migration, event type, or prompt-cache invalidation.

## Threshold resolution contract

| Priority | Source | Field | Type |
|---|---|---|---|
| 1 | resolved model settings (model overrides provider) | `compactionThreshold` | `PositiveInt` input tokens |
| 2 | resolved model settings (model overrides provider) | `compactionThresholdPercent` | `Percent` (`"1%"`–`"99%"`) |
| 3 | global config | `compaction.thresholds` | array of `{ context: PositiveInt, percent: Percent }` |
| 4 | – | `compaction.buffer` ceiling only | previous behavior |

- `thresholdTokens` sorts classes by `context` before selection: smallest class with
  `window <= context` wins; above the last class the last one applies.
- `shareTokens` parses `"80%"` or numeric `80`, rounds once to whole tokens.
- `triggerCeiling` returns `B` unchanged if `window <= 0` (unknown window) or `T`
  is undefined. It never returns more than `B`.
- Default classes (`DEFAULT_THRESHOLDS`): 300k/80%, 600k/50%, 1.3M/30%, 5M/12%.
  Explicit `compaction.thresholds` replaces them; `[]` disables classes.
- `due()` and the background precomputation ceiling both call `triggerCeiling`, so
  preparation starts early but summary swap still happens only when due.

## Threshold files and why each changed

| File | Change | Why |
|---|---|---|
| `packages/schema/src/config/compaction.ts` | `Threshold` class, `Info.thresholds` with description | Schema-driven config JSON and validation with field path |
| `packages/schema/src/provider.ts` | `compactionThreshold`, `compactionThresholdPercent` in `Provider.Settings` | `nativeSettings` strips named keys; policy never reaches the provider |
| `packages/schema/src/model.ts` | pick both fields into `Model.Settings` | Reuses existing merge inheritance; no second mechanism |
| `packages/core/src/model-resolver.ts` | carry both values on `Resolved` | Session resolves its trigger from the resolved model |
| `packages/core/src/config/normalize.ts` | decode `compaction.thresholds` via `decodeEncoded` | Whole field rejected with `[compaction, thresholds]` on any malformed entry |
| `packages/core/src/config/plugin/observers.ts` | pass `thresholds` into compaction `Settings` | Live config updates reach the compaction service |
| `packages/core/src/session/compaction.ts` | `DEFAULT_THRESHOLDS`, `triggerCeiling`, `thresholdTokens`, `shareTokens`, call sites | Single authoritative resolution point; `WHY:` comments pin precedence and `min` |
| `services/site/src/docs/content/compaction.mdx` | user docs (no new headings) | Keeps all 17 locale translations structurally valid |
| `packages/core/test/session-compaction-threshold.test.ts` | C01–C06 acceptance matrix (K09) | Pins `E = min(B, T)`, class boundaries, order independence, precedence, unknown window |
| `packages/schema/test/provider-compaction-threshold.test.ts` | schema rejection cases | Pins fail-loud validation |
| `packages/core/test/config/normalization.test.ts`, `session-compaction.test.ts`, `config/compaction.test.ts` | normalization + existing compaction contract; stale `ConfigObservers` expectation fixed test-only (`thresholds: []` per reload document, commit `90735f9b7f`) | Reload re-applies from initial settings, so the opt-out must repeat per reload |

## Skill-adherence contract (`packages/core/src/session/skill-adherence.ts`)

Pure, Effect-free and DB-free; config normalization, the runner, and deterministic
tests share one definition.

| Function | Contract |
|---|---|
| `decode` | `compaction.skills` → `Settings`; unknown/missing `mode`, empty `custom.include`, invalid `warn` ordering or non-boolean `agents` fail with field path |
| `validateInclude` | every `custom.include` ID must exist in `Skill.Service.list()`; unknown IDs are a visible config error |
| `agentEnabled` | `off` → false; explicit `agents[id]` wins; otherwise subagents off, main agents on |
| `omitListB` | in `big` for enabled agents, replace Liste B in recent compaction text with a short notice (names, tokens, share); Liste A stays |
| `WRAPPER` / `wrap` | fixed prefix "already active, do not restart setup", then full `skill.text`; trims only outer whitespace, inner indentation preserved |
| `candidates` | `off` → none; `custom` → configured order, deduplicated; `big` → all loaded minus runtime exclusions |
| `measure` | `skillTokens` from `wrap`, `total = baseTokens + skillTokens`, `share = skillTokens / total * 100`; level `ceiling` if `total >= ceiling`, else `stop`/`strong`/`notice`/`none` from `warn` |
| `notice` | visible text with skill names, total, skill tokens, share, E, and level message. **K06:** the shared stop label no longer instructs a question call; the service appends `multiple: true` only in the permitted branch and an explicit fail-closed note otherwise |
| `haltOutcome` | `question` permitted → `"question"`, denied → `"fail-closed"` |
| `injectionKey` | `${compactionSeq}:${skillID}` for deterministic replay idempotency |

## Skill-adherence service (`packages/core/src/session/skill-adherence-service.ts`)

- Hooked after `Compaction.Ended` in `session/compaction.ts` with resolved `Settings`,
  effective ceiling `E`, `baseTokens`, `agent`, `session`, `compactionSeq`, `native`.
  **K01:** `E` is `triggerCeiling(...)`, not `calculateCeiling(...)` — the adherence
  path must halt at the same effective threshold as the trigger path.
- **Replay guard:** queries `SessionEvent.Synthetic` rows with
  `metadata.skillAdherence.compactionSeq` before injecting; covers reinject control
  epochs and notice-only epochs alike.
- **Durable activation sources:** `skill` messages, `user` messages with
  `message.skills` that carry text, and prior `reinject` synthetics (prefix stripped).
- **Durable runtime opt-outs:** synthetic control messages
  `metadata.skillAdherence: { kind: "exclude" | "include", skill }`, empty prompt
  text, ordered by `seq`; last control per skill wins. No inheritance into
  children/forks; reverted with the normal synthetic boundary.
- **Chat write path (K04):** none existed (readers only). The existing
  permission-checked `skill` tool gained optional `action: "exclude" | "include"`;
  it publishes the control for the invocation session and a resolved known skill ID
  only. Unknown IDs are rejected and write nothing. Controls never enter
  model-visible history.
- **Halt:** visible notice (names, tokens, share, E); `question` (`multiple: true`)
  instruction only when `Permission.Policy.evaluate(policy, "question", "*")`
  permits, otherwise explicit fail-closed note and no dialog. The service does not
  auto-evaluate question answers; choices are recorded via the K04 entrance.
- **Native compaction (K03):** caller no longer excludes native results; the service
  publishes exactly one factual provider-managed hint — no ceiling-STOP, no question,
  no reinjection. Failed native compaction publishes nothing.
- **`big.followup`:** accepted for config compatibility, fixed `true`; skills loaded
  later in the session are always picked up, no static exclusion list.

## Skill-adherence files and why each changed

| File | Change | Why |
|---|---|---|
| `packages/schema/src/config/compaction.ts` | `SkillSettings` | published config JSON schema (additive conflict with thresholds block resolved by keeping both) |
| `packages/core/src/config/normalize.ts` | `normalizeCompactionSkills` | config validation with field path |
| `packages/core/src/config/plugin/observers.ts` | live `skills` observer | config reload reaches active sessions |
| `packages/core/src/session/skill-adherence.ts` | pure contract | one authoritative spec |
| `packages/core/src/session/skill-adherence-service.ts` | Effect service + `Layer` | durable synthetic injection, opt-out, halt, native hint |
| `packages/core/src/session/compaction.ts` | hook after `Compaction.Ended`, `Settings.skillAdherence`, `estimateAfterCompaction` | runs at the exact boundary with measured ceiling `E` |
| `packages/core/src/session/recent-text.ts` | Liste B suppression in `big` | avoids duplicate skill listing / prompt waste |
| `packages/core/src/session/context.ts`, `history.ts`, `runner/to-llm-message.ts` | synthetic boundary helpers | durable synthetics render correctly in LLM history |
| `packages/core/src/tool/plugin/skill.ts` | optional `action: exclude\|include` | K04 chat write path through the existing permission-checked tool |
| `services/site/src/docs/content/compaction.mdx` | user docs, **no new headings** | keeps 17 locale translations structurally valid |
| `packages/core/test/session-skill-adherence.test.ts` | S01–S16 contract tests + K05 custom-warn boundaries + wrapper multiline | pins decode, candidates, ladder, notice, halt, keys, wrapper |
| `packages/core/test/session-skill-adherence-service.test.ts` | service integration tests | pins injection, opt-out, halt fail-closed, epoch idempotency |
| `packages/core/test/session-compaction-adherence-integration.test.ts` | productive-path K01/K03/K04/K06 tests | real compaction → model context → question dispatcher → next cycle |

## Review checklist

1. Is `E = min(B, T)` enforced for every path (auto trigger, background preparation,
   adherence ceiling), including unknown windows?
2. Are all new provider/model fields absent from the outgoing request body?
3. Model-over-provider override via existing merge, no new inheritance layer?
4. Invalid class rejects the full list / whole `skills` field, never partial uptake?
5. `thresholds: []` restores exact pre-change behavior; `mode: "off"` leaves the
   baseline byte-for-byte unchanged?
6. Wrapper constant across skills/compactions; exactly one denominator including
   planned skill tokens; `total >= E` halts independently of share?
7. Unknown `custom.include` IDs a visible error; subagents off unless opted in?
8. Runtime opt-outs session-local, revert-safe, non-inherited, last control wins,
   never in model-visible history?
9. `question` instructed only when permitted (fail-closed otherwise); native
   compaction notice-only, exactly once per epoch?
10. `WHY:` comments on precedence, `min`, unknown window, sorting, wrapper,
    one-denominator, halt, idempotency, and `big.followup` decisions?
11. Do the 17 translated `compaction.mdx` pages still match the English headings?

## Verification (final state, 2026-12-24)

```bash
bun run check                                                    # root, 35/35 on both branches
cd packages/schema && bun test test/provider-compaction-threshold.test.ts
cd packages/core && bun test test/session-compaction-threshold.test.ts \
  test/config/compaction.test.ts test/config/normalization.test.ts \
  test/session-compaction.test.ts test/session-skill-adherence.test.ts \
  test/session-skill-adherence-service.test.ts \
  test/session-compaction-adherence-integration.test.ts          # 168 pass combined
cd services/site && bun typecheck && bun src/docs/script/check-translations.ts && bun run build
cd packages/core && bun test                                   # full core: see limits
```

Observed final numbers: thresholds focused 132 pass; combined focused 168 pass;
`bun run check` 35/35 on both trees; site checks exit 0 (8126 assets). Full
`packages/core` run: 9037 pass / 341 skip / 3 fail / 1 error (the error is the
intentional rollback fixture in `database-migration.test.ts`, whose test passes).

## Known limits and open points

- **No general loop-freedom claim (K07).** A threshold below system prompt + `keep`
  repeats compaction identically on U and on the thresholds branch — physical lower
  bound, misconfiguration, not a loop bug. Any progress guard is a product decision,
  deliberately not invented here.
- **Supervisor baseline (K08).** `test/plugin/supervisor.test.ts` fails identically
  on unchanged U (9 pass / 2 fail, isolated, twice); a third supervisor timing test
  times out only under full-suite load (isolated green on both sides). Unrelated to
  compaction; the full-core run must not be reported fault-free.
- **Default classes are active without opt-in.** Set `thresholds: []` for exact
  legacy behavior; `mode: "off"` (default) leaves skill behavior unchanged.
- `context-usage` continues to display `B`, not `E`. Native compaction is
  provider-owned: hint only, never reinjection.
- `question` selection is executed by the agent with the existing tool, not
  auto-evaluated by the service. No claim about arbitrary models' behavior.
- No live TUI or nightrun acceptance; all evidence is deterministic and local.
  Acceptance is for U @ `8d3fd1b49f`; re-check on then-current `dev` before
  submission. Push/merge/PR remain Sebastian-only actions.
