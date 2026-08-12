# CivicCast Native-Windows Audit Protocol

## 1. Purpose and authority

This repository records native-Windows program history. `CHARTER.md` defines
scope; `AUDIT_GATE.md` defines independent engineering review; this document
defines the coder-to-reviewer handoff and report content.

Roles:

- Claude is the coder.
- Codex may act as an independent reviewer.
- Scott Converse is owner and tie-breaker, and the only authority for CivicCast
  `main`, tags, publication, releases, and shipment decisions.

Neither agent certifies its own work. CivicCast repo instructions may summarize these rules but cannot redefine them.

## 2. Trust model

The MCP channel and the shared GitHub PAT do not authenticate Claude versus Codex. A review is credible when its reviewed source/build identity, execution posture, evidence, and rerunnable results agree; repository location does not create authority.

History is inspectable but not protected from every actor on this machine. Unexpected edits to this repo are themselves governance drift and must be recorded in `drift-catalog/` and resolved by Scott.

### Native-Windows integration and release boundary

Effective with the Bootstrap Phase 0 pass at CivicCast SHA
`44463a197f326b7e607c31c56f28047ff1b00fb0`:

- CivicCast `main`, tags, publication, releases, and shipment remain
  owner-controlled.
- Native-Windows work integrates through owner-approved branches and PRs.
  Independent review is an engineering input, not a merge authorization token.
- CivicCast PR #283 stays open and held as the eventual `main`-landing vehicle;
  only a future explicit instruction from Scott can authorize that landing.
- Audit-control `main` remains a historical review ledger.
- The WS1 release-truth checker is a read-only external observer of CivicCast
  releases. It may open drift-alarm issues, but it has no authority over the WSL
  release line. In particular, rc15 ships only on Scott's and the rc-line coder's
  authority.

## 3. Audit request contract

The coder request must contain:

- `slice`
- source repository and branch
- `base_sha` and exact `head_sha`
- requested charter gate
- enumerated claims and acceptance criteria
- repo-relative evidence paths
- exact commands already run and their results
- reproducible negative controls and expected-red conditions
- known gaps
- requested `sandbox` and `approval_policy`
- requested worktree posture
- PR or issue URL used as the public activity relay

Ambient settings are not evidence. The reviewer records the actual per-call sandbox and approval policy in the report. If the requested posture cannot execute a material proof, the reviewer changes it only within owner-authorized scope and records the change, or returns `BLOCKED`.

## 4. Checkout and scope binding

Before reading conclusions or executing tests, the auditor:

1. Resolves the live PR/repository identity and confirms `head_sha` still names the requested commit.
2. Creates a separate detached worktree at that SHA.
3. Records repository URL, full SHA, merge base, branch/PR metadata, and `git status --short`.
4. Stops if the supplied SHA differs from the live request or if the worktree cannot be isolated.

The coder's working tree is never the audit environment. Worktree proof must not be reported as clean-machine proof.

## 5. Evidence execution

The auditor performs all applicable checks:

- Read the complete scoped diff and the final cross-file state.
- Trace changed contracts through callers, tests, docs, and runtime entry points.
- Re-run every named negative control and material positive proof that is safe and available.
- Verify that tests can fail for the condition they claim to detect.
- Validate evidence schemas, source SHAs, commands, tool versions, exit codes, timestamps, hashes, and provenance.
- Reconcile README, changelog, PR body, release state, and public surfaces when they are in scope.
- State skipped or unavailable checks and the exact confidence boundary they create.

The coder's passing output is an input to the audit, not the auditor's result.

### Audit activity visibility

The MCP auditor runs in a separate headless conversation and cannot write directly
into Scott's already-open Codex Desktop task. Silence in that task must therefore
never be used as an audit status signal. The auditor emits explicit milestones to
the request's public PR or issue, and a Codex Desktop thread heartbeat relays those
events into Scott's task.

Required milestones:

1. Post `AUDIT_STARTED` immediately after binding the detached worktree. Include
   slice, full source SHA, Codex thread ID, actual sandbox/approval posture, and
   the first proof phase.
