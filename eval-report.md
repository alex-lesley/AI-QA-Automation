# Suite reliability report

**Maintained by:** `eval-report` skill — **mandatory** orchestrator close-out (see `.cursor/rules/qa-orchestrator.mdc` → Done).  
**Repo:** [alex-lesley/AI-QA-Automation](https://github.com/alex-lesley/AI-QA-Automation)  
**Generated:** 2026-12-08 (Tue backlog cron `15 19 * * 2`)  
**Window:** last **15** `playwright.yml` CI runs (2026-10-26 → 2026-12-01), labeled generation PRs, and this automation session.

Cursor has **no built-in telemetry** for flake, heal, generation-gate, or ask-vs-guess. Every number below was derived manually from GitHub Actions logs, PR/commit history, and this session.

---

## 1. Flake rate

| | |
|--|--|
| **Number** | **6** flaky test results across **4 / 15** runs (26.7% of runs showed ≥1 retry-pass) |
| **How measured** | `gh run list --workflow=playwright.yml --limit 15` → `gh run view <id> --log` for Playwright summary (`N flaky`). Runs with flake: [45468778115](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/45468778115) (1), [44157585349](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/44157585349) (3), [42884338639](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/42884338639) (1), [41701844065](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/41701844065) (1). Total pass count not re-aggregated across shards — use flake **count** and **runs-with-flake** as the actionable signal. |
| **What it tells us** | Retry-passes still occur on `@smoke` / `@sanity` slices; most recent green smoke run [46724356123](https://github.com/alex-lesley/AI-QA-Automation/actions/runs/46724356123) had **0** flaky. |

---

## 2. Heal success rate

| | |
|--|--|
| **Number** | **0 / 0** clean drift heals · **Masked regressions: 0** |
| **How measured** | `gh pr list` / search for `heal/*` repair PRs and post-triage POM-only locator fixes. None found beyond infrastructure ([PR #4](https://github.com/alex-lesley/AI-QA-Automation/pull/4)). |
| **What it tells us** | Heal pipeline remains **unexercised** on real drift; success rate undefined until first classified drift heal is proven green with assertions unchanged. |

---

## 3. Generation-gate pass rate

| | |
|--|--|
| **Number** | **1 / 1** (100%) of `tests-generated` PRs met green + conforming + maps-to-AC on first open |
| **How measured** | `gh pr list --label tests-generated` → only merged [#5](https://github.com/alex-lesley/AI-QA-Automation/pull/5) (DS-4). **This backlog run:** **0** new generation PRs (Jira blocked — see below). |
| **What it tells us** | Historical gate still n=1. Eight consecutive Tue crons (2026-10-27 → 2026-12-08) processed **0** tickets because Jira cannot be queried from cloud pods. |

---

## 4. Ask-vs-guess

| | |
|--|--|
| **Number** | **Not instrumented suite-wide.** This session: **0** blocking asks, **0** material guesses acted on (stopped at auth blocker) |
| **How measured** | Session review — no ticket AC to infer; did not invent Jira issues or env secrets. |
| **What it tells us** | Blocked runs avoid guess-based test generation; restoring Jira access is the gating item before ask-vs-guess matters again. |

---

## Backlog run summary (2026-12-08T19:17Z)

| Item | Result |
|------|--------|
| **Tickets attempted** | **0 / 5** budget |
| **Queue** | JQL `project = DS AND status = "In Progress" AND labels != tests-generated` — **not executed** |
| **Blocker** | Atlassian MCP `needsAuth`; interactive `mcp_auth` unavailable in cloud agents; no `ATLASSIAN_*` env on pod |
| **Memory: completed tickets** | DS-1, DS-2, DS-3, DS-4, DS-5, DS-119, DS-120, DS-129, DS-131, DS-177 (tests-generated on Jira — unverified this run) |

---

## Top reliability risk

**Backlog automation cannot reach Jira.** Without Atlassian MCP sign-in (desktop IDE) or team secrets (`ATLASSIAN_API_TOKEN`, `ATLASSIAN_EMAIL`, `ATLASSIAN_BASE_URL`) on the Cloud Agent environment, every cron exits at step 0 — no new specs, no `tests-generated` labels, stale coverage vs. active DS stories.

Secondary: generation-gate sample size still n=1; heal path unproven.

## Next action

1. **Unblock Jira:** Sign in to Atlassian MCP in Cursor desktop **or** add the three `ATLASSIAN_*` secrets to the Cloud Agent environment / GitHub `test-generation` environment.  
2. Re-run backlog cron; process up to 5 In Progress tickets without `tests-generated`.  
3. (Ongoing) Add CI log/JSON reporter upload so flake counts update without hand-grepping 15 runs.