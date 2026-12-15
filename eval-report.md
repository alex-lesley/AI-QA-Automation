# Suite reliability report

**Maintained by:** `eval-report` skill — **mandatory** orchestrator close-out (see `.cursor/rules/qa-orchestrator.mdc` → Done).  
**Repo:** [alex-lesley/AI-QA-Automation](https://github.com/alex-lesley/AI-QA-Automation)  
**Generated:** 2026-12-15  
**Window:** last **15** `playwright.yml` CI runs (2026-10-27 → 2026-12-08), plus backlog cron outcome for 2026-12-15.

Cursor has **no built-in telemetry** for flake, heal, generation-gate, or ask-vs-guess. Every number below was derived manually from GitHub Actions logs, PR/commit history, and this session.

---

## Backlog run (2026-12-15T19:17Z)

| | |
|--|--|
| **Tickets attempted** | **0 / 5** (budget unused) |
| **PRs opened** | Eval close-out only (this branch) |
| **Blocker** | Atlassian MCP `needsAuth`; `mcp_auth` is desktop-only in cloud automation. No `ATLASSIAN_*` secrets on the pod (`.env` absent; `list-available-secrets` shows bindings but no stored values). Cannot JQL `project = DS AND status = "In Progress" AND labels != tests-generated`. |
| **Next unblock** | Add Cloud Agent / environment secrets `ATLASSIAN_API_TOKEN`, `ATLASSIAN_EMAIL`, `ATLASSIAN_BASE_URL` (and optionally authenticate Atlassian MCP in Cursor desktop for non-cron runs). Jira cloud: `legionqaschool.atlassian.net` (cloudId `f72d2b24-8968-4705-8538-069e61d5ed43`). |

---

## 1. Flake rate

| | |
|--|--|
| **Number** | **6** flaky test results across **4 / 15** workflow runs (26.7% of runs had ≥1 retry-pass) |
| **How measured** | `gh run list --workflow=playwright.yml --limit 15`, then `gh run view <id> --log` for Playwright summary lines containing `N flaky`. Runs with flake: [45468778115](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/45468778115) (1), [44157585349](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/44157585349) (3), [42884338639](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/42884338639) (1), [41701844065](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/41701844065) (1). Recent runs in the window are mostly eval-report PR CI (smoke/sanity), not full regression. |
| **What it tells us** | Flake is intermittent on smoke/sanity slices; the last 15 runs do not represent a full tagged regression matrix. |

---

## 2. Heal success rate

| | |
|--|--|
| **Number** | **0 / 0** clean heals · **Masked regressions: 0** |
| **How measured** | `gh pr list` / search for `heal/` branches and post-triage POM-only repairs. No drift-heal repair PRs in the measured window; assertion hook blocks weakened expects. |
| **What it tells us** | Heal path remains **unexercised** on classified drift during backlog crons (backlog never reaches test execution while Jira is blocked). |

---

## 3. Generation-gate pass rate

| | |
|--|--|
| **Number** | **Unavailable for this window** — **0** new `tests-generated` PRs since last report; backlog could not generate specs |
| **How measured** | `gh pr list --label tests-generated` → empty (label may exist only on merged/closed PRs). Historical gate still **1 / 1** on [#5](https://github.com/alex-lesley/AI-QA-Automation/pull/5) (DS-4) from prior measurement — not re-counted as new. |
| **What it tells us** | Generation gate cannot be evaluated while Jira auth blocks every cron run (sixth consecutive week at 0/5 tickets). |

---

## 4. Ask-vs-guess

| | |
|--|--|
| **Number** | **Not instrumented suite-wide.** This session: **asks 0 blocking**, **guesses 0 material** (stopped at auth blocker; did not invent ticket keys or AC) |
| **How measured** | Session review only; no Cursor telemetry. |
| **What it tells us** | Correct behavior on blocked runs is to record the blocker and close out with eval-report rather than guessing backlog contents. |

---

## Top reliability risk

**Backlog automation is blind:** without Jira credentials or authenticated Atlassian MCP in cloud agents, every Tuesday cron burns budget **0/5** while In Progress tickets may still lack `tests-generated`. This is a process reliability failure more urgent than test flake.

Secondary: recent `playwright.yml` signal is mostly smoke/sanity on eval-report PRs — full regression health on `main` is under-sampled in this 15-run window.

## Next action

1. **Wire Jira for cloud backlog runs** — environment secrets `ATLASSIAN_API_TOKEN`, `ATLASSIAN_EMAIL`, `ATLASSIAN_BASE_URL` (see `.env.example` / README Agent section) and verify JQL returns tickets before the next cron.  
2. **Authenticate Atlassian MCP** in Cursor desktop for interactive orchestrator runs.  
3. After (1), re-run backlog manually once to confirm analyze → spec → green → PR → `tests-generated` label on a single ticket before relying on cron alone.