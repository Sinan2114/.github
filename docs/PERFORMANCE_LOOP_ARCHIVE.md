# Performance Loop plan (historical archive)

> **Historical record, not current guidance.** This plan was written in March
> 2026, and its repository table was last changed on 2026-10-13. Versions, example
> counts, performance figures, phases and team rules describe that time. The text
> was moved here from `AGENTS.md` in December 2026 for
> [#84](https://github.com/cubrid-lab/.github/issues/84); only the first heading
> and the path of one link changed. For work today, use the issues and
> instructions of each repository.

## Project context — Performance Loop System

The following dated plan and team agreements record an earlier initiative.
They are **not organization-wide contribution prerequisites, active issue
triage gates or restrictions on independent repository work**. Preserve the
history, but use current repository-specific issues and requirements for work.

### What This Is

A continuous **Performance Loop** across the CUBRID ecosystem:
benchmark → profile → optimize driver/ORM → re-benchmark → CI-verified regression prevention.

### Core Repos

Current release versions: live badges in [`profile/README.md`](../profile/README.md).

| Repo | Role | Current State |
|------|------|---------------|
| `cubrid-benchmark` | Benchmark suite (Python/TS/Go × CUBRID/MySQL) | Tier 0+1+Extended, CI, GitHub Pages — **most mature** |
| `pycubrid` | Python driver (PEP 249) | stable 1.x on PyPI — **async TLS + STARTTLS hardening, transport contract lock, 1.x compat-check CI gate; 2 perf cycles complete, 19% fetch improvement** |
| `sqlalchemy-cubrid` | SQLAlchemy 2.0–2.1 dialect | stable 1.x on PyPI — **SQLAlchemy 2.0–2.1 compat shims, async integration stability; query compilation optimized** |
| `cubrid-mcp-server` | MCP server (LLM ↔ CUBRID) | 0.x beta on PyPI — **11 read-only tools plus opt-in `execute_write`, read-only whitelist + opt-in write mode, multi-connection, audit log, docs site live** |
| `cubrid-cookbook` | Runnable examples across all languages | Python: **68 examples, 45 CI golden-verified on CUBRID 11.2 + 11.4**, one-command dashboard template; other languages planned |

### Supporting Repos

`cubrid-client` (TS), `cubrid-go`, `cubrid-rs`, `drizzle-cubrid`, `gorm-cubrid`, `sea-orm-cubrid`

### Execution Phases

| Phase | Period | Focus |
|-------|--------|-------|
| R0: Baseline Reset | Week 1-2 | Scope reset, baseline recording, plan rewrite |
| R1: Measurement | Week 3-5 | Tier 2 ORM benchmarks, reproducibility policy |
| R2: Python Optimization | Week 6-10 | pycubrid profiling, serialization + cursor fetch optimization |
| R3: ORM Validation | Week 11-14 | sqlalchemy-cubrid optimization, 2nd pycubrid cycle |
| R4: Stability | Week 15-18 | cubrid-client resilience (nice-to-have) |
| R5: CI & Regression | Week 19-22 | Compare script, cookbook standardization |
| R6: Finalization | Week 23-32 | Evidence pack, demo, documentation |

### Hero Metric

**Python driver MySQL 대비 성능 갭 감소** — before/after 수치가 핵심 스토리.

### Decision Gate (Week 8)

pycubrid 최적화 결과 +10% 이상이면 계속, 미만이면 Go/TS 성과 중심으로 내러티브 피벗.

### Narrative

"Build Once, Improve Continuously" — 매일 밤 자동 벤치마크, PR마다 회귀 감지, 재현 가능한 one-command 데모.

### Must-Have Deliverables

1. pycubrid before/after 성능 수치
2. Tier 2 ORM 벤치마크
3. Performance Loop 2회 이상 완주 증명
4. one-command 재현 데모 (`docker compose up && make demo`)
5. 증거팩 (차트, 보고서)

## Historical team coordination (2-Person Team)

The notes below describe a past, internally coordinated team process. They do
not require outside contributors to obtain an assignee, prohibit legitimate
collaboration, impose a fixed branch prefix, or block unrelated upstream and
downstream contributions. Active ownership is established by the target
repository's actual GitHub issue, PRs and maintainer guidance.

### Rules

1. **Issue assignment is mandatory before starting work.** GitHub issue에 본인을 assign한 뒤 작업 시작. assign 안 된 이슈는 누구도 작업 중이 아님.
2. **한 이슈에 한 사람.** 같은 이슈에 두 사람이 동시에 작업하지 않는다.
3. **같은 파일 수정 금지.** 서로 다른 이슈더라도 같은 파일을 동시에 수정하면 충돌. 의심되면 먼저 PR 올린 사람이 우선.
4. **Branch naming**: `{username}/{issue-number}-short-description` (예: `jay/19-profiling`)
5. **PR 검토 및 병합.** 필수 GitHub CI 결과와 변경 영향을 확인한 후 책임 Maintainer가 병합을 결정한다. 보안·배포 등 고위험 변경은 독립적인 Maintainer 검토를 거친다.
6. **Phase 순서 존중.** Backlog에 있는 이슈는 해당 Phase의 선행 이슈가 Done이 될 때까지 착수하지 않는다.

### Parallel Work Guidelines

동시 작업 가능한 조합 (충돌 없음):
- Person A: `cubrid-benchmark` repo / Person B: `pycubrid` repo
- Person A: R1 measurement 이슈 / Person B: R2 profiling 준비 (단, R2 본격 최적화는 R1 완료 후)
- Person A: 벤치마크 인프라 (#6, #9) / Person B: profiling 인프라 (#14, #15)

동시 작업 **금지** 조합:
- 같은 repo의 같은 모듈 (예: 두 사람이 동시에 pycubrid/protocol.py 수정)
- upstream/downstream 동시 수정 (예: pycubrid API 변경 + sqlalchemy-cubrid에서 해당 API 사용)

### Daily Sync

- 작업 시작 전 담당 저장소의 Issues 및 Milestones 확인
- 작업 완료 시 PR 생성 및 해당 Issue 상태 업데이트
