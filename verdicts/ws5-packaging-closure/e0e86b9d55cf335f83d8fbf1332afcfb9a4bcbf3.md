# WS5 Packaging-Closure Round-3 Audit Verdict

- **Verdict:** `CHANGES_REQUIRED`
- **Slice:** `ws5-packaging-closure`
- **Requested gate:** `charter-section-7-runtime-packaging`
- **CivicCast repository:** `https://github.com/scottconverse/civiccast`
- **Audited SHA:** `e0e86b9d55cf335f83d8fbf1332afcfb9a4bcbf3`
- **Merge base:** `ec86aab6ffe2a0071dbccdc20a4e14c4fe65b7c5`
- **Requested branch:** `claude/ws5-packaging-closure`
- **Live remote branch during audit:** `7502a00517be1548da37593a803b520c1a90a2c7`; this verdict does not inspect or apply to that descendant
- **PR / issue relay:** none supplied
- **Codex thread ID:** `019f91d0-4951-7d71-ae23-44cf8f5d577c`
- **Audit date:** 2026-07-23 (America/Denver)
- **Auditor environment:** Windows NT 10.0.26200.0 x64; PowerShell 5.1.26100.8875; CPython 3.12.13; Git 2.54.0.windows.1; `uv` 0.11.15
- **Execution posture:** `sandbox=danger-full-access`; `approval_policy=never`
- **Detached worktree:** `C:\Users\scott\AppData\Local\Temp\claude\C--Users-scott-Desktop-CODE\7e9ecd03-105a-45f6-8bfd-dae79490bed4\scratchpad\audit-mount-r3`
- **Worktree state:** detached and clean before and after verification
- **Auditor artifacts:** `C:\Users\scott\AppData\Local\Temp\claude\C--Users-scott-Desktop-CODE\7e9ecd03-105a-45f6-8bfd-dae79490bed4\scratchpad\audit-r3-artifacts`

## Scope and protocol

This audit read the repo-local `CLAUDE.md` and
`docs/process/CIVICCAST_AUDIT_PROTOCOL.md`; the owner-controlled charter,
audit gate, audit protocol, testing-policy decision, and both prior canonical
verdicts; the complete round-3 request; the authoritative packaging spec; every
committed evidence file; the complete `76c07909..e0e86b9d` fix diff; and the
final source/test state.

Round 3 was judged against the design standard requested by Scott: a claimed
closure had to remove the bug class, not merely make the prior input pass.
The coder's evidence was treated as input only. Fresh trees and adversarial
counterexamples were produced from this detached checkout.

## Severity rollup

- Blocker: 1
- Critical: 0
- Major: 2
- Minor: 0
- Nit: 0

## Round-2 closure disposition

| Round-2 finding | Round-3 disposition |
| --- | --- |
| `CC-WS5-PKG-001` dynamic trace | **Open.** Broad temp/import-path roots and substring declarations were removed, but the new handle sampler has an undisclosed fixed scan ceiling and misses real native file handles above it. The full-D6 scope half remains an owner item, not a coder-evasion finding. |
| `CC-WS5-PKG-002` authorized distributions | **Closed.** Canonical GPL variants and unexpected staged/runtime identities are refused at both boundaries. |
| `CC-WS5-PKG-003` API-set acceptance | **Closed for this gate.** The exact 17-contract inventory matches the current 105-PE tree, is deny-by-default and host-independent, and the prior planted-DLL attack no longer changes acceptance. The live helper is corroboration only and resisted the prior spoof. A live Windows 10 1809 confirmation remains the accurately disclosed owner item. |
| `CC-WS5-PKG-004` license texts | **Open.** Existing hashed entries and fontconfig's cumulative text are materially improved, but the enforcement design still ships unregistered/unpinned text and explicitly accepts tampering of the Microsoft pointer. |
| `CC-WS5-PKG-006` exact-SHA evidence | **Open.** The script is hard-wired to another checkout, can complete after failed producers, and does not fail when determinism differs. The cleanroom log contains no SHA or trust-artifact hashes, while the claimed comparison artifacts are not committed. |
| `CC-WS5-PKG-009` trust siblings | **Closed.** Missing/tampered `SHA256SUMS` and `LICENSE-BOM.md` now fail distinctly. |
| `CC-WS5-PKG-010` BOM summary | **Closed.** The real BOM lists every distinct license per distribution deterministically, and the heterogeneous tests cover the prior defect shape. |

## Findings

### CC-WS5-PKG-001 remains open - Blocker - The native-open trace misses real handles above a fixed, undisclosed scan ceiling

- **Files:** `scripts/verify_native_runtime_closure.py:846-943`,
  `:1188-1240`, `:1498-1603`;
  `tests/native/test_closure_verifier.py:583-668`
