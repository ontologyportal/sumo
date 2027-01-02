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

---

# Third batch (2027-01-01)

The same three reasons, for the terms of the third glossary batch.

## A. Needs a construct SUMO does not have

- **PhaseLockedLoop**: "by comparing the phases of the two signals and
  correcting the oscillator". SUMO has no term for the phase of a signal. The
  result (output frequency a whole-number multiple of the reference) is
  formalized.
- **WienBridgeOscillator**: "whose output is a sine wave". There is no
  attribute for the shape of a waveform. The parts and the frequency
  1/(2 `Pi` R C) are formalized.
- **RogowskiCoil**: "proportional to how fast the current changes" needs a
  rate-of-change function over a time-varying current; "can be opened and
  closed around a conductor" needs a relation for one object encircling
  another (SUMO has no `surrounds`). The missing iron core, the
  `MagneticField`, the measuring and the use without `Detaching` the cable are
  formalized.
- **LitzWire**: "with less loss than a solid wire of the same size" compares
  losses across two objects, which needs a loss measure SUMO does not have. The
  `MagnetWire` strands are formalized.
- **HomopolarMotor**: "in one direction". SUMO has no attribute for the
  direction of a current. The missing `Commutator`, the `PermanentMagnet` and
  the rotation are formalized.
- **ReluctanceMotor**: "toward the position in which the path of the field
  through the iron is shortest" needs a measure of a magnetic path. The rotor's
  material and the missing coils and magnets on it are formalized.
- **TravelingWaveTube**: "Unlike a Klystron, it amplifies a wide band of
  frequencies" needs a bandwidth measure. The helix and the gain are
  formalized.
- **SpectrumAnalyzer**: "shows the transmission's power at each frequency"
  needs a way to state what an `Image` plots. As for `Oscilloscope`, the image
  is formalized only as referring to the transmission.
- **Autorecloser**: "Most faults on such a line ... last only a moment" is a
  statistical claim with no construct to carry it. The reclosing with no
  `Human` agent, and the restored supply, are formalized.

## B. Blocked on a missing term

- **CockcroftWaltonGenerator**: "built as a ladder of Capacitors and Diodes"
  needs the same circuit-topology vocabulary as `HBridge`. The parts and the
  voltage gain of more than two are formalized.
- **LitzWire**: "twisted or woven together" needs a term for a twisted or
  braided arrangement.

## C. Skipped for time

- **HighPassFilter**: "the low-frequency rumble of wind and handling" and
  "hears the voice". The general weakening rule, and the `Listening` the
  microphone's signal causes, are formalized.
- **BuckBoostConverter**: "depending on how long the switch stays closed in
  each cycle" and "as the battery's voltage falls below the voltage that the
  device needs". The two cases of higher and lower output, and the use with a
  `Battery`, are formalized.
- **ChargePump**: "the energy it passes on is stored only in its capacitors"
  is formalized only as having no `Inductor` part.
- **SolarMicroInverter**: "Each panel on the roof of a House has its own" is
  formalized from the inverter's side (exactly one panel), not the panel's.
- **CockcroftWaltonGenerator**: "Unlike a MarxGenerator, which delivers
  pulses, it delivers a steady current" and "a voltage doubler is its
  one-stage form" are carried only by `relatedInternalConcept`.
- **MicroelectromechanicalSystem**: "inflate in front of the Human inside" is
  formalized as a `Process` on the airbag that the deceleration causes.
- **TransientVoltageSuppressionDiode**: "It differs from a ZenerDiode, whose
  purpose is to hold a steady voltage" is carried only by
  `relatedInternalConcept`.
- **FlybackTransformer**: "named, like the FlybackConverter, for the brief
  return (flyback) of the current in its coil" is about the name, and is
  carried only by `relatedInternalConcept`.
- **LinearVariableDifferentialTransformer**: "a change in the Voltage of its
  output" is formalized as the motion causing an output transmission.
- **HomopolarMotor**: "to learn how an ElectricMotor works" is formalized as
  an `EducationalProcess` with the motor as instrument.
- **ElectroDieselLocomotive**: "on a Railway of which only part is
  electrified" needs a part-of-a-route statement.
- **Gyrotron**: "higher than that of a Magnetron or Klystron" is a comparison
  of ranges; the range 20-530 GHz is formalized.
- **WilliamsTube**: "of the first stored-program Computers", "each bit ... as
  a spot of electric charge on its screen" and "which replaced it" are
  historical or physical detail; data storage by the electron beam and the
  disjointness from `MagneticCoreMemory` are formalized.
