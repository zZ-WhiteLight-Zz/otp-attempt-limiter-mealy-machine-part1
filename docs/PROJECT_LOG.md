# Project Log

This log records verified milestones and repository changes. It is updated as project work is completed.

## 2026-11-29 — Repository initialization and formal audit

### Completed

- Created the private GitHub repository and cloned it locally.
- Added the Python-focused .gitignore.
- Transcribed the original proposal's six-tuple, 15 states, 5 inputs, 6 outputs, transition table, and output table into the formal specification.
- Recorded the input/output meanings, transition rules, external timer assumptions, scope, and limitations.
- Audited table structure: 75 transition entries and 75 output entries; every state/input pair has one defined transition and output.
- Recorded the project owner's clarifications for LOCK_WARN and LOCK_ACC.
- Recorded documentation-only notation and architecture-label corrections as decisions.

## 2026-11-30 — Standalone implementation, CLI, validation, and integration contracts

### Implemented

- Added Python state and alphabet enumerations:
  - 15 states.
  - 5 input symbols.
  - 6 output symbols.
- Implemented the 75-entry transition table and transition lookup function.
- Implemented the 75-entry output table and output lookup function.
- Implemented the reusable MealyMachine controller. It calculates λ and δ from the same pre-transition state and input, then updates the current state.
- Added the interactive CLI launched through main.py.
- Added InputAdapter and OutputAdapter Protocol contracts.
- Added an IntegrationCoordinator that obtains at most one input event, processes it through the machine, and forwards the MachineResult to the output adapter.
- Added simulated input/output adapters in the integration tests. These are test doubles, not production external services.

### Automated test results

The full suite was run with:

~~~powershell
python -m unittest discover -s tests -p "test_*.py" -v
~~~

**Observed result: 40 tests passed (40 / 40).**

| Test suite | Passed |
|---|---:|
| Transition function | 11 |
| Output function | 8 |
| Machine controller | 4 |
| CLI simulator | 3 |
| Official scenarios A–K | 11 |
| Integration coordinator | 3 |
| **Total** | **40** |

The official scenario tests compare complete state traces and output traces. See [VALIDATION.md](VALIDATION.md).

### Git milestones recorded

| Commit | Milestone |
|---|---|
| ba44b82 | Add Python .gitignore |
| 2cb2aa6 | Define machine states and alphabets |
| f1d45b8 | Implement OTP Mealy machine core and core tests |
| 4a20375 | Add interactive CLI simulator and tests |
| 85b576b | Validate all eleven official OTP scenarios |
| d747ba3 | Define external integration interfaces |
| 9e3642b | Add Mealy machine integration coordinator |

### Current implementation boundaries

- The standalone core and CLI are implemented.
- The adapter interfaces and one-event integration coordinator are implemented.
- Integration tests use simulated adapters only.
- Actual OTP issuance/comparison, SMS delivery, timing service, notifications, account control, database, and network integration are not implemented.
- No unlock/reset/new-session behavior is defined; VERIFIED and LOCKED remain absorbing.

## 2026-11-30 — Complete Mealy state diagram

### Completed

- Added [STATE_DIAGRAM.md](STATE_DIAGRAM.md) as an editable Mermaid state diagram.
- Labeled each edge as input symbol / output symbol.
- Included all 15 states and all 75 state/input mappings, including self-loops.
- Linked the state diagram from the README and implementation architecture guide.
- Kept the formal transition and output tables as the authoritative specification; the diagram introduces no new rules.

### Verification

- Fetched the new state-diagram file from GitHub after creation to verify that the stored content was present.
- No new code or test behavior was changed in this documentation milestone. The latest recorded automated test result remains 40 / 40 from the implementation milestone above.

## 2026-11-30 — Presentation-friendly state diagram

### Completed

