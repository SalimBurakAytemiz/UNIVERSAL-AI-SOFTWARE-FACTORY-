<!-- //TR: V2_CANDIDATE oturumunun güvenli kontrol noktası (2026-12-02): birleşen PR'lar, kalan işler ve kaybolan yerel durum; oturum kesilip bu notla devam edilebilir. -->
# V2_CANDIDATE checkpoint — 2026-12-02

## Merged into v7/integration (head c7ed827a at checkpoint)
- #445 P-A + strict sandbox (head fccff2ee) — merged.
- #446 P-B mission authorization + DSK-T0007 WSL2 provider, egress proxy, pinned artifacts, install workflow, acceptance doc (head f3c26a60) — merged.
- #447 protected wiring: WSL2 provider + isolationGate + authorization routes + sandbox install + authorization submit; trust-root reseal (head b1923a4c) — merged.

## Remote branches (pushed, safe)
- claude/fv2dev-dsk-t0008-runner-passive fccff2ee, -mission-auth f3c26a60, claude/fv2dev-dsk-t0007-server-wiring b1923a4c (all merged)
- claude/fv2dev-dsk-t0008-readiness efb8aeda, -limits c4c771a6 (superseded by #432/#433, already merged)

## LOST with the old container (never pushed; recreate only on request)
- PR-2 forceLoginMethod draft (local 62717d45, branch claude/fv2dev-dsk-t0008-login-method): claude-profiles.ts forceLoginMethod "claudeai" + tests. BLOCKED anyway on the protected broker allow-list (scripts/claude-builder-broker.mjs SETTINGS_TOP_KEYS) + trust-root.
- FV2-T0009 P1a (local f4cef531, branch claude/fv2-t0009-core-p1): core/contract.mjs, core/merge-decision.mjs, core/boundary.mjs + 26 tests. Paused by the Founder.
- Scratchpad notes (design drafts). Their content is reflected in the merged code and PR bodies.

## Next (pending, none started)
1. Founder Windows acceptance run: docs/acceptance/windows/DSK-T0007-ACCEPTANCE.md (WSL2 now being enabled on the Founder's PC). Real execution stays disabled until a full PASS.
2. PR-2 broker enforcement (protected, needs Founder approval) — recreate the client change first.
3. #442 vs main.mjs reseal ordering (owned by V4.1).
Security invariants unchanged: no paid API, no LIVE cutover, no merges by this session, protected files only with explicit authorization.
