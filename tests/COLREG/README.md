# COLREG tests

This directory contains 93 inference tests for `development/COLREG.kif`. Of these, 87 have an expected answer of `yes` and six have an expected answer of `no`.

The tests cover individual COLREG rules, two longer encounter scenarios, and a small set of lights and signals rules that require higher-order reasoning.

## Seven tests use the portfolio

The default Vampire strategy did not finish these seven positive queries within their time limits:

- `COLREG_S1_1_STEP4_not_reciprocalCourse_MCB_LKC` (60 seconds)
- `COLREG_S7_1_CQ1_holdsRight_CaptMCB_SIGNAL` (300 seconds)
- `COLREG_S7_1_CQ2_holdsObligation_CaptLKC_SIGNAL` (300 seconds)
- `COLREG_S7_2_CQ6_holdsObligation_CaptLKC_SIGNAL` (300 seconds)
- `COLREG_S7_7_CQ1_holdsObligation_CaptMCB_SIGNAL` (300 seconds)
- `COLREG_S7_7_CQ2_holdsObligation_CaptLKC_SIGNAL` (300 seconds)
- `COLREG_S7_8_CQ1_holdsRight_CaptMCB_SIGNAL` (300 seconds)

The first is needed to complete the crossing-situation proof for scenario S1_1. The other six concern lights and signals and use `(minLang thf)`.

An initial trial used a 60-second limit for all seven. They were later rerun with the limits in the test files, using the default strategy in sigma-rs 2.2.0 and 2.3.1. Neither version proved any of them; the six THF runs reported timeouts after roughly 229–305 seconds. With the 2.3.1 portfolio, all seven were proved in under 20 seconds each. Running the entire directory without `--vampire-portfolio` therefore leaves these seven tests unsuccessful and can take considerably longer.

## Test organization

The 93 files are divided into five groups:

- **Individual rules:** 24 tests (18 `yes`, six `no`) for Rules 13–17 and the deontic rules linking obligations, permissions, and prohibitions.
- **Scenario S1_1:** 12 tests following a crossing encounter from geometry to vessel roles and duties.
- **Scenario H2:** 14 tests for a head-on encounter in which a maneuver is due.
- **Other scenario queries:** 37 queries proved directly from their scenario facts.
- **Lights and signals:** six higher-order tests of a captain's rights or obligations.

### Chained scenario tests

S1_1 and H2 are split into smaller proofs because Vampire did not prove their final queries directly from the complete scenario facts with SUMO loaded.

Every file in a chain contains the same scenario facts. A `STEP` test derives an intermediate result from those facts. A `LINK` test also includes previously proved results, marked `Lemmas`, with comments identifying the tests they came from. The lemma must match the earlier test's query exactly.

The final result is supported only when **every step it depends on** has been proved. These are compositional proofs, not single uninterrupted Vampire proofs.

The S1_1 chain establishes the crossing situation, MCB's give-way role, LKC's stand-on role and duty to maintain course and speed, and the absence of a give-way duty for LKC. The H2 chain establishes the head-on situation, required starboard alterations, and the actions due for MCB, including the prohibition on maintaining course and speed.

## Recorded results

The tests were run on 30 November 2026 with Full SUMO at commit `922a869` and Vampire 5.0.1. Each run was performed once on one machine.

| sigma-rs | Vampire strategy | Tests | Result |
|---|---|---:|---|
| 2.2.0 (`e3cebe1c5f41`) | Default | 86 | 80 positive queries proved; six negative tests had no proof |
| 2.3.1 (`ea4c0bef1e07`) | Default | 86 | 80 positive queries proved; six negative tests had no proof |
| 2.3.1 | Portfolio | 93 | 87 positive queries proved; six negative tests had no proof |

For the 80 default-strategy proofs and the S1_1 portfolio step, the proof output was examined. The six THF tests report a status through `sumo test` rather than a full proof. Their generated problems were also run directly with Vampire to inspect the proofs. Those proofs used the relevant COLREG rule and test facts.

### Negative tests

The six `answer no` files are intended to catch overly broad inferences:

- `COLREG_Rule14_2`: a required starboard turn is not necessarily due as the next action.
- `COLREG_Rule15_3`: crossing ahead is not prohibited without the relevant assessment.
- `COLREG_Rule16_4`: no immediate maneuver obligation when action is assessed as not due.
- `COLREG_Rule16_5`: an assessment without its source does not trigger the rule.
- `COLREG_Rule17_6`: permission for the stand-on vessel to act is not itself an obligation.
- `COLREG_Deontic_2`: a prohibition does not extend to an unrelated maneuver class.

For these tests, `answer no` means that no proof was found within 60 seconds. It is **not** a countermodel or a proof that the query is false. No countermodels were established for these six queries with Full SUMO loaded.

## Current limits

Only S1_1 and H2 have complete proof chains in this test set. Tests for restricted-visibility lights and for `Accelerating` and `Decelerating` are not included because the sigma-rs higher-order translation omits the relevant rules. These tests also do not establish consistency of the combined SUMO and COLREG knowledge base.

For the rules and situations not yet formalized, see the scope notes in `development/COLREG.kif`.
