# Suite reliability report

**Maintained by:** `eval-report` skill — **mandatory** orchestrator close-out (see `.cursor/rules/qa-orchestrator.mdc` → Done).  
**Repo:** [alex-lesley/AI-QA-Automation](https://github.com/alex-lesley/AI-QA-Automation)  
**Generated:** 2026-12-29  
**Window:** last **15** `playwright.yml` CI runs (2026-10-27 → 2026-12-08), plus backlog cron outcome for 2026-12-29.

Cursor has **no built-in telemetry** for flake, heal, generation-gate, or ask-vs-guess. Every number below was derived manually from GitHub Actions logs, PR/commit history, and this session.

---

## Backlog run (2026-12-29T19:15Z)

| | |
|--|--|
| **Tickets attempted** | **0 / 5** (budget unused) |
| **PRs opened** | Eval close-out only (this branch) |
| **Blocker** | Atlassian MCP namespace `needsAuth`; `mcp_auth` returns *interactive MCP authentication is only available in the Cursor desktop IDE*. No `ATLASSIAN_*` / `JIRA_*` in pod environment; Cloud Agent `list-available-secrets` shows bindings (`ATLASSIAN_API_TOKEN`, `ATLASSIAN_EMAIL`, `ATLASSIAN_BASE_URL`, `JIRA_PROJECT_KEY`) but **no stored values**. Cannot JQL `project = DS AND status = "In Progress" AND labels != tests-generated`. |
| **Known completed (historical)** | DS-1, DS-2, DS-3, DS-4, DS-5, DS-119, DS-120, DS-129, DS-131, DS-177 — `tests-generated` from prior runs (automation memory). |

---

## 1. Flake rate

| | |
|--|--|
| **Number** | **6** flaky test results across **4 / 15** workflow runs (26.7% of runs had ≥1 retry-pass) |
| **How measured** | `gh run list --workflow=playwright.yml --limit 15`, then `gh run view <id> --log` for Playwright summary lines containing `N flaky`. Runs with flake: [45468778115](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/45468778115) (1), [44157585349](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/44157585349) (3), [42884338639](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/42884338639) (1), [41701844065](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/41701844065) (1). Latest run in window: [48140491447](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/48140491447) (2026-12-08, 10 passed, no flaky). No new `playwright.yml` runs since 2026-12-08. |
| **What it tells us** | Flake is intermittent on smoke/sanity slices; the 15-run window still does not represent full regression health on `main`. |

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
| **Number** | **Unavailable for this window** — **0** new `tests-generated` PRs; backlog could not generate specs |
| **How measured** | `gh pr list --state all --label tests-generated` → only historical [#5](https://github.com/alex-lesley/AI-QA-Automation/pull/5) (DS-4). **Eight** consecutive Tuesday backlog crons blocked by Jira auth (2026-11-10 → 2026-12-29). |
| **What it tells us** | Generation gate cannot be evaluated while Jira auth blocks every cron run. |

---

## 4. Ask-vs-guess

| | |
|--|--|
| **Number** | **Not instrumented suite-wide.** This session: **asks 0 blocking**, **guesses 0 material** (stopped at auth blocker; did not invent ticket keys or AC) |
| **How measured** | Session review only; no Cursor telemetry. |
| **What it tells us** | Correct behavior on blocked runs is to record the blocker and close out with eval-report rather than guessing backlog contents. |

---

## Top reliability risk

**Backlog automation is blind:** without Jira credentials or authenticated Atlassian MCP in cloud agents, every Tuesday cron burns budget **0/5** while In Progress DS tickets may still lack `tests-generated`. This is a process reliability failure more urgent than test flake.

Secondary: `main` Playwright CI has not run on product changes since 2026-07-11; eval-report PR smoke/sanity runs under-sample full suite health.

## Next action

1. **Unblock Jira for Cloud Agents** — store app/environment secrets `ATLASSIAN_API_TOKEN`, `ATLASSIAN_EMAIL`, `ATLASSIAN_BASE_URL`, `JIRA_PROJECT_KEY` (mirror GitHub `didaxis_dev`) and/or add headless Jira REST to the automation using those env vars.  
2. **Reconnect Atlassian MCP** in Cursor Integrations (desktop) for interactive runs.  
3. **Consolidate stacked eval-only PRs** (#35–#44) when convenient so `main` `eval-report.md` reflects cron history.  
4. After (1), re-run backlog automation to process up to **5** In Progress tickets and restore generation-gate measurement.