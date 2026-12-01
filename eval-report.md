# Suite reliability report

**Maintained by:** `eval-report` skill — **mandatory** orchestrator close-out (see `.cursor/rules/qa-orchestrator.mdc` → Done).  
**Repo:** [alex-lesley/AI-QA-Automation](https://github.com/alex-lesley/AI-QA-Automation)  
**Generated:** 2026-12-01  
**Window:** last **15** `playwright.yml` runs on `main` (unchanged since 2026-07-11), labeled generation PRs, and `test-generation.yml` through [run 46611804602](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/46611804602).

Cursor has **no built-in telemetry** for flake, heal, generation-gate, or ask-vs-guess. Every number below was derived from GitHub Actions logs, PR/commit history, and this backlog session (no Jira queue executed).

---

## Backlog cron (2026-12-01T19:15Z)

| | |
|--|--|
| **Tickets attempted** | **0 / 5** (budget unused) |
| **Outcome** | Blocked before Jira query — Atlassian MCP `needsAuth` (interactive OAuth unavailable in cloud agent); `list-available-secrets` shows **no values** for bound `ATLASSIAN_*` / `JIRA_PROJECT_KEY`; `request-environment-setup-actions` recorded |
| **PRs opened** | Eval close-out only (this branch) |
| **Labels applied** | None |

---

## 1. Flake rate

| | |
|--|--|
| **Number** | **6** flaky test results across **4 / 15** runs on `main` (26.7% of runs showed ≥1 flaky) — **no new `playwright.yml` on `main` since 2026-07-11** |
| **How measured** | `gh run list --workflow=playwright.yml --branch=main --limit 15` → historical `gh run view <id> --log` flake sums (last refreshed 2026-11-24 backlog PR) |
| **What it tells us** | Flake signal is **stale** on `main`; recent workflow activity is eval-only branches. Re-measure after a merge brings fresh Playwright runs back to `main`. |

---

## 2. Heal success rate

| | |
|--|--|
| **Number** | **0 / 0** clean drift heals · **Masked regressions: 0** |
| **How measured** | No `heal/*` repair PRs; backlog runs stop at Jira auth before triage/heal |
| **What it tells us** | Heal pipeline still **unexercised** on real classified drift in the automation window. |

---

## 3. Generation-gate pass rate

| | |
|--|--|
| **Number** | **1 / 1** historic (100%) on merged [#5](https://github.com/alex-lesley/AI-QA-Automation/pull/5) (DS-4) · **0** new `tests-generated` PRs since Jira auth failures |
| **How measured** | `gh pr list --label tests-generated`; `test-generation.yml` [46611804602](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/46611804602) failed on Playwright **ubuntu 26.04** browser install (before agent step) — same failure class as [45325357410](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/45325357410) |
| **What it tells us** | **Both** cloud cron and GitHub Actions generation paths cannot deliver specs until Jira creds exist on the agent **and** CI pins a Playwright-supported runner image. |

---

## 4. Ask-vs-guess

| | |
|--|--|
| **Number** | **Not instrumented suite-wide.** This run: **0 blocking asks**, **0 material guesses** (stopped at auth; no ticket keys or AC invented) |
| **How measured** | Session review of this cron — no fabricated DS tickets |
| **What it tells us** | Backlog stops cleanly when Jira is unreachable; risk remains **queue starvation** if env is not fixed. |

---

## Top reliability risk

**Jira unreachable from cloud backlog automation** — without MCP OAuth or populated `ATLASSIAN_*` Cloud Agent secrets, every Tue cron processes **0 tickets** while In Progress DS work may accumulate.

Secondary: **`test-generation.yml`** still fails at `npx playwright install` with *Playwright does not support chromium on ubuntu26.04-x64* ([46611804602](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/46611804602)).

Tertiary: **stacked eval-only PRs** ([#31](https://github.com/alex-lesley/AI-QA-Automation/pull/31)–[#39](https://github.com/alex-lesley/AI-QA-Automation/pull/39)) leave `main`’s `eval-report.md` stale until one merges.

## Next action

1. Add **Cloud Agent secrets** for `ATLASSIAN_API_TOKEN`, `ATLASSIAN_BASE_URL`, `ATLASSIAN_EMAIL`, `JIRA_PROJECT_KEY` (dashboard prompt from this run).  
2. Pin **test-generation** to `ubuntu-22.04` (or supported image) until Playwright supports ubuntu 26.04 runners.  
3. Merge or consolidate the backlog **eval-report** PR chain so `main` reflects the latest metrics.