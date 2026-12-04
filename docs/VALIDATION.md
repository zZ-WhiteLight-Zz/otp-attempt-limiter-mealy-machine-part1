# Validation and Test Results — Part 1

**Project:** A Mealy Machine for OTP Attempt Limiting and Account Lockout  
**Validation environment:** Python 3.13.0  
**Latest verified Part 1 test run:** 4 December 2026  
**Observed result:** 37 test methods passed.

## 1. Test command

The Part 1 test suite was run from the project root with the Part 1 virtual environment active:

```powershell
python -m unittest discover -s tests -p "test_*.py" -v
```

Observed terminal summary:

```text
Ran 37 tests

OK
```

This records the test result observed after separating the Part 1 source files and running them with the independent Part 1 Python 3.13.0 virtual environment. The tests are implementation-level behavioral tests. They are not a formal model-checker proof, production security certification, or validation against real external services.

## 2. Test breakdown

| Test file / area | Test methods passed | Purpose |
|---|---:|---|
| `test_transitions.py` | 11 | Transition rules, state coverage, resend, expiration, lockout, absorbing states, and transition-table completeness. |
| `test_outputs.py` | 8 | Output behavior for initial, active, expired, verified, and locked states, including output-table completeness. |
| `test_mealy_machine.py` | 4 | Initial state, single input result, consecutive inputs, and invalid input rejection. |
| `test_cli.py` | 3 | Consecutive CLI inputs, invalid input handling, and lowercase normalization. |
| `test_scenarios.py` | 11 | Complete state and output traces for validation scenarios A–K derived from the proposed machine. |
| **Total** | **37** | **Part 1 test methods passed.** |

The counts above refer to `unittest` test methods reported by the test runner. Some methods contain loops and subtests that exercise multiple states or input symbols; those assertions are not counted as separate test methods.

## 3. Validation scenarios A–K

The following input sequences were prepared to evaluate the behavior defined by the proposal's transition and output tables. They are validation scenarios derived from the approved model; the original proposal does not separately enumerate scenarios A–K.

| Scenario | Input sequence | Expected output sequence | Final state |
|---|---|---|---|
| A — Successful verification | `REQ_OTP`, `OTP_OK` | `SEND_SMS`, `GRANT_ACC` | `verified` |
| B — One failure then success | `REQ_OTP`, `OTP_BAD`, `OTP_OK` | `SEND_SMS`, `DENY`, `GRANT_ACC` | `verified` |
| C — Two failed attempts | `REQ_OTP`, `OTP_BAD`, `OTP_BAD` | `SEND_SMS`, `DENY`, `LOCK_WARN` | `W2_T3` |
| D — Third failure locks account | `REQ_OTP`, `OTP_BAD`, `OTP_BAD`, `OTP_BAD` | `SEND_SMS`, `DENY`, `LOCK_WARN`, `LOCK_ACC` | `locked` |
| E — Resend after one failure | `REQ_OTP`, `OTP_BAD`, `RESEND` | `SEND_SMS`, `DENY`, `SEND_SMS` | `W1_T3` |
| F — Resend after two failures | `REQ_OTP`, `OTP_BAD`, `OTP_BAD`, `RESEND` | `SEND_SMS`, `DENY`, `LOCK_WARN`, `SEND_SMS` | `W2_T3` |
| G — Expiration with zero failures | `REQ_OTP`, `TICK`, `TICK`, `TICK` | `SEND_SMS`, `NA`, `NA`, `NA` | `expired_W0` |
| H — Expiration after one failure | `REQ_OTP`, `OTP_BAD`, `TICK`, `TICK`, `TICK` | `SEND_SMS`, `DENY`, `NA`, `NA`, `NA` | `expired_W1` |
| I — Request replacement after expiration | `REQ_OTP`, `OTP_BAD`, `TICK`, `TICK`, `TICK`, `REQ_OTP` | `SEND_SMS`, `DENY`, `NA`, `NA`, `NA`, `SEND_SMS` | `W1_T3` |
| J — Expiration, resend, then lockout | `REQ_OTP`, `OTP_BAD`, `OTP_BAD`, `TICK`, `TICK`, `TICK`, `RESEND`, `OTP_BAD` | `SEND_SMS`, `DENY`, `LOCK_WARN`, `NA`, `NA`, `NA`, `SEND_SMS`, `LOCK_ACC` | `locked` |
| K — Absorbing states | Reach `verified` and `locked`; apply each of the five inputs in both states | `NA` for every input in both terminal states | `verified` / `locked` |

Each scenario test compares the complete resulting state trace and output trace against its expected values. The final machine state is also checked.

## 4. Key state traces

### Scenario E — Resend preserves one failure

```text
idle
  -- REQ_OTP / SEND_SMS --> W0_T3
  -- OTP_BAD / DENY -----> W1_T3
  -- RESEND / SEND_SMS --> W1_T3
```

The replacement OTP refreshes the validity interval, but the failed-attempt level remains W1.

### Scenario I — Expiration preserves one failure

```text
idle
  -- REQ_OTP / SEND_SMS --> W0_T3
  -- OTP_BAD / DENY -----> W1_T3
  -- TICK / NA ----------> W1_T2
  -- TICK / NA ----------> W1_T1
  -- TICK / NA ----------> expired_W1
  -- REQ_OTP / SEND_SMS -> W1_T3
```

The expired state preserves W1. Requesting a replacement does not return the machine to W0.

### Scenario J — Expiration and resend do not avoid lockout

```text
idle
  -- REQ_OTP / SEND_SMS --> W0_T3
  -- OTP_BAD / DENY -----> W1_T3
  -- OTP_BAD / LOCK_WARN -> W2_T3
  -- TICK / NA ----------> W2_T2
  -- TICK / NA ----------> W2_T1
  -- TICK / NA ----------> expired_W2
  -- RESEND / SEND_SMS --> W2_T3
  -- OTP_BAD / LOCK_ACC -> locked
```

The W2 failed-attempt level survives both expiration and resend, so the next incorrect OTP locks the account.

## 5. Structural facts checked

The formal model and implementation were checked for the following structural properties:

- 15 defined states.
- 5 defined input symbols.
- 6 defined output symbols.
- 75 transition table entries.
- 75 output table entries.
- Every state has one transition for each input symbol.
- Every state has one output for each input symbol.
- Every transition destination belongs to the defined state set.
- Every output table value belongs to the output alphabet.
- Active resend transitions preserve the failed-attempt level W.
- Replacement after expiration preserves the failed-attempt level W.
- `verified` and `locked` are absorbing states with `NA` outputs for all defined inputs.

The transition and output tests check table completeness, while the scenario tests compare the machine's complete state and output traces for representative sequences.

## 6. What has not been tested

Part 1 does not test or implement:

- Actual OTP generation or comparison.
- Actual SMS delivery.
- A real timer, clock, or scheduler.
- Real notification delivery.
- Real account access control or account locking.
- Database persistence, network communication, concurrency, or production deployment.

The OTP comparator and external timing component are treated as sources of discrete input symbols. `OTP_OK`, `OTP_BAD`, and `TICK` are supplied to the simulator as inputs. Output symbols represent the actions specified by the model; the Part 1 simulator does not execute real external actions.

The separate experimental integration project contains the adapter contracts, coordinator, and integration tests. Those three integration test methods are not included in the 37-test Part 1 result.
