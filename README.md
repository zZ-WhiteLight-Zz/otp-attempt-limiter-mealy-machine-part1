# A Mealy Machine for OTP Attempt Limiting and Account Lockout

A theoretical and mathematical Automata Theory project that models OTP verification attempts, OTP replacement, expiration, and permanent account lockout in a representative e-wallet authentication workflow.

**Course:** COSC 302 – Automata and Language Theory  
**Institution:** Polytechnic University of the Philippines – Sta. Mesa  
**Academic Year:** 2025–2026  
**Group:** 5  
**Implementation language:** Python 3.13 (standard library only; tested)

## Project Objective

The project aims to design, formally specify, simulate, and evaluate a Mealy finite-state transducer that manages OTP verification attempts, OTP replacement, expiration, and account lockout.

The central design principle is that requesting or resending a replacement OTP, or allowing an OTP to expire, must not reset the existing failed-attempt level. Failed-attempt history is represented by the machine's finite state rather than by an auxiliary integer counter.

The proposed Mealy machine is represented by the six-tuple:

**M = (Q, Σ, Δ, δ, λ, q0)**

The formal model contains:

- **15 states** in Q.
- **5 input symbols** in Σ.
- **6 output symbols** in Δ.
- **75 transition entries** in δ.
- **75 output entries** in λ.

The complete six-tuple, state meanings, alphabets, transition table, output table, invariants, and limitations are documented in [docs/FORMAL_SPECIFICATION.md](docs/FORMAL_SPECIFICATION.md).

## Proposed System Components

The submitted proposal describes three components:

1. **Existing OTP Issuance and Verification Component** — responsible for generating and delivering OTPs and comparing submitted authentication codes against the currently issued code.
2. **External Timing Component** — supplies discrete TICK events representing the passage of the OTP validity intervals.
3. **Proposed Mealy Machine** — manages failed-attempt levels, OTP expiration, replacement requests, verification outcomes, and account lockout through its defined states, transitions, and outputs.

The OTP issuance, OTP comparison, and timing components are treated as external components in the proposed architecture. This academic implementation focuses on the Mealy machine and does not develop production versions of those external services.

## State Diagrams

Two diagram views are provided:

- [Complete state diagram](docs/STATE_DIAGRAM.md) — all 15 states and all 75 input/output-labeled mappings, including self-loops.
- [Presentation-friendly state diagram](docs/PRESENTATION_STATE_DIAGRAM.md) — all 15 states with the main paths emphasized and repeated self-loops explained in accompanying notes.

Both diagrams represent the same formal transition and output tables. Neither introduces additional states, symbols, or behavior.

## Standalone Simulator

The project includes a command-line simulator that allows users to enter the five defined input symbols and observe the machine's behavior.

The simulator displays:

- The state before processing the input.
- The received input symbol.
- The generated output symbol.
- The resulting next state.

The CLI commands `EXIT` and `QUIT` terminate the simulator. They are not members of the machine's input alphabet.

## Quick Start

**Requirement:** Python 3.13. The project uses only the Python standard library.

### Windows PowerShell setup

From the project root:

```powershell
py -3.13 -m venv .venv
. .\.venv\Scripts\Activate.ps1
```

If the virtual environment already exists, activate it rather than creating it again.

### Run the simulator

```powershell
python main.py
```

Enter one of the five input symbols:

- `REQ_OTP`
- `OTP_OK`
- `OTP_BAD`
- `RESEND`
- `TICK`

Enter `EXIT` or `QUIT` to stop.

### Run automated tests

```powershell
python -m unittest discover -s tests -p "test_*.py" -v
```

**Latest verified Part 1 result: 37 tests passed.**

The tests cover the transition function, output function, Mealy machine controller, validation scenarios, and CLI simulator. Detailed results are recorded in [docs/VALIDATION.md](docs/VALIDATION.md).

## Repository Structure

```text
otp-attempt-limiter-mealy-machine-part1/
├── docs/
│   ├── ARCHITECTURE.md
│   ├── DECISIONS.md
│   ├── FORMAL_SPECIFICATION.md
│   ├── PROJECT_LOG.md
│   ├── PRESENTATION_STATE_DIAGRAM.md
│   ├── REPORT_METHODOLOGY_DRAFT.md
│   ├── STATE_DIAGRAM.md
│   └── VALIDATION.md
├── src/
│   ├── machine/
│   │   ├── states.py
│   │   ├── alphabets.py
│   │   ├── transitions.py
│   │   ├── outputs.py
│   │   └── mealy_machine.py
│   └── simulator/
│       └── cli.py
├── tests/
│   ├── test_transitions.py
│   ├── test_outputs.py
│   ├── test_mealy_machine.py
│   ├── test_cli.py
│   └── test_scenarios.py
├── main.py
└── .gitignore
```

## Output Meanings

| Output | Meaning |
|---|---|
| `SEND_SMS` | Instructs the existing OTP issuance component to issue or deliver an OTP. |
| `GRANT_ACC` | Grants access after successful OTP verification. |
| `DENY` | Denies the current authentication attempt. |
| `LOCK_WARN` | Denies the current attempt and sends a warning notification that one attempt remains. |
| `LOCK_ACC` | Denies the current attempt, sends a notification, and locks the account. |
| `NA` | No additional action. |

`LOCK_WARN` and `LOCK_ACC` are composite meanings of single output symbols. They do not require a separate `DENY` output at the same transition.

## Scope and Limitations

This project is a theoretical and mathematical Automata Theory exercise. Its implementation provides a standalone simulation of the proposed Mealy machine, not a production e-wallet authentication system.

The implementation does not:

- Generate or compare actual OTP strings.
- Deliver SMS messages.
- Implement a real timer or countdown service.
- Connect to a database or network.
- Send real notifications.
- Grant access to an actual account.
- Lock a real user account.

The mathematical controller has no internal clock, countdown, OTP parser, or auxiliary failed-attempt counter. Its current formal state represents the authentication history, while its fixed transition and output tables represent the functions δ and λ.

The external timing component is assumed to provide a discrete `TICK` event after each predefined 60-second interval while an OTP is active. The machine itself does not calculate or measure elapsed time.

The model does not define an unlock, reset, or new-session transition. `VERIFIED` and `LOCKED` remain absorbing states for all five input symbols.

The formal output symbol `SEND_SMS` is retained from the original proposal. Its inclusion does not constitute a recommendation for production SMS/PSTN authenticator selection or a claim of full NIST compliance.

## Development Principles

- Preserve the approved formal state set, input alphabet, output alphabet, transition function, and output function.
- Keep the Mealy machine independent of the command-line simulator and external services.
- Derive each output and next state from the same pre-transition state and input.
- Validate complete state and output traces, not only final states.
- Record verified implementation milestones and test results in [docs/PROJECT_LOG.md](docs/PROJECT_LOG.md).
- Record design clarifications in [docs/DECISIONS.md](docs/DECISIONS.md).

## Report Preparation

The working draft of the Related Literature and Methodology sections is available in [docs/REPORT_METHODOLOGY_DRAFT.md](docs/REPORT_METHODOLOGY_DRAFT.md).

The draft is intended for group review and alignment with the instructor's required paper format. The Gantt chart and contribution matrix must be completed using the group's actual dates and contributions.
