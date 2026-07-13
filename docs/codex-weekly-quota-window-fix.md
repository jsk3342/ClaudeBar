# Codex Weekly Quota Fix — Window Classification by Duration

**Date:** 2026-07-13
**Branch:** `fix/codex-weekly-window-duration` (commit `0bf399c`)
**Status:** ✅ Fixed, tested, and live in the running menu-bar app.

## Symptom

The menu-bar GPT (Codex) usage label showed the weekly metric as `--%` — the
weekly quota disappeared. Session showed a value; weekly was blank.

## Root cause

OpenAI changed the Codex rate-limit structure at the weekly reset (~2026-07-13
04:00 KST). The account moved from **two windows (5h + 7d)** to a **single 7-day
window**, and that window now arrives in the `primary` slot with `secondary` null.

Live RPC response (`account/rateLimits/read`) for this account (`prolite` plan):

```json
"rateLimits": {
  "primary":   { "usedPercent": 1, "windowDurationMins": 10080, "resetsAt": 1784487668 },
  "secondary": null,
  "planType":  "prolite"
}
```

`10080 min = 7 days`; `resetsAt` = 2026-07-20 04:01 KST.

The old mapping was **positional**: `primary → session`, `secondary → weekly`
(`CodexUsageProbe.mapRateLimitsToSnapshot`). So the 7-day window landed in the
**session** quota, and the weekly slot stayed empty → menu bar `--%`. A side
effect: the app read this as session `0%` and fired a false "critical" alert.

## Fix

Classify each window by its **reported duration**, not its slot position.

| File | Change |
|------|--------|
| `Sources/Infrastructure/Codex/CodexUsageProbe.swift` | Add `windowDurationMins` to `CodexRateLimitWindow`. Replace positional mapping with `makeQuota(from:fallbackType:)`: `>= 24h → .weekly`, else `.session`. Falls back to slot position when duration is absent. |
| `Sources/Infrastructure/Codex/DefaultCodexRPCClient.swift` | Parse `windowDurationMins` from the RPC window dict. |
| `Tests/InfrastructureTests/Codex/CodexUsageProbeTests.swift` | Two tests: 7-day window in `primary` slot → weekly 99%; short (300min) window → session. |

Duration wins when present; the positional fallback keeps the existing TTY-parse
path (which has no duration info) and all prior tests green. Because the 5h
window no longer exists for this account, the **session slot is now legitimately
empty** (`--%`) and the weekly slot is filled.

Note: the response also carries per-model limits under `rateLimitsByLimitId`
(e.g. `codex_bengalfox` = GPT-5.3-Codex-Spark), also on 7-day windows. The probe
intentionally reads only `primary`/`secondary`, so those are not surfaced.

## Verification

- `Infrastructure` test suite: all Codex suites pass, including the two new
  duration tests. `** TEST SUCCEEDED **`.
- Rebuilt the app, replaced `/Applications/ClaudeBar-Custom.app` (old one backed
  up as `*.bak-20260713-091646-gptweekly`), restarted.
- Post-restart probe log confirms the fix:
  ```
  [probes] Codex probe success: 1 quotas found
    - Weekly: 99% remaining
  ```
  (Before: `- Session: 0% remaining`.)

## Local build gotcha (Xcode 26.5)

Building this repo locally on Xcode 26.5 hits **two** issues unrelated to the fix
above. CI already handles the first; both are needed for a local build.

1. **SwiftTerm `Shaders.metal` "Unexpected duplicate tasks"** (tuist/tuist#9111).
   Tuist registers the `.metal` file as both a source and a resource. The repo
   already ships `scripts/fix-swiftterm-metal.sh`, but it is wired **only into CI**
   (`.github/workflows/{tests,build,release}.yml`) — it is **not** run on local
   `tuist generate`. Run it manually after generating.

2. **Metal Toolchain is a separate download on Xcode 26.5.** With the resource
   kept, the `.metal` file must compile, which needs the toolchain:
   `xcodebuild -downloadComponent MetalToolchain` (~688 MB, one time).

### Verified local build sequence

```bash
tuist install                      # if checkouts are missing
tuist generate
./scripts/fix-swiftterm-metal.sh   # remove duplicate metal source entry (local: manual)
# one-time on Xcode 26.5+: xcodebuild -downloadComponent MetalToolchain
xcodebuild build -scheme ClaudeBar -workspace ClaudeBar.xcworkspace \
  -configuration Release -destination 'generic/platform=macOS'
```

Also required once (fresh Xcode install): `sudo xcode-select -s /Applications/Xcode.app`,
`sudo xcodebuild -license accept`, `xcodebuild -runFirstLaunch`.

## Follow-ups (not done)

- Consider wiring `fix-swiftterm-metal.sh` into the local generate flow (a Tuist
  post-generate step, or documenting it in the README build section) so local
  builds don't silently break after `tuist generate`.
- The commit is on a branch, not pushed / not merged to `main`.
