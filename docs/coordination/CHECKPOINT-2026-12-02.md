# Coordinator checkpoint — 2026-12-02 ~20:20 UTC

Founder directive 2026-12-02 "RESUME PRODUCT DELIVERY" (items 1-9) is the active authority.
Main (v7/integration): c7ed827a2fb611ecc8b75294dcd58db9dc9747df (MAIN_PASS). No merges done since.

## Pushed heads (all work pushed, no local-only commits)
| PR | branch | head | state |
|---|---|---|---|
| #449 (new, T2, UASCO-T0089) | claude/builder-uasco-t0089-audit-2026-12 | 55afd5a4 | npm audit blocker fix (overrides cross-spawn 7.1.2, glob 14.0.7, minimatch 11.0.10, tar 8.0.5). CI running. Next: independent CLAUDE_REVIEWER, executor AUTO_MERGE, verify-main. |
| #442 Founder-tier T0016.D | claude/builder-uasco-t0016d-desktop-export-fix | e6320022 | merged main + main.mjs reseal (-> 5d5da603, generator-checked). CI red only from base-wide audit blocker. Review 6158175982 = BLOCKED (CI only; no code finding; body malformed by -f bug). Next after #449: merge main, check reseal, CI, fresh review, merge. |
| #397 | claude/builder-i-raw-error-sweep | d88495c4 | main merged (conflict resolved, additive) |
| #385 | claude/builder-f-layout-fixes-2 | d57ff10c | main merged (styles.css additive); needs Founder palette ack |
| #382 | claude/builder-i-company-academy | 30010210 | main merged clean |
| #383 | claude/builder-h-revision | 5ab43eaf | main merged clean |
| #379 | claude/builder-h-inbox-approvals | ff895cbe | main merged clean; needs Founder single-vs-dual queue decision |

All Founder-tier PRs need: re-merge main after each integration, CI green, fresh independent review binding (base = current main), then merge one at a time.

## Scheduler
- Heartbeat trig_01Wbpa8Dvtje62JZ6Sdfa7qc: every 6h (10 */6), silent when nothing actionable.
- Safety-net send_later trig_01SR6nBj7cBUakUZq6vogXko at 21:08 UTC (#449 CI).
- PR subscriptions: #442, #449.

## Notes
- Reviewer prompts must post with `-F body=@file` (not `-f`).
- Local container needs Node 24 (download from nodejs.org, sha-verified) + `npm ci --engine-strict=false`.
- Metrics: 278 merges total to integration; 19 since 2026-11-23; 53 main commits since 2026-11-23; idle gap 2026-11-25 18:58Z -> 2026-12-02 20:10Z (~169h).
