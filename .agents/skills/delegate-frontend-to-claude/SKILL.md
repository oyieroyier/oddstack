---
name: delegate-frontend-to-claude
description: Keep backend implementation and integration under Codex ownership while delegating a bounded frontend slice to the local Claude Code CLI through a durable, bidirectional backlog. Use for full-stack work where Codex owns APIs, SQL, migrations, and backend contracts and Claude owns web UI; when a Codex-to-Claude or Claude-to-Codex session must survive token or execution outages; or when the user asks either model to resume a prior delegation.
---

# Delegate Frontend to Claude

Run a resumable two-model loop: Codex establishes and verifies the backend contract, Claude
implements the frontend slice, and Codex inspects and integrates the result. Persist every queue and
ownership transition in one repository-local backlog.

## Durable backlog

Before task implementation, read
[references/delegation-backlog-template.md](references/delegation-backlog-template.md) and create or
resume:

`plans/agent-handoffs/<task-slug>.md`

The backlog is the handoff source of truth. Temporary prompts point to it and do not replace it.
Keep detailed product requirements in their owning plan or architecture; the backlog records links,
model-owned queues, checkpoints, blockers, evidence, and the next owner.

Required rules:

- Record every Codex, Claude, and operator task before delegation.
- Give each task a stable id and checkbox.
- Create a `C-AUDIT-*` task for Codex's post-implementation frontend logic audit unless the user
  explicitly disabled peer audit; record any skip reason.
- Update status, next owner, exact changed paths, checks, and transition log before yielding.
- Record the repository's frontend paths and backend paths in the backlog, taken from its `AGENTS.md`.
  When they are separate repositories, record each one's path and commit.
- Let Claude edit only the recorded frontend paths, their tests, and this backlog.
- Put backend findings in the Codex return queue with evidence and acceptance criteria.
- When Claude can call Codex, invoke `codex-implementation` for authorized backend return tasks,
  then review the result and update the backlog before resuming frontend work.
- When either model cannot run, record `BLOCKED_CLAUDE_CAPACITY`, `BLOCKED_CODEX_CAPACITY`, or
  `BLOCKED_EXECUTION`, preserve its open queue, and leave an exact resume prompt in the backlog.
- A capacity or infrastructure failure never checks off affected work or turns partial files into
  evidence of completion. Preserve every affected task as open.
- Never use legacy `COMPLETE`. Closing the model queues moves the backlog only to
  `READY_FOR_INTEGRATION_REVIEW`; the root-owned decisive review determines
  `READY_FOR_OPERATOR`, and only the operator determines `ACCEPTANCE_COMPLETE`.

## Preserve ownership

- Keep the recorded backend paths, SQL, migrations, and backend contracts under Codex ownership.
- Give Claude direct ownership of implementation and tests under the recorded frontend paths.
- Require Claude to adversarially review the Codex-authored backend and contract diff before accepting the frontend contract.
- Ask Claude to report backend findings for Codex to adjudicate. Do not authorize it to edit backend-owned paths.
- Send confirmed frontend defects back to Claude. Do not silently take over material frontend implementation in Codex.
- Keep the human as the commit, push, and merge gate unless the current request explicitly authorizes those actions.

## 1. Scope the task

Read the repository guidance required by `AGENTS.md`. Start with:

```bash
git status --short
git diff --stat
git diff --name-only
rg -n "<task symbol or route>" <likely paths>
```

Split work that crosses more than the repository's diff or bounded-context limits. Identify:

- backend-owned files and behavior;
- shared contract files that Codex owns;
- frontend-owned files and route surfaces;
- acceptance criteria and non-goals;
- targeted backend, frontend, design-system, and visual-audit checks.

Create or update the durable backlog now. Record the source plan, starting `HEAD`, exact pre-existing
dirty paths, ownership split, queues, and next owner before changing implementation files.

Do not launch Claude over unrelated dirty work. If the tree is dirty, either finish an authorized backend checkpoint first or prove every existing change belongs to this task and use the runner's explicit `--allow-dirty` mode. Never stash, reset, or discard user work to manufacture a clean tree.

## 2. Implement and verify the backend first

Implement the backend and shared-contract slice directly in Codex. Validate request/response shapes, auth, error semantics, persistence, and migrations with targeted tests.

Before delegation, record the exact contract Claude must consume:

- backend review base and exact Codex-authored changed paths;
- endpoint and method;
- auth/permission and tenant/seller scope;
- request fields and validation;
- success payload, nullable/optional fields, and ordering;
- error status/code/message behavior;
- shared type or schema path;
- seed/fixture assumptions;
- backend verification already completed.

Write these facts to the durable backlog. Check off completed Codex tasks and set the next owner to
Claude only when the frontend contract is safe to consume.

Prefer a clean, authorized checkpoint. If committing is not authorized, keep the changes uncommitted and record the starting `HEAD`, status, and changed paths in the handoff.

## 3. Compose the Claude handoff

Read [references/frontend-handoff-template.md](references/frontend-handoff-template.md) and create a
filled prompt in a temporary file outside the repository. Point it to the durable backlog. Claude
does not inherit this Codex conversation.

Require Claude to:

- invoke its project-local `ui-nitpicker` skill for non-trivial UI work;
- adversarially review the Codex backend/contract diff first and return an explicit verdict with evidence;
- stop dependent frontend implementation when a backend finding invalidates the contract;
- escalate money/security MUST-FIX findings to the operator instead of silently accepting them;
- read `AGENTS.md`, the design doc it points to, and only the additional UI guidance it selects;
- implement only the named frontend behavior and tests;
- use the existing page shell, design-system primitives, and project navigation APIs;
- cover loading, empty, error, success, disabled, responsive, keyboard, and dark-mode states when applicable;
- run the targeted frontend checks, plus any design-system or page-audit commands `AGENTS.md` and its linked docs require for the touched paths;
- prove that every named API field is consumed by each intended route/surface rather than merely
  typed or wrapped in an unmounted component;
- record desktop/mobile parity, loading-skeleton parity, focused tests, web typecheck,
  design-system checks, page-audit results/demotions, and required manual visual checks;
- avoid commits, pushes, resets, stashes, branch changes, backend edits, dependency additions, and unrelated formatting;
- return a concise changed-files and verification report.

Put sensitive values, credentials, production data, and unrelated diffs outside the prompt.

## 4. Run Claude from Codex

Use the bundled runner so the prompt is evaluated inside Claude Code:

```bash
prompt_file="$(mktemp /tmp/claude-frontend-handoff.XXXXXX.md)"
# Fill the prompt file using the repository-approved editing mechanism.
.agents/skills/delegate-frontend-to-claude/scripts/run-claude-frontend.sh \
  --prompt-file "$prompt_file" \
  --backlog-file "plans/agent-handoffs/<task-slug>.md" \
  --repo "$PWD"
```

The runner requires a non-empty backlog under `plans/agent-handoffs/`, injects its path and update
rules into Claude's prompt, and allows that backlog itself to be dirty. When all other dirty files
are known in-scope task work and no clean checkpoint is authorized, add `--allow-dirty`. The runner
refuses other dirty files by default, verifies the CLI and repository, records before/after status,
and uses Claude's `acceptEdits` permission mode. It does not grant bypass permissions.

Tell the user before starting a potentially long Claude run. If Claude auth, capacity, or execution
fails, report the concrete failure and update the backlog before ending the Codex session. Preserve
Claude's open queue. Do not claim delegation occurred.

## 5. Inspect and integrate

After Claude returns, independently run:

```bash
git status --short
git diff --stat
git diff --check
git ls-files --others --exclude-standard
```

Inspect every frontend diff and untracked file. Confirm that Claude did not modify backend-owned paths, contracts, dependencies, generated files, or unrelated surfaces. Adjudicate every backend finding against the source and tests; money/security MUST-FIX findings require the repository's operator acknowledgement. Treat Claude's final report as a lead, not proof.

