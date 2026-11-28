# Testing

**Status**: Authoritative source
**Supersedes**: N/A
**Owning phase**: [Python discipline and gate integrity](../../DEVELOPMENT_PLAN/phase-1-python-discipline-and-gate-integrity.md)

> **Purpose**: Define how tests meet the plan standards' admissibility, kill and adequacy clauses: evidence classes, environment models, non-disruption, isolation, observers, oracles, mutants and native controls.

Whether a test is admissible closure evidence is
[T.E](../../DEVELOPMENT_PLAN/development_plan_standards.md#te-unspoofable-test), what counts as a kill is
[T.K](../../DEVELOPMENT_PLAN/development_plan_standards.md#tk-kill) and when a phase's tests and mutants are adequate
is [T.M](../../DEVELOPMENT_PLAN/development_plan_standards.md#tm-adequacy); this page states how tests meet them. The
[quality gate](quality_gate.md) executes them through one no-argument command, and the plan owns closure and
migration status. No commit, human attestation, answered dialog, manual fixture capture or clean worktree
substitutes for execution. Preparation and optional fixture capture remain outside ordinary check execution.

Behaviour is proven by running agentctl's unchanged production code against conformant environment models, so the
same suite runs identically on Linux, macOS and Windows, and every test disturbs nothing that its run did not
create (D-170, D-172). Native evidence comes only from production native interpreters acting on run-owned
resources, namely helper processes (registered stand-ins among them), private multiplexer servers and the Windows
harness provisioning, on each host family's own run (D-183).

## Evidence Classes

| Class | Evidence produced | Limit |
|---|---|---|
| `value` | Independent expected values compared with a pure subject, or with the subject's production code running against a conformant environment model through a declared effect interpreter | Does not establish behavior outside its supported domain, or agreement between a model and the real tool beyond its conformance rows ([T.C](../../DEVELOPMENT_PLAN/development_plan_standards.md#tc-ceiling) C8) |
| `real` | The subject's production code through production native interpreters, with no environment model bound to them, on run-owned real resources of the named host: its own helper processes, registered stand-in executables among them, private multiplexer servers and the Windows harness provisioning | Does not establish another release, host or backend |
| `observer` | An independent receiver/process/filesystem witness that the case registers, or the record that a registered stand-in such as the fake agent keeps of what it received, when the case reads it as an observation, records actual operations and their absence beside a live positive control, through production native interpreters on run-owned resources, read-only prepared state or the `linux-live` half | Does not establish an unobserved native behavior |
| `owed` | Native confirmation that a lower phase cannot observe, assigned to a later phase whose lane includes that family or half ([T.X](../../DEVELOPMENT_PLAN/development_plan_standards.md#tx-terms)), discharged only when the `real` or `observer` citations of its source row pass natively on the owed half (D-159); a host-declared kill target records `owed:<family>` on another family's run ([T.K](../../DEVELOPMENT_PLAN/development_plan_standards.md#tk-kill) K6) | Is not a passing test or a replacement for native execution |

A case's class is derived from the class records that production native interpreters write of its subject's own
effects during its call phase, from the witness records that its assertions read and from the imports of its binding
modules (its module, every `conftest.py` and plugin module that pytest loads for it and each dynamic import target,
or for a Haskell case the closed module that its `TestSource` path names), never declared by its author
([T.E](../../DEVELOPMENT_PLAN/development_plan_standards.md#te-unspoofable-test) E5, D-175, D-184): a model-backed
case, and every case whose binding modules import a registered model module other than a stand-in builder, is
`value` and never native; a spawn that a test or its harness performs itself writes no class record, so a
conformance case is `value` whatever it starts; `observer` needs an independent witness that the case registers and
whose record it asserts on, a stand-in's record counting only when the case reads it as an observation, or a
half-declared case on its qualifying run; `real` rests on the subject's own outcomes and interpreter records, any
stand-in record then being only a containment record; the gate-wide vetoes and registries never make a case
`observer`; and a declared class, an evidence marker or a Haskell group name ending in `Real`, equals the derived
class on the runs where the case is evidence. A case of a test module declared to some families is evidence only on
their runs, and an available foreign-host detection branch can establish capability absence, but supplies
no native behavior receipt. All present tests run; an absent planned case is a planned
absence of the citing phase and never enters another phase
([T.F](../../DEVELOPMENT_PLAN/development_plan_standards.md#tf-shared-and-owned-failures), V3). A phase's verdict is
[T.V](../../DEVELOPMENT_PLAN/development_plan_standards.md#tv-verdict) over its own and prerequisite executions,
coverage and mutant outcomes, and it never requires a later phase to pass. Every self-verifying phase keeps at least
one `real` or `observer` citation that is evidence of each half of its lane (D-175, D-184).

Skipped, deselected, expected-failure, zero-assert, stale or subject-generated expectations establish no claim
(T.E E1 and E3; [T.S](../../DEVELOPMENT_PLAN/development_plan_standards.md#ts-defended-spoofs) S3 and S6).
Documented-only screens are not live captures. Passing exit status alone is insufficient when a traceback or
incomplete report could produce the same status convention. Limits:
[T.C](../../DEVELOPMENT_PLAN/development_plan_standards.md#tc-ceiling) C5 and C8.

## Environment Models

Effectful Haskell code reaches the OS only through records of operations at the raw OS boundary, `Effects m` for
processes, files, the clock and the console, passed as a declared parameter; each subsystem has one native and one
pure model interpreter, and the host family is a declared value outside the native interpreters (D-173,
[code standards](code_standards.md)). Python bootstrap and gate code receive models the same way, as declared
parameters.

An environment model is a pure, total and deterministic model of an external tool, OS facility or agent CLI, built
only by a registered model module: a module of its owner's model library, which is never linked into
`exe:agentctl-core`, or of `tests/models/` for Python (D-174). A stand-in executable that answers as a third-party
tool, such as the fake agent, is a model too for its answers, admitted and checked as one (T.E E4 and E7); started
through a production native interpreter it runs as a run-owned helper process and does not by itself make its node
model-backed, its record of what it received is observer evidence when the case reads it as an observation, and
otherwise a containment record
([§ L](../../DEVELOPMENT_PLAN/development_plan_standards.md#l-evidence-classes-and-what-cannot-count), D-183), and
its claim is bounded by T.C C8. External tools are program models in the modeled process table that
parse argv and produce output with their own code. A model imports only raw boundary types and never a renderer,
parser or codec of the subject, so a codec defect of the subject cannot co-vary with the model (S12).

- **Conformance.** A model's conformance cases are pytest nodes that take their expectations only from ratcheted
  oracle and transcript rows, which they load, or for a Haskell model stream as JSON to its owner's evaluator
  subject; no native suite case is a conformance case. Facts rows are their provenance, never expectations,
  and a test literal never anchors a model. A transcript row records what a real tool did on run-owned resources
  and is append-only; an oracle `amends` case is a governed record
  ([T.G](../../DEVELOPMENT_PLAN/development_plan_standards.md#tg-governed-changes), P0-40).
- **Native replay.** Where the real tool runs privately (tmux on Linux and macOS, the harness-provisioned psmux
  candidate on Windows), native replay twins re-check the transcript rows against it on its own family. The
  agent-CLI transcript rows are replayed against the installed agents only on the `linux-live` half.
- **Adequacy.** Each model has owner mutants of its refusals and answers that only its conformance cases kill, and
  its conformance cases execute all of its statements and branches (T.M M5). A model-backed kill counts only in a
  run in which that model is conformant (T.E E7), so a model that accepts everything kills fewer subject mutants
  and leaves its subject inadequate.
- **Extension.** An earlier model never changes for a later need: a later owner adds its own model modules,
  capability records and state through the world's extension slot and the tmux pane-program hook (D-177).
- **Generated cases.** Haskell cases use tasty with QuickCheck through the first-party `TestSource` property
  wrapper (D-176). A generated killer reads its seed, size and count from a ratcheted row, the baseline adds one
  run with a seed derived from the run nonce, and kills are judged under the row's seed (T.K K7, S14).

These clauses are judged at stage 2
([T.W](../../DEVELOPMENT_PLAN/development_plan_standards.md#tw-staged-enforcement)) by the model checkers of
[Python discipline and gate integrity](../../DEVELOPMENT_PLAN/phase-1-python-discipline-and-gate-integrity.md)
(R29.1).

## Non-Disruption

Every test, killer child and nested session touches only the closed list of
[§ Q](../../DEVELOPMENT_PLAN/development_plan_standards.md#q-containment-and-user-state-protection): run-owned
temporary roots; processes it starts and owns, inside a run-owned group or job with CPU, memory and duration bounds
and a `PATH` of run-owned shims; private tmux or psmux servers under run-owned names; read-only copies of
host-installed tools under private routing; read-only prepared state; and loopback networking. Outside live nodes on
the bound dedicated guest, it never touches the user's agent CLIs, credentials, settings or sessions, installers,
package managers, `sudo` or login, the registry, the OS clipboard, console control events outside a console the run
created, other VMs, or shared tool stores and index updates (D-172).

- The run's parent observes host facts once and seals them for every child; the host fixture starts no agent CLI
  or multiplexer, and agent probes run only on the bound dedicated guest (P0-34).
- The pytest leg, nested sessions and every killer child receive run-owned homes, the shim `PATH`, private
  multiplexer roots, `PSMUX_NO_WARM=1` and no agent credentials; live inputs reach only live nodes (P0-35).
- Every killer has a deadline that reaps its descendants (P0-36).
- Vetoes act on resolved spawn paths outside the allowed roots, on registry and clipboard calls and on signals to
  processes the run did not start; a vetoed effect fails its node (P0-38).
- Build parallelism stays within the resource plan so running VMs keep headroom, and native builds use a private
  cabal store and a prepared offline index.
- No setup, preparation, run or check restarts a host (D-171).

Until the non-disruptive gate environment and, on Windows, its job containment arm are in place, no pytest
session, mutant case, native suite or gate runs natively on the Windows host or the Mac; testing runs in the
dedicated guest ([AGENTS.md](../../AGENTS.md#the-gate), D-181).

## Isolation

Real tools receive private homes, XDG roots, registries, caches and unique run identities. The subject runs its
production code unchanged: there is no production test branch and no substituted subject. A test controls only
environment variables, the working directory and values passed through the subject's declared parameters, among
them an effect interpreter bound to a production native interpreter or a registered environment model;
`unittest.mock`, other mock frameworks and attribute substitution of first-party code stay banned
([T.E](../../DEVELOPMENT_PLAN/development_plan_standards.md#te-unspoofable-test) E4). E4 is judged at stage 2
([T.W](../../DEVELOPMENT_PLAN/development_plan_standards.md#tw-staged-enforcement)), and per-file caps freeze the
known substitutions, each a shape of the
[deletion ledger](../../DEVELOPMENT_PLAN/legacy_tracking_for_deletion.md).

- tmux uses a short, private socket directory, an empty owned configuration and no inherited mux routing.
  `kill-server` runs only on an owned `-S` socket, after the endpoint is verified inside a registered owned root.
- psmux receives a private home, an absolute private `PSMUX_DATA_DIR`, controlled configuration and
  `PSMUX_NO_WARM=1`. It never receives `kill-server`: a session ends by its exact target after its registry PID and
  creation identity are verified, a psmux whose teardown is not namespace-scoped is refused, and teardown never
  kills an executable image name. A real client runs only in a terminal the test created and attaches only to
  run-owned servers whose panes emit no OSC 52 or bell sequence.
- Native build roots carry a full descendant-path budget and run registration even outside the main temporary
  directory. Native children and file handles finish before scanning/removing their files. Missing build files
  during an undisciplined broad walk are not evidence of a live mux server.
- Windows fixture markers use strict finite reads with deterministic handle closure and generation/acknowledgment
  synchronization. A sleep or a lazy file handle cannot be the synchronization oracle. Sharing violations are
  diagnosed and fixed without suppressing the test or weakening the screen comparison. Console control events go
  only to a console the run created whose attached processes are all run-owned.
- Agent CLIs are modeled outside the live half: logged-out, argv and status controls run against the agent-CLI
  model, never the installed agents. Live acceptance runs on the `linux-live` half of the bound dedicated guest with
  logged-in agents ([T.X](../../DEVELOPMENT_PLAN/development_plan_standards.md#tx-terms)), launches only in the
  fixed state-owned folder with updating disabled, sends no input and answers no dialogs; each live node executes on
  every run and asserts the branch its sealed qualification requires (P0-37, D-179).
- Test bodies run no package manager, sudo, login or real installer; a copied installer such as ghcup answers only
  read-only queries such as its version check. Cold, partial and failing installations are proven against installer
  models, and agentctl's own Windows provisioning runs once per run in a gate leg of its owner, never per mutation
  (D-180).
- Code is never restructured only to change coverage measurement; a host-state guard stays only where real state
  on its family reaches it ([T.S](../../DEVELOPMENT_PLAN/development_plan_standards.md#ts-defended-spoofs) S11).
  Separating effects behind a declared interpreter is effect separation, not restructuring for coverage.

A Windows workstation supplies the Linux halves only through the dedicated Debian VirtualBox procedure in the
[validation runbook](../operations/validation_runbook.md). The live source bind mount is shared; Linux dependency
stores, sockets, homes and build output remain on dedicated guest storage. Windows and guest checks do not
write the shared checkout concurrently. Guest evidence stays Linux evidence
([T.E](../../DEVELOPMENT_PLAN/development_plan_standards.md#te-unspoofable-test) E6), and agent credentials reach
the guest only through the runbook's
[read-only shares or their 0600 copy fallback](../operations/validation_runbook.md#agent-credentials-in-the-vm).

## Observers and Nonces

Every run and owned child carries fresh identity. Receipts include canonical source scope, actual executable
path/hash, native process creation identity where relevant, and their positive observation controls. PID alone
is insufficient when reuse is possible. A timeout observes/re-polls the same process or handle before deciding
whether execution ended; absence of output or an old lock file is not a liveness oracle.

For subprocesses, independent witnesses inspect actual argv, working directory, environment selection,
exit status and surviving owned descendants. For terminal submission, the independent receiver records exact
bytes and count. A negative no-send control must demonstrate that the receiver was alive and capable of
receiving a safe positive submission. Clipboard and bell one-shots are observed through synthetic test clients,
never a real client or the OS clipboard.

## Oracles

Oracles are independently derived from the user requirements and verified external tool facts. Their exact
inputs, expectations, provenance and amendment relationships remain explicit. An expectation is a literal in the
test, a row of an oracle that the cited Gate Integrity row names and the test loads, or the answer, state or trace
of a conformant environment model, judged at stage 2
([T.E](../../DEVELOPMENT_PLAN/development_plan_standards.md#te-unspoofable-test) E3 and E7); no expectation is
computed by subject code. Gate configuration, source rules and native boundaries have two-sided controls. A
supported-input domain records its finite bounds, accepted/refused cases and assumptions rather than claiming all
annotated Python values are total.

The Python migration adds executable checks for structural narrowing, immutable owned values, single assignment,
closed construction, total pure kernels, explicit effects and honest decoder/native declarations. Native
type tests, mutation and broad object annotations are removed from migrated code rather than hidden behind
renamed helpers, reflection or a blanket shell classification. Existing local typed outcomes remain the
success/failure vocabulary. Tests, environment models and gate implementation are in the same migration census.

## Mutants

Every declared mutation has a source target, exact change, independent killer and named failure reason. What
counts as a kill, and the stage at which each kill condition applies, is
[T.K](../../DEVELOPMENT_PLAN/development_plan_standards.md#tk-kill); the ownership and adequacy of a phase's mutants
are [T.M](../../DEVELOPMENT_PLAN/development_plan_standards.md#tm-adequacy). Corpus cases retain complete result
records and restore scratch targets. Named killer execution inside the mutation harness is part of the registered
corpus, not an alternative phase-closing runner. The runner observes individual baseline and eligible mutation
outcomes, including failures from later named killers. The pytest observer writes their statuses to a separate run
artifact, which the parent retains with the report
(`tests/governance/test_gate_plugin.py::test_killer_outcomes_are_retained_from_real_execution`,
`tests/integration/test_runtime_boundaries.py::test_gate_reports_are_retained_outside_checkout`). The parent joins
that artifact to the captured corpus and pytest outcomes and checks its original bytes after follow-up commands and
finalizers. The parent checks a child-issued digest against both the live report and its retained copy.
Provisional phase observations retain individual failed killers under their declared mutant owner while
preserving the aggregate failure. A kill failure is owned by the mutant's owner
([T.F](../../DEVELOPMENT_PLAN/development_plan_standards.md#tf-shared-and-owned-failures)), and a failed baseline is
never a kill (T.K K2).

A Haskell killer names its suite, group and case, and is rerun through its `test_corpus` case rather than by
calling cabal directly. A model-backed kill counts only when the model is conformant in the same run. A disruptive
killer converts in place to a model-backed case under its node id where it still kills for its reason, and
otherwise stage-2 killer-addition and killer-relocation records move the obligation (D-178). The bounded live
mutants, at most five in all whatever their targets' owners, are declared wholly to the `linux-live` half and
killed only there, each kill one live agent session (D-179, D-185).

New discipline controls include accepting twins and mutations demonstrating that each banned spelling or
escape path changes the expected verdict. Existing oracle rows and committed mutations remain ratcheted
against unchanged HEAD: a protected row changes only through a
[T.G](../../DEVELOPMENT_PLAN/development_plan_standards.md#tg-governed-changes) record, and an amendment does not
erase the expectation it corrects. Rows added since the last user commit have current-run protection only
([T.C](../../DEVELOPMENT_PLAN/development_plan_standards.md#tc-ceiling) C2).

## Gate Legs and What Each Proves

Static tools measure the complete current file census and attribute diagnostics to stable owners. Type errors
in a shared prerequisite invalidate its consumers. Native builds prove the actual compiled input identity;
unit/value tests establish declared functions on independent examples, and model-backed cases establish the
subject's behavior against conformant models; real backend tests establish only their observed artifact and host.
Coverage and collection manifests are exact per declared subject, with no hidden legacy roots. Exactly the failures
that [T.F](../../DEVELOPMENT_PLAN/development_plan_standards.md#tf-shared-and-owned-failures) lists are shared and
fail every phase; every other failure is owned by its locus.

Haskell and C sources close by named-reason kills, model twins on every run of each family a source executes on,
and native accepting and refusing twins for the thin native layer on its own family
([T.X](../../DEVELOPMENT_PLAN/development_plan_standards.md#tx-terms), R20.2, D-143), while the coverage floor applies
to Python sources.

A deliberately broken later capability leaves an unrelated earlier phase verdict unchanged, while a stale nonce,
omitted execution or changed common prerequisite invalidates the corresponding consumer. These are required gate
controls, not assumptions inferred from a readable report; the spoof matrix and live-plan independence controls of
`tests/governance/test_phase_verdicts.py` are deliverables of
[Governance and phase evidence](../../DEVELOPMENT_PLAN/phase-0-governance-and-phase-evidence.md).

## Unsupported Paths

A half that no verified run has supplied prints `absent`, so the phases that require it are at best
`awaiting:<half>` ([T.V](../../DEVELOPMENT_PLAN/development_plan_standards.md#tv-verdict)), never an emulated pass.
A Linux guest cannot establish Win32 process, filesystem, console or psmux behavior, and Linux cannot establish
Darwin SDK or Keychain behavior (T.E E6). A model-backed case never mints native evidence for any family (T.E E5).
Documented screen classes cannot claim live confirmation. Outside runs that natively evaluate the `linux-live` half,
tests spend no provider quota, and no test manufactures a provider failure.
A short native stress test supports its measured workload, not arbitrary messages or universal bug freedom.

## Native multiplexer ownership

Backend qualification identifies both the selected client executable and the actual running server. A new
client does not upgrade an old server. Tests retain exact server-instance, session/pane generation and process
creation identities, including duplicate pane IDs across servers, disappearing explicit targets, reconnect,
client-only termination and continued agent execution. Missing explicit targets must fail rather than fall
back to an active pane. Adopted sessions never become owned because they appear in an agentctl registry.

Windows memory qualification includes independently capped vulnerable controls, synthetic blocked-output
clients, real-server stalls beyond the server timeout, repeated resume cycles, multiple clients, mixed
frame/no-change/directive workloads, latest-screen delivery, control ordering and clipboard/bell preservation.
It measures private committed memory rather than resident RAM. Clipboard and bell one-shots are observed only
through synthetic test clients; no test writes the OS clipboard (D-172).

## Auth probes and installed-agent controls

The application never installs an agent CLI or logs it in; a validation host receives the CLIs through
agent-performed [one-time setup](../operations/validation_runbook.md#one-time-host-setup). Fresh launch checks only
the requested agent and fails before costly backend preparation when that executable is absent. Session listing,
logs and reattachment do not demand unrelated agent executables or fresh authentication. Authentication status is
probed only on the bound dedicated guest, by the `setup:agents-logged-in` probe and the live nodes, without a login
or any response to a trust/approval dialog; every other run uses the agent-CLI model and probes nothing (D-179).
Private logged-out controls prove credential isolation rather than guessing it.

## Terminal closure and exit status

The pane trampoline reports a real child status independently of backend placeholder dead-status fields.
Tests cover immediate exit, retained/dead panes, binary UTF-8 output, inherited streams, closed parent input,
process timeouts and native shutdown. Foreground-client failure never implicitly ends the supervised session.
Supervisor stop/unwatch leaves managed and adopted pane identities intact.

## Launch callers and child accounting

The application receives separate argv/cwd/environment fields and applies no shell parsing to user text.
Hostile punctuation, empty strings, separators, Unicode and spaces survive the public wrapper, Haskell
application, mux trampoline and receiver. Exact session/pane targets never affect prefix siblings.
Every child and registered external root has a bounded lifecycle and independent teardown record; cleanup
failure is retained alongside the original failure and cannot turn an incomplete run into a pass.

## Related

- [quality_gate.md](quality_gate.md) — gate mechanics and phase verdicts.
- [development_plan_standards.md § T](../../DEVELOPMENT_PLAN/development_plan_standards.md#t-unspoofable-evidence-and-phase-verdicts) — admissible tests, kills, adequacy and their limits.
- [development_plan_standards.md § Q](../../DEVELOPMENT_PLAN/development_plan_standards.md#q-containment-and-user-state-protection) — the closed list of what a test may touch.
- [code_standards.md](code_standards.md) — Python doctrine, the effect seam and native boundary rules.
- [validation_runbook.md](../operations/validation_runbook.md) — VirtualBox, native Windows and Darwin runs.
- [toolchain_bootstrap.md](toolchain_bootstrap.md) — installation versus ordinary testing.
- [multiplexer_adapter.md](../architecture/multiplexer_adapter.md) — backend identity and isolation.
- [files_and_state.md](../reference/files_and_state.md) — owned roots and retained receipts.
- [Python discipline and gate integrity](../../DEVELOPMENT_PLAN/phase-1-python-discipline-and-gate-integrity.md) — migration and controls.
