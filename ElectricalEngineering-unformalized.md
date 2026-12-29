# Documentation claims in ElectricalEngineering.kif with no axiom behind them

Opened 2026-12-29 for the second glossary batch, following `AGENTS.md`,
section 2, "The second pass over the documentation". Each entry names the term
and the sentence, then says why it has no axiom yet. Entries are grouped by
reason.

Written with the help of a Frontier model LLM.

---

## A. Needs a construct SUMO does not have

Ask the maintainer for guidance before inventing one.

- **Maser**: "like a Laser, amplifies radiation by stimulated emission". SUMO
  has no term for stimulated emission, and `Laser`'s own documentation states
  the same mechanism without an axiom. The frequency range and the
  disjointness from `Laser` are formalized.
- **DiodeBridge**: "both halves of each cycle of alternating current leave it
  as direct current flowing the same way (full-wave rectification)". There is
  no vocabulary for the half-cycles of a waveform. `Rectification`'s axiom
  (alternating current in, direct current out) carries the part that can be
  said.
- **HelmholtzCoil**: "two identical circular WireCoils on a common axis" and
  "a nearly uniform MagneticField". `diameter` and `distance` formalize the
  geometry that sets the field, but SUMO has no relation for a shared axis or
  for the uniformity of a field.
- **SchmittTrigger**: "and stays as it is in between". Saying that the output
  keeps its previous level needs a time-indexed statement about successive
  outputs. The two threshold rules are formalized.
- **Balun**: "balanced line" and "unbalanced line". SUMO has no attribute for
  a line whose two conductors carry equal and opposite signals. The axiom names
  the instances the documentation gives (`TwistedPairCable` or
  `DipoleAntenna` on one side, `CoaxialCable` on the other).

## B. Blocked on a missing term

- **PhonographRecord**: "a spiral groove cut into its surface". This needs a
  term for a groove (a `HoleRegion` shaped as a long channel); there is none.
  The needle's contact with the record (`meetsSpatially`) is formalized in
  `Phonograph`.
- **HBridge**: "arranged like the letter H". This needs a topology vocabulary
  for circuits (which switches share which node). The four switches and the two
  current paths through the motor, in opposite directions, are formalized.

## C. Skipped for time

- **FlybackConverter**: "taken in while the switch is closed ... delivered to
  the output afterwards, when the switch opens". The ordering of input and
  output and the transformer's `MagneticField` are formalized; tying each to
  the switch's state would need a switch-state attribute over time, which
  could be done with `holdsDuring`.
- **MarxGenerator**: "charged side by side (in parallel) and then discharged
  one after the other (in series)". The voltage gain and the `Spark` are
  formalized; the parallel and series topology is not.
- **DynamicRandomAccessMemory**: "The charge leaks away". The consequence (data
  stays stored only while `Electricity` reaches it) is formalized; the leakage
  itself is not.
- **MagneticCoreMemory**: "to write and read them". Writing (current through a
  wire causes the magnetization that represents the data) is formalized;
  reading is not.