- **Evidence:** `_OpenHandleSampler._own_open_file_paths()` does not enumerate
  the process handle table. It probes only numeric handle values `4..16380`
  (`_MAX_HANDLE_SLOTS = 4096`). The comment assumes this “covers far more than
  any run here opens,” but that is an input-specific assumption, not a design
  invariant. The pass detail discloses sampling, child-process, and unload
  blind spots, but not the numeric ceiling.
- **Auditor falsification:** the auditor opened 5,000 ordinary files first,
  then opened a real outside-tree probe file. Windows assigned the target
  handle value `41028`. The exact production enumerator printed:

  ```text
  MAX_SCANNED_HANDLE=16380
  TARGET_HANDLE=41028
  TARGET_ABOVE_SCAN=True
  TARGET_SEEN=False
  TOTAL_ENUMERATED_PATHS=1936
  ```

  This is native handle state that existed for the duration of the scan, not a
  between-polls race. It was invisible solely because the implementation never
  looked at that handle value. The 726-test suite remained green because its
  sampler test opens one low-valued handle in a quiet process.
- **Additional classification risk:** loads under `%SystemRoot%` that are absent
  from `OS_DEPENDENCY_INVENTORY` are still permitted with a warning. The evidence
  run listed 86 such loads and asserted they are not product dependencies without
  proving that property. This remains weaker than the round-2 required reviewed
  inventory, though the concrete ceiling falsification is sufficient by itself.
- **Consequence:** native code can hold an outside-tree file open throughout the
  D6 run and still receive `dynamic_trace PASS`. Handle churn, a library that
  allocates many handles, or a high-valued inherited/current handle is enough;
  the false negative is not limited to a 5 ms sampling race.
- **Gate effect:** blocks D2(d), AC2, AC4, and AC5 confidence for
  `charter-section-7-runtime-packaging`.
- **Required change:** enumerate the current process's actual handle values
  without a fixed numeric ceiling, or replace this leg with a trace that observes
  native opens directly. Add a real negative control that forces the target file
  above the old ceiling and proves the production verifier goes red. Treat
  unreviewed OS/driver loads according to an explicit owner-approved policy or
  reviewed inventory rather than asserting by location that they cannot be
  product dependencies.

### CC-WS5-PKG-004 remains open - Major - License-text integrity is not enforced as a closed, pinned set

- **Files:** `civiccast/native/license_texts/__init__.py:64-87`,
  `:102-252`, `:255-266`, `:284-333`;
  `scripts/build_native_runtime_closure.py:993-1071`;
  `tests/native/test_closure_builder.py:703-783`
- **Evidence:** `verify_bundled_license_texts()` iterates only
  `LICENSE_TEXT_SOURCES`. It never rejects a `.txt` present in the directory but
  absent from that ledger. `available_license_texts()` deliberately returns every
  directory entry, and `write_license_texts()` trusts that result after the
  incomplete verification.
- **Auditor falsification:** a copied text directory was given
  `LicenseRef-Auditor-Unpinned.txt`, with no source entry and no expected hash.
  The production verifier and builder functions printed:

  ```text
  VERIFY_WITH_UNREGISTERED_TEXT=PASS
  UNREGISTERED_IN_LEDGER=False
  UNREGISTERED_AVAILABLE=True
  BUILD_COPY_UNPINNED=PASS
  COPIED=True
  ```

  This breaks the design property, not one existing hash: a future classifier
  term plus an added text can ship without immutable provenance.
- **Second falsification:** `LicenseRef-Microsoft-VCRedist` records
  `sha256=""`, and the verifier skips every empty hash. Replacing the complete
  pointer contents with `AUDITOR TAMPER` printed:

  ```text
  VERIFY_WITH_TAMPERED_MICROSOFT_POINTER=PASS
  RECORDED_SHA=''
  ```

  A locally authored pointer may lack an upstream hash, but it still needs an
  expected content hash if its integrity is claimed.
- **Fontconfig judgment:** the substantive cumulative-notice correction is
  sound. The auditor checked out official fontconfig tag `2.16.1` at
  `fdfc3445d1cc9c1c7e587fb2a1287871de16faf9`; normalized upstream `COPYING`
  and bundled `LicenseRef-Fontconfig-2.16.1.txt` were byte-identical with
  SHA-256 `51a51aa9823704fd90bccc616cdd17ebabb5b2b3e9cbde886ca02c7002288067`.
  The source tree confirms the named CaseFolding, fcatomic/fcmutex, fcfoundry,
  fcmd5, and ftglue inputs. The finding is enforcement completeness, not a
  renewed charge that fontconfig's notices are missing.
- **Consequence:** a build can produce internally consistent manifest/BOM hashes
  over legally operative or explanatory text that never matched a reviewed,
  immutable source or expected local content.
