# Project Architecture

**Project:** A Mealy Machine for OTP Attempt Limiting and Account Lockout in E-Wallet Authentication Systems  
**Architecture basis:** Original Group 5 proposal, November 5, 2026  
**Implementation scope:** Standalone simulation of the proposed Mealy machine

## 1. Architectural Overview

The project models the OTP attempt-management and account-lockout component of a representative e-wallet authentication workflow using a Mealy finite-state transducer. The machine manages failed verification attempts, OTP replacement, OTP expiration, successful verification, and account lockout through explicitly defined states, input symbols, transitions, and outputs.

The architecture described in the proposal consists of three components:

1. **Existing OTP Issuance and Verification Component** — generates and delivers OTPs and compares submitted authentication codes against the currently issued code.
2. **External Timing Component** — supplies discrete timer events representing the passage of the OTP validity intervals.
3. **Proposed Mealy Machine** — manages failed-attempt levels, processes OTP-related input events, preserves authentication history, and determines the corresponding outputs and next states.

The proposed machine is the central subject of this Automata Theory project. The external components provide events or carry out actions; their production implementations are not part of the current project.

## 2. Interaction of the Proposed Components

The intended interaction is summarized below:

```text
User / E-Wallet Application
        |
        | OTP request or resend request
        v
Proposed Mealy Machine
        |
        | SEND_SMS
        v
Existing OTP Issuance Component
        |
        | OTP delivered to user
        v
User submits OTP
        |
        v
Existing OTP Comparison Component
        |
        | OTP_OK or OTP_BAD
        v
Proposed Mealy Machine
        |
        | Determines next state and corresponding output
        v
Authentication response
```

The external timing component supplies `TICK` inputs to represent the passage of the predefined 60-second interval. The machine does not measure elapsed time or perform a countdown internally.

The machine's output alphabet is:

| Output | Meaning in the model |
|---|---|
| `SEND_SMS` | Instructs the existing OTP issuance component to issue or deliver an OTP. |
| `GRANT_ACC` | Grants access after successful OTP verification. |
| `DENY` | Denies the current authentication attempt. |
| `LOCK_WARN` | Denies the current attempt and issues a warning that one attempt remains. |
| `LOCK_ACC` | Denies the current attempt, issues a notification, and locks the account. |
| `NA` | No additional action. |

`LOCK_WARN` and `LOCK_ACC` are single, composite output symbols. Their meanings include the denial action; the machine does not need to emit a separate `DENY` symbol during those transitions.

## 3. Proposed Mealy Machine

The controller is formally represented by the six-tuple:

`M = (Q, Σ, Δ, δ, λ, q0)`

It contains fifteen states, five input symbols, and six output symbols. The state set encodes both the failed-attempt level and the remaining OTP validity interval. The transition function determines the next state, while the output function determines the corresponding output from the same current-state/input pair.

The machine receives the following discrete inputs:

- `REQ_OTP` — the user requests an OTP, including a replacement request after expiration.
- `OTP_OK` — the existing comparator confirms that the submitted OTP matches the currently issued OTP.
- `OTP_BAD` — the existing comparator determines that the submitted OTP does not match the currently issued OTP.
- `RESEND` — the user requests a replacement OTP while the current OTP is active.
- `TICK` — the external timing component signals the passage of a 60-second interval.

The failed-attempt level is represented by `W0`, `W1`, and `W2`; the validity interval is represented by `T3`, `T2`, and `T1`. Expiration states preserve the corresponding failed-attempt level. The `VERIFIED` and `LOCKED` states are absorbing in the proposed model.

The defining rule is that OTP resending and expiration must not reset the failed-attempt level. The machine expresses this rule through its state transitions, without an auxiliary failed-attempt counter.

## 4. Standalone Python Implementation

The Part 1 implementation provides a standalone simulation of the formal machine. It consists of:

| File | Responsibility |
|---|---|
| `src/machine/states.py` | Defines the fifteen states. |
| `src/machine/alphabets.py` | Defines the five input symbols and six output symbols. |
| `src/machine/transitions.py` | Represents the transition function, `δ`. |
| `src/machine/outputs.py` | Represents the output function, `λ`. |
| `src/machine/mealy_machine.py` | Processes an input using the current state, transition function, and output function. |
| `src/simulator/cli.py` | Provides a command-line interface for entering the defined input symbols and observing the resulting state and output. |
| `main.py` | Starts the command-line simulator. |

For each input, the controller evaluates the output and next state using the same pre-transition state and input. It updates its current state after both values have been determined.

The CLI is a simulation and observation interface for the automaton. `EXIT` and `QUIT` are CLI commands only; they are not members of the machine's input alphabet.

## 5. Implementation Boundaries and Limitations

The Part 1 implementation focuses on the formal Mealy machine and its standalone simulation. It does not implement the external components as production services.

The project does not include:

- Actual OTP generation or comparison of OTP strings.
- SMS delivery or a telecom gateway.
- A real external timer, scheduler, or background countdown process.
- Database persistence or network communication.
- Real notification delivery, account access granting, or account locking.

The machine has no internal clock and waits for the discrete `TICK` input. It does not parse OTP strings or maintain a separate failed-attempt counter. The external OTP comparator and timing component are assumed to provide the appropriate input symbols.

The formal output label `SEND_SMS` is retained because it is part of the proposal's output alphabet. Its presence in the model does not mean that SMS delivery is implemented or that SMS/PSTN is recommended for a production financial application.

## 6. Related Formal Documentation

The following documents provide the authoritative formal and visual descriptions of the same machine:

- [Formal Specification](FORMAL_SPECIFICATION.md) — six-tuple, states, alphabets, transition and output tables, rules, and limitations.
- [Complete State Diagram](STATE_DIAGRAM.md) — all fifteen states and all seventy-five state/input mappings.
- [Presentation-Friendly State Diagram](PRESENTATION_STATE_DIAGRAM.md) — a simplified view of the main paths, with repeated transitions explained in accompanying notes.
- [Validation and Test Results](VALIDATION.md) — structural checks, test categories, and recorded simulation traces.

These documents describe the same formal model. They do not add states, inputs, outputs, or transition behavior beyond the proposal.