2. Update one activity comment at every phase transition. Use the phases
   `CHECKOUT_BOUND`, `STATIC_REVIEW`, `FALSIFICATIONS`, `RUNTIME_PROOF`, and
   `VERDICT_WRITING` as applicable. State the last completed check and the next
   check.
3. Before any command expected to run longer than approximately two minutes,
   announce the command and expected duration. Update the activity comment
   immediately after the command returns with its observed outcome.
4. Post `AUDIT_FINISHED` with the result, reviewed source/build identity, material
   findings, skipped checks, and known gaps.

Milestones are operational telemetry, not results and not authority. Keep one
updatable activity comment per audit thread to avoid PR noise. Between actions,
60 seconds is a best-effort visibility target, not a conformance bound; the model
cannot emit while a single command or tool call is still running. A heartbeat must
not speculate about results. Under the security-embargo lane, publish only the
phase and `OWNER_CONTACT_REQUIRED`; never expose finding details.

If the PR/issue relay is unavailable, rate-limited, or rejects an update, the
auditor records `relay unavailable from phase <phase>` in the report
and continues the audit. Relay failure does not abort, block, downgrade, or
invalidate the review or result. When practical after recovery, update the same
activity comment with a concise summary of the missed phase transitions.

## 6. Confidence classes

Every runtime claim is labeled at the strongest layer actually executed:

1. Static/source inspection
2. Unit or integration test in the detached worktree
3. Developer-machine runtime
4. Session-0 Windows Service
5. Physical hardware or live-peer execution
6. Independently pristine Windows machine
7. Duration/soak proof

Higher classes do not arise by inference. In particular, VM reset, container isolation, and clean Git state do not establish class 6.

## 7. Review report

Reports may be delivered directly to Scott, attached to a PR, or committed for
historical value. No exact path or separate repository record is required.

Each report records:

- result: `PASS`, `CHANGES_REQUIRED`, or `BLOCKED`
- CivicCast repository URL and full audited SHA
- merge base and PR number, when applicable
- slice and charter gate
- reviewer identity or thread reference when available
- audit date and auditor execution environment
- actual sandbox and approval policy
- detached-worktree path and dirty state
- claims checked
- commands and negative controls re-run, with results
- findings by severity and file/line
- confidence classes achieved
- known gaps and skipped checks
- final rationale

The report does not authorize a merge or release and is not consumed by a
completion hook. Scott decides whether findings are fixed, accepted for beta,
or deferred.

## 8. CivicCast-side review references

CivicCast may link a review report for traceability, but no pointer, filename,
token, network lookup, or audit-control commit is a completion condition.

## 9. Security-embargo lane

Do not put exploitable details, credentials, private host data, or an unpatched vulnerability recipe in this public repository or a public PR.

When such a finding appears:

1. Stop public detail publication.
2. Notify Scott through the approved private channel with the exact SHA and a minimal description.
3. Store detailed evidence only in the private location Scott designates.
4. Do not commit a public finding or report while the embargo is active.
5. After remediation and owner approval, review the corrected build. Publish only the historical disclosure detail Scott authorizes.

Security embargo does not mean pass.

## 10. Findings and disagreement

Findings identify severity, exact file/line or runtime surface, evidence, consequence, and the smallest acceptance criterion that closes them. The auditor does not implement fixes in the audited branch.

If coder and reviewer disagree, both positions and evidence are preserved and Scott decides.

## 11. Drift catalog

The drift catalog tracks mismatches among PR status, release state, review reports, and these governance files. A catalog entry names the observed state, expected state, detection command, owner, disposition, and closing evidence. Empty means no drift has been recorded, not that a checker has proved no drift exists.

## 12. Bootstrap genesis

The initial audit-control commit and CivicCast PR #283 used manual cross-review:

- Codex seeds this repo and reviews PR #283.
- Claude reviews the seed commit.
- Scott approves both halves.
- Scott approves owner-controlled actions.

Historical Bootstrap Phase 0 review records remain available under `verdicts/`;
they are not current authorization tokens.