Complete the recorded `C-AUDIT-*` task before integration unless it was explicitly skipped. Return
`BLOCK | CAUTION | PASS` and inspect:

- state ownership and data flow;
- backend-contract and serialization usage;
- auth, tenant scope, permissions, and client-trust assumptions;
- loading, empty, error, retry, concurrency, and stale-data behavior;
- accessibility semantics and keyboard behavior;
- rendering cost, request count, bundle impact, and test sensitivity.

This is Codex's independent logic and integration audit of Claude-authored frontend code. Do not
substitute Codex's visual taste for Claude's design review, and never approve a manual page-audit
entry. If the audit is skipped, record who authorized it and why. If capacity or execution prevents
the audit, mark it `INCONCLUSIVE`, keep the task open, and leave an exact resume prompt.

Before claiming the integrated work is fixed, complete, passing, or ready:

1. Name the command or observation that proves that exact claim.
2. Run it fresh against the current tree.
3. Read its relevant output and exit status completely.
4. Compare the evidence with the claim and report any mismatch.
5. Only then make the claim and cite the proving check.

Run the targeted backend and frontend checks together. If the repository has a visual-audit rule, enforce it for every frontend change. Never approve visual-audit entries on the user's behalf.

Do not close a `UI-*` task until the intended UI surface consumes the API fields and the backlog
contains evidence for desktop/mobile parity, skeleton parity, focused tests, web typecheck,
design-system checks, page audit/demotions, and any required operator visual check. Record a
non-applicable item explicitly. A component file, passing typecheck, or partial runner output is not
surface completion.

If a frontend defect remains, add it to Claude's backlog queue before creating a narrow follow-up
prompt. If a confirmed backend finding requires a change, add it to the Codex return queue. Codex
implements and verifies it directly, or Claude invokes `codex-implementation` and then reviews the
result. Update the contract checkpoint before Claude resumes dependent frontend work.

Stop after two failed delegation attempts with the same failure mode. Record the blocker, preserved
queue, next owner, and exact resume prompt instead of looping.

## 6. Run decisive integration review

When every Codex and Claude implementation/audit queue is closed, set
`READY_FOR_INTEGRATION_REVIEW`, not `COMPLETE`. Invoke the project-local `integration-review` skill
over the fixed base and complete tree. The root must inspect the complete backlog, final diff,
untracked paths, and acceptance matrix, including contract consumption, flag-off behavior,
indexed/fallback boundaries, migration/seed parity, responsive browser outcomes, and remaining
operator gates.

Record the artifact path and run:

```bash
node .agents/skills/integration-review/scripts/check-integration-review-readiness.mjs check \
  --artifact plans/agent-reviews/<task-slug>.json
```

Any missing, `UNSATISFIED`, or `UNCERTAIN` row, open task, inconclusive audit, stale tree, or
unadjudicated finding blocks readiness. Deterministic checks, AI integration review, and operator
visual/merge approval remain separate. Capacity or execution failure is `INCONCLUSIVE_REVIEW` and
leaves an exact resume prompt.

## 7. Report the result

State:

- what Codex implemented and verified on the backend;
- what Claude implemented on the frontend;
- Claude's backend review verdict and Codex's adjudication;
- Codex's frontend logic-audit verdict, findings, adjudication, or explicit skip/inconclusive state;
- whether ownership boundaries were preserved;
- the exact checks run and outcomes;
- remaining risks, baseline failures, or visual review still requiring a human;
- durable backlog path, status, next owner, and open queue ids;
- decisive review artifact/state, every blocking matrix row, and operator gates;
- commit/push/merge status.

Do not say the integrated task is complete. Agents may report `READY_FOR_OPERATOR` only after the
readiness validator passes; only the operator may accept it as `ACCEPTANCE_COMPLETE`.