- **Gate effect:** blocks D3/AC7 license-text provenance completeness.
- **Required change:** make the available `.txt` key set equal the source-ledger
  key set (with an explicit, tested exception policy if needed), require a
  non-empty expected hash for every shipped file including locally authored
  pointers, and add negative controls for both an unregistered text and a
  tampered pointer.

### CC-WS5-PKG-006 remains open - Major - The exact-SHA and cleanroom gate can report completion without proving its claimed source/result

- **Files:** `.agent-runs/native-windows/ws5-packaging-closure/evidence/exact-sha-gate.sh:4-99`;
  `evidence/exact-sha-gate.log:1-66`;
  `evidence/closure-cleanroom.wsb:1-18`;
  `evidence/cleanroom-build.log:1-54`;
  `evidence/EXACT-SHA-EVIDENCE.md:21-27`, `:98-105`, `:133-165`;
  `.agent-runs/native-windows/ws5-packaging-closure/audit-request.yaml:42-53`,
  `:93-98`, `:212-222`, `:250-263`
- **Evidence - wrong checkout:** the script hard-codes
  `REPO=C:/Users/scott/Desktop/CODE/cc-pkg` and derives `SHA` there, regardless
  of the checkout containing the script. During this audit that path was at
  `7502a00517be1548da37593a803b520c1a90a2c7` with two modified scripts, while
  the audited detached worktree was clean at `e0e86b9d...`. Running the
  committed “exact-SHA” script from the audited worktree would therefore audit
  a different, dirty source.
- **Evidence - fail-open shell:** the script uses only `set -u`, not `set -e`
  or `pipefail`. Ruff, mypy, pytest, builds, and D6 are piped through
  `tail`/`grep`; producer exit codes are discarded. Its AC1 Python prints
  `DIFFERS` but never exits nonzero. A shell control with an exit-42 producer
  followed by `tail` continued and returned script exit 0:

  ```text
  CONTINUED_AFTER_EXIT_42
  PIPELINE_SCRIPT_EXIT=0
  ```

  The committed gate log demonstrates the consequence: `ruff format --check`
  reports 14 files would be reformatted, yet the script continues through
  `gate run complete`.
- **Evidence - incomplete “one script” claim:** the script does not execute the
  named GPL, missing-plugin, byte-flip, orphan, poisoned-environment, license,
  or cleanroom controls even though the request says all gate artifacts are
  regenerated by one script.
- **Evidence - cleanroom provenance:** `closure-cleanroom.wsb` maps the mutable
  path `...\scratchpad\exact-sha-mount`; the current path is still at
  `5535687c...`. `cleanroom-build.log` records OS/tool versions and counts, but
  no source SHA, dirty state, `SHA256SUMS` hash, manifest hash, BOM hash, or host
  comparison. The copied cleanroom trust artifacts and comparison output are
  not committed. `EXACT-SHA-EVIDENCE.md` asserts the hashes match, but the
  supposed underlying log does not contain those observations.
- **Evidence-package drift:** the round-3 request still lists deleted
  `build-success.log` and `d6-verify-4of5.log`, still states the old
  `65d02414...` hash in `known_gaps`, labels its notes “ROUND 2,” and says
  `head_sha is filled` although the header correctly explains why it is not.
- **Consequence:** the gate can produce a completion banner after failed checks,
  can audit a different checkout than the caller intended, and cannot
  independently substantiate the cross-environment hash comparison. This is
  the same design class as round 2's unbound/stale evidence, not merely another
  stale number.
- **Gate effect:** blocks exact-SHA evidence acceptance and the claimed class-6
  cross-environment determinism proof.
- **Required change:** make the gate operate on its containing checkout or an
  explicit SHA/repo argument and refuse dirty/mismatched source; enable
  fail-fast plus pipeline failure propagation; make every gate condition,
  including `DIFFERS`, return nonzero; execute or explicitly enumerate every
  omitted control; record source SHA and hashes from inside the pristine guest;
  preserve the guest trust artifacts and verbatim host comparison; and reconcile
  the request/evidence index to files and hashes that exist at the audited SHA.

## Owner-decision disposition: D6 scope

The `owner_decision_pending` treatment is accepted. The missing `SWAPS=2`
engine run, D4 probe matrix, packaged PostgreSQL `initdb/start/SELECT 1`, NATS
JetStream acknowledgement, and control-plane import smoke remain short of the
checked-in D6 wording. The coder did not silently narrow that wording in Round
3 and explicitly escalated the choice to Scott. This verdict does not relabel
that open owner decision as coder evasion.

The owner item does not excuse `CC-WS5-PKG-001`: the high-handle false negative
is inside the trace mechanism the coder did implement and can be corrected
without deciding the broader D6 scope.

## Proof that passed

- Checkout binding: `git rev-parse HEAD` ->
  `e0e86b9d55cf335f83d8fbf1332afcfb9a4bcbf3`; detached, clean before and
  after. Merge base matched `ec86aab6...`.
