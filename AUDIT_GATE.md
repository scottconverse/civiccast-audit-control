# CivicCast Native-Windows Audit Gate

This document defines the independent engineering-review standard for the
native-Windows program. Review findings inform Scott's decisions but do not
create a separate repository-record gate.

## Gate rule

A release-candidate review should do all of the following:

1. The coder submits an audit request naming one exact CivicCast commit SHA, slice ID, charter gate, claims, evidence paths, exact commands, negative controls, known gaps, and requested execution posture.
2. The auditor checks out that SHA in a separate detached worktree and records the resolved repository, SHA, dirty state, sandbox, and approval policy.
3. The auditor reads the complete scoped diff and final state, re-runs the named falsifications and material positive proofs, and distinguishes static, worktree-runtime, service-session, hardware, and clean-machine confidence.
4. The auditor reports findings, evidence, skipped checks, and known gaps to
   Scott. No canonical path, special repository record, exact-SHA verdict token,
   or per-slice review is required.
5. Scott remains the sole authority for merges, tags, publication, releases,
   and shipment.

Activity milestones in `AUDIT_PROTOCOL.md` are operational telemetry, not an
advancement condition. Timing drift or relay failure does not abort, downgrade,
or invalidate a review; the auditor records the failure in the report and
continues.

## Verdicts

Allowed verdicts:

- `PASS`: no material finding remains in the reviewed scope.
- `CHANGES_REQUIRED`: one or more material defects or proof gaps should be corrected.
- `BLOCKED`: the reviewer cannot complete material verification because a named external dependency or owner decision is unavailable.

A report identifies the build or source state reviewed. Material source changes
should be re-reviewed where they affect prior findings; bookkeeping-only changes
do not automatically invalidate the engineering work.

## Proof boundaries

- A clean detached worktree proves source isolation, not a clean machine.
- A developer box, restored VM snapshot, container, or preprovisioned runner is not a pristine Windows installation.
- Element presence is not device operation; a successful short run is not a soak; a user-session run is not session-0 proof.
- Signing or attestation proves provenance and integrity, not that a manual observation was truthful.
- Skipped, unavailable, or unexecuted checks must be disclosed and assessed on
  their actual release risk.

## Authority and trust boundary

Security-sensitive findings use the private embargo lane in `AUDIT_PROTOCOL.md`.
No public finding detail is committed until Scott authorizes disclosure.

This public repository is a process and history boundary, not a credential boundary. Claude, Codex, and Scott may operate through the same GitHub credential or PAT; GitHub committer identity therefore does not authenticate which agent produced a request or verdict. Trust comes from exact-SHA binding, Codex thread IDs, rerunnable evidence, review history, and Scott's merge/tag/cutover authority.

Coder/auditor disagreements go to Scott Converse, the owner and tie-breaker. The transport and shared PAT grant no release authority.

See `AUDIT_PROTOCOL.md` for request, execution, security, and record formats.