- Added [PRESENTATION_STATE_DIAGRAM.md](PRESENTATION_STATE_DIAGRAM.md) as a simplified Mermaid view for slides and oral explanation.
- Retained all 15 formal states and displayed the principal timer progression, failed-attempt progression, OTP verification, lockout, and expiration recovery paths.
- Summarized repeated self-loops and common active-state resend behavior in explanatory notes rather than drawing every repeated loop.
- Added the initial-state self-loop rule to the notes: OTP_OK, OTP_BAD, RESEND, and TICK in idle produce NA and remain in idle.
- Linked the presentation view from README and ARCHITECTURE.md.
- Kept [STATE_DIAGRAM.md](STATE_DIAGRAM.md) as the exhaustive 75-transition reference.

### Verification

- Fetched the presentation diagram and updated documentation files from GitHub after writing them to confirm the stored contents.
- Reviewed the diagram source to confirm the 15 formal states and the displayed transition labels; the self-loop omissions are explicitly documented.
- No machine code, transition table, output table, or test was changed in this documentation milestone. The latest observed automated test result remains 40 / 40.

### Next work

- Inspect the rendered presentation diagram in GitHub or a Mermaid-compatible Markdown preview and adjust layout if needed.
- Review the full formal specification, implementation, and documentation side by side.
- Prepare the methodology, scope/limitations, test evidence, presentation flow, and defense explanations.

## Update policy

At each completed milestone, update this log with:

1. Date and milestone.
2. Files created or changed.
3. Tests or checks actually executed and their results.
4. Decisions or deviations from the formal specification.
5. The next agreed step.

Never mark a test or implementation task complete unless it has actually been performed and verified.


## 2026-11-30 — Academic source and SMS/PSTN scope review

### Reviewed

- Confirmed that NIST SP 800-63B-4 explicitly states that generating a new authentication secret must not reset the failed-authentication count (Section 3.1.3.2, Out-of-Band Verifiers).
- Confirmed that NIST treats PSTN-based out-of-band authentication as restricted (Sections 3.1.3.3 and 3.2.9) and requires alternative authenticator types to be available (Section 3.1.3.3).
- Checked the MITRE CWE-307 description against the project's explanation of excessive authentication attempts.
- Checked RFC 4137's description of EAP peer/authenticator state machines and the Hegde et al. paper's FSM/PROMELA/SPIN modeling description.
- Checked OWASP's MFA guidance on OTP handling, strict attempt limits, short validity periods, resend behavior, and the risks of SMS/phone authentication in financial applications.

### Documentation clarification

- Added a caveat that the formal output symbol `SEND_SMS` is retained from the proposal but is not a recommendation for production e-wallet authenticator selection.
- Clarified that the project models OTP attempt management and does not assess whether SMS/PSTN is a suitable delivery channel or claim production NIST compliance.
- Clarified that the proposal's three-failure threshold, three-minute OTP validity period, and 60-second TICK interval are model parameters, not exact thresholds mandated by NIST.
- Noted that the model's three-minute out-of-band validity period is shorter than NIST's 10-minute completion limit in Section 3.1.3.2, but this alone does not establish compliance.
- Noted that NIST Section 3.2.2 provides a general 100-attempt upper limit for relevant authenticator types and allows lower limits; the project's three-failure lock threshold and permanent account lock are simplified academic choices, not a complete implementation of NIST's authenticator disablement and rebinding requirements.
- Corrected the NIST section reference for the failed-count non-reset requirement to Section 3.1.3.2; PSTN restrictions are discussed in Sections 3.1.3.3 and 3.2.9.
- No mathematical state, input, output, transition, or output entry was changed.

### Next work

- Complete the academic report and presentation review.
- Ensure the Related Literature and References sections correctly distinguish general FSM authentication work, the NIST non-reset requirement, and SMS/PSTN channel limitations.


## 2026-11-30 — Related literature and methodology draft

### Completed