- `python -m pytest tests/native -q` -> **726 passed in 18.07s**, exit 0.
- Scoped Ruff -> **All checks passed**, exit 0.
- Scoped mypy -> **Success: no issues found in 24 source files**, exit 0.
- `ruff format --check` -> **14 files would be reformatted**, exit 1, matching
  the disclosed out-of-slice list.
- Two fresh developer-machine builds -> 220 manifest files, 75,097,266 bytes
  each; 223 total files including three trust artifacts.
- Both fresh trees were byte-identical:
  tree SHA-256 `2aa71276d974342355bcc7110cc96ee6223a4ded71eb36d20faed3ca46815819`.
- Both fresh trees produced matching:
  - `SHA256SUMS` `dab7bf0360bb96638a7ebf5a750ac069dbeaf0dfd2a0810623dd7908074aa80c`
  - `runtime-manifest.json` `99143f7ff8039effebbb8f0c5c86a1257dbfb26b4aeb3505c7ab3191754a9eb8`
  - `LICENSE-BOM.md` `8f235f95d99a95c78ea07e0c9ffaf76527d6e6c947e618b5b9d222aa31635b92`
- Fresh verifier -> **6 PASS, 0 FAIL, 0 SKIPPED**, exit 0; the later sampler
  falsification demonstrates why that pass is insufficient for D2(d).
- Missing `SHA256SUMS` -> **5 PASS, 1 FAIL**, exit 1.
- Tampered `LICENSE-BOM.md` -> **5 PASS, 1 FAIL**, exit 1.
- Added orphan -> distinct `ORPHAN`, exit 1.
- One-byte `z-1.dll` mutation -> distinct `HASH MISMATCH`, exit 1.
- Deleted `gstmediafoundation.dll` -> manifest `MISSING` plus genuine
  `mfh264enc`/`mfh265enc` factory misses, exit 1.
- Poisoned PATH, plugin paths, registry, GI/GIO/Python paths, and same-name
  decoy DLLs -> **6 PASS**, with plugin origins inside the tree.
- Canonical GPL spelling and unexpected distribution identity -> refused at
  both staged-input and plugin-origin boundaries.
- Empty trace -> `FAIL`; an existing undeclared WindowsApps package path ->
  `FAIL`.
- API inventory -> 17 derived contracts exactly equal 17 checked-in contracts
  across 105 PE files. Fabricated API/CPython names refused; real API set and
  `python312.dll` accepted in their distinct categories.
- Planted API-set-named copy of `z-1.dll` -> corroboration remained `False`;
  real `api-ms-win-crt-heap-l1-1-0.dll` -> `True`.
- FFmpeg shipping binaries -> avutil/avcodec/avformat/avfilter all reported
  `LGPL version 2.1 or later`; nonfree/version3 disabled; no GPL/nonfree marker.
- Real `LICENSE-BOM.md` summary listed all distinct licenses for
  `gstreamer_libs` and `gstreamer_plugins`.

## Skipped, unavailable, and confidence boundaries

- The auditor did not launch a fresh Windows Sandbox. The committed WSB maps a
  stale mutable mount and cannot run against this detached SHA without
  preparation that changes the claimed input. The existing class-6 claim was
  therefore audited as evidence and remains unsupported for this SHA.
- No Windows 10 1809 target execution was available. API-set acceptance is
  host-independent by design, and the floor review remains documentation-based.
- No kernel ETW/Procmon/Detours native file trace was run. The in-process
  sampler was directly falsified above.
- No session-0 service, physical hardware/live peer, or soak proof was inferred.
- Licensing checks are engineering/provenance checks, not legal advice.
- The live coder branch advanced beyond the detached SHA; no descendant source
  was read into this verdict.

## Source-control actions

- No CivicCast implementation, evidence, branch, tag, release, or PR was
  modified.
- Auditor-built trees, mutations, upstream reference checkout, and probes were
  kept outside the CivicCast worktree.
- This verdict was added only to `civiccast-audit-control`.

## Final rationale

`CHANGES_REQUIRED` applies only to
`e0e86b9d55cf335f83d8fbf1332afcfb9a4bcbf3`.

Round 3 closes material designs: distribution authorization fails closed,
API-set packaging acceptance is exact and host-independent, trust siblings are
verified, fontconfig's cumulative upstream notice is present, and the BOM
summary reflects heterogeneous distributions.

The requested gate still cannot advance. The only native-open mechanism can
miss a file that remains open throughout the scan; the license pin is not a
closed enforced set; and the exact-SHA/cleanroom gate can report completion
after failed commands while auditing another checkout and preserving no
independent guest-hash comparison.

Scott Converse remains the sole owner-decision, merge, beta, tag, release, and
cutover authority.