- Added [REPORT_METHODOLOGY_DRAFT.md](REPORT_METHODOLOGY_DRAFT.md) with a revised literature review and methodology section based on the original proposal and current implementation.
- Distinguished prior EAP state-machine research from the project's specific OTP attempt-management focus.
- Corrected the NIST failed-count reference to Section 3.1.3.2; recorded PSTN restrictions in Sections 3.1.3.3 and 3.2.9, plus rate-limiting context in Section 3.2.2.
- Clarified that the three-failure threshold and three-minute validity interval are project design choices. The draft does not claim NIST compliance.
- Kept the professor's no-separate-simulation-section constraint: the CLI is discussed as an implementation/testing interface and automated results are reported under validation.
- Left the Gantt chart and contribution matrix for the group to complete using actual dates and contributions.

### Verification

- Reviewed the draft against the original proposal, source files, formal tables, existing architecture documentation, and the observed 40-test result.
- No Python source code, formal state, input, output, transition, or output-table entry was changed.
- No new automated test run was performed for this documentation-only update; the latest observed code test result remains 40 / 40.

### Next work

- Review the report draft with the group and align its numbering/format with the instructor's final requirements.
- Prepare defense notes and anticipated questions based on the formal model, architecture, limitations, and validation evidence.

## 2026-12-04 - Part 1 academic-scope separation

### Baseline and separation

- Preserved the original GitHub-connected repository at `C:\Projects\otp-attempt-limiter-mealy-machine` as the reference project.
- Recorded baseline commit `40d3c06` (`docs: record literature and methodology draft`). The original working tree was clean and synchronized with `origin/main` before the copies were created.
- Created two local copies from the committed baseline using `git archive`:
  - `C:\Projects\otp-attempt-limiter-mealy-machine-part1`
  - `C:\Projects\otp-attempt-limiter-mealy-machine-experimental`
- The two copies were created without copying the original `.git` history. They are working copies and have not yet been initialized as independent Git repositories.
- The original repository and experimental copy were not modified during the Part 1 cleanup.

### Part 1 scope extraction

- Removed the optional integration implementation from the Part 1 copy:
  - `src/interfaces/`
  - `src/integration/`
  - `tests/test_integration.py`
- Retained the formal machine core, standalone CLI simulator, five remaining test files, formal specification, state diagrams, and academic documentation.
- Created an independent Python 3.13 virtual environment in the Part 1 directory.

### Documentation revisions

The following Part 1 documents were revised to distinguish the approved academic machine from optional integration work:

- `README.md`
- `docs/ARCHITECTURE.md`
- `docs/VALIDATION.md`
- `docs/REPORT_METHODOLOGY_DRAFT.md`

The original versions were backed up alongside the revised files using the suffix `.before-part1-revision.bak`.

### Verification

- Python version: 3.13.0.
- Part 1 test command: `python -m unittest discover -s tests -p "test_*.py" -v`.
- Observed Part 1 result: 37 tests passed (37 / 37).
- Test breakdown: transition function 11; output function 8; Mealy machine controller 4; validation scenarios 11; CLI simulator 3.
- The 11 validation scenarios are derived from the approved formal model; they are not individually enumerated in the submitted proposal.
- These are implementation-level behavioral tests, not a separate formal model-checker proof or production security assessment.

### Scope and change boundary

- No state, input symbol, output symbol, transition entry, or output entry in the formal Mealy machine was changed during this separation.
- The Part 1 copy is intended to contain only the approved formal machine and the standalone simulator/testing support used to demonstrate it.
- Adapter contracts, the integration coordinator, and their integration tests remain reserved for the separate experimental project. They are not required deliverables of Part 1.
- The original proposal's external OTP issuance/verification and timing components remain conceptual external components; this separation does not implement those services.

### Next work

- Complete a final review of the revised Part 1 documents against the original proposal.
- Verify that the experimental copy still contains the integration files and can run its original 40-test suite.
- Initialize independent Git repositories and configure appropriate remotes only after confirming the intended GitHub repository names and destinations.


