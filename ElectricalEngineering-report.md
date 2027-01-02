# Electrical Engineering ontology for SUMO

Report on `ElectricalEngineering.kif` (written with the help of a Frontier model LLM, 2026-12-20; updated 2026-12-26, for the second batch 2026-12-29, and for the third batch 2027-01-01).

## Summary

* **201 new terms** in 8910 lines with 368 rules: 111 physical terms (110 classes and the relation currentRating), PNJunctionDiode, the helper class Truss, the relations forwardVoltageDrop and reverseRecoveryTime, 30 electrical processes, a second batch of 27 physical terms (see Second batch), and a third batch of 29 physical terms and the relation cutoffFrequency (see Third batch).
* Every term has a parent, documentation, at least one termFormat, and at least one rule that states its documentation. Disjointness and relatedInternalConcept links tell it apart from its neighbours.
* The file validates with **0 errors** against the SUMO KB in `~/workspace/sumo` (`sumo validate`). The second batch added three warnings, all the validator's known false positive for a `KappaFn` variable in a rule's consequent, which `Merge.kif`, `QoSontology.kif` and `Dining.kif` also trigger. One sample conjecture (a Fuse has a Wire as a part) proves. The second batch has 23 test questions and the third batch 31 (see Second batch and Third batch).
* **114 WordNet mapping changes**: 102 that become equivalences (=) and 12 corrections to + mappings.
* **Contradiction audits** of every rule and fact in the file, with the native prover and with Vampire, found no contradiction (see Audits).
* Everything is pushed to ontologyportal/sumo master.

## How the terms were chosen

1. All 1,045 entries of Wikipedia's *Glossary of electrical and electronics engineering* were extracted from its wikitext.
2. Each entry's linked article (with redirects followed) was ranked by its English Wikipedia page views over the last 60 days, through the MediaWiki `prop=pageviews` API. This stands in for how common each term is. For example, *alternator* has 11,025 views and *ammeter* 4,655, while *alpha–beta transformation* has 2,514.
3. Physical things were taken first: devices, components, materials, installations and vehicles. Laws, theorems, transforms, methods and organizations were set aside.
4. Every candidate was checked against every `.kif` file in `~/workspace/sumo`, `development/` and `~/.sigmakee/KBs`. The check covered names, near-names and termFormat strings. About 45 glossary items already exist and were reused (see below).

## Terms added, by glossary frequency

| Term | Parents | Glossary entry | Views (60 days) |
|---|---|---|---|
| SemiconductorSubstance | Substance | semiconductor | 51,879 |
| IntegratedCircuit | ElectricalCircuit | integrated circuit | 42,540 |
| CathodeRayTube | VacuumTube | cathode ray tube | 34,637 |
| Electrocardiograph | MedicalDevice, ElectricalMeter | electrocardiograph | 33,638 |
| PrintedCircuitBoard | EngineeringComponent | printed circuit board | 31,231 |
| VacuumTube | ElectricalComponent | vacuum tube | 28,874 |
| OpticalFiber | Artifact (in Mid-level-ontology.kif) | optical fiber | 25,726 |
| ProgrammableLogicController | Computer | programmable logic controller | 24,403 |
| PermanentMagnet | Magnet | permanent magnet | 23,621 |
| SubmarineCommunicationsCable | Cable | submarine communications cable | 23,601 |
| Microprocessor | IntegratedCircuit | microprocessor | 22,303 |
| CoaxialCable | Cable | coaxial cable | 21,571 |
| WindTurbine | Windmill, Generator | wind turbine | 20,899 |
| TeslaCoil | ElectricalTransformer | tesla coil | 20,637 |
| SteamTurbine | Turbine | steam turbine | 20,056 |
| Oscilloscope | ElectricalMeter | oscilloscope | 18,724 |
| Thermocouple | Transducer, ElectricalComponent | thermocouple | 18,151 |
| Dynamo | Generator, DCPowerSource | dynamo | 16,647 |
| CircuitBreaker | SwitchDevice, ElectricalComponent | circuit breaker | 15,102 |
| ThirdRail | ElectricalConductor | third rail | 14,835 |
| Magnetron | VacuumTube | cavity magnetron | 14,798 |
| FiberOpticCable | Cable | fiber-optic cable | 14,766 |
| ChargeCoupledDevice | IntegratedCircuit | charge-coupled device | 14,740 |
| Trolleybus | Bus, ElectricDevice | trolleybus | 14,716 |
| Microcontroller | IntegratedCircuit | microcontroller | 14,696 |
| SolarCell | SemiconductorComponent, DCPowerSource | solar cell | 13,996 |
| BrushlessDCMotor | DcMotor | brushless dc electric motor | 13,620 |
| Rheostat | ResistorElement | rheostat | 13,535 |
| Potentiometer | ResistorElement | potentiometer | 13,535 |
| HallEffectSensor | Transducer, ElectricalComponent | hall-effect sensor | 12,674 |
| PowerInverter | ElectricalCircuit, ACPowerSource | power inverter | 12,218 |
| ElectricalGrid | PhysicalSystem | electrical grid | 12,121 |
| InductionCooker | Stove, ElectricDevice | induction cooker | 12,107 |
| ElectricArc | Spark | electric arc | 12,023 |
| CrystalOscillator | ElectronicOscillator | crystal oscillator | 11,995 |
| ElectronMicroscope | Microscope, ElectricDevice | electron microscope | 11,896 |
| ArcFurnace | HeatingDevice, ElectricDevice | arc furnace | 11,802 |
| PowerStation | IndustrialPlant | power plant | 11,598 |
| ResidualCurrentDevice | SwitchDevice, ElectricalComponent | residual-current device (rcd) | 11,464 |
| ArcLamp | LightFixture, ElectricDevice | arc lamp | 11,384 |
| TransmissionTower | StationaryArtifact | transmission tower | 11,348 |
| SchottkyDiode | Diode | schottky diode | 11,226 |
| AnalogToDigitalConverter | ElectricalCircuit | analog-to-digital converter | 11,151 |
| DipoleAntenna | Antenna | dipole antenna | 11,056 |
| Thermistor | ResistorElement | thermistor | 10,851 |
| PNJunctionDiode | Diode | p–n junction | 10,740 |
| OverheadPowerLine | Cable | overhead line | 10,571 |
| TwistedPairCable | Cable | twisted pair | 10,250 |
| InsulatedGateBipolarTransistor | Transistor, SwitchDevice | igbt | 10,179 |
| YagiAntenna | Antenna | yagi antenna | 9,940 |
| Fuse | ElectricalComponent | fuse | 9,830 |
| Busbar | ElectricalConductor | busbar | 9,773 |
| ElectronicOscillator | ElectricalCircuit | oscillation | 9,639 |
| ElectricalInsulator | EngineeringComponent | insulator | 9,617 |
| SwitchedModePowerSupply | ElectricalCircuit, DCPowerSource | switched-mode power supply | 9,577 |
| UtilityPole | StationaryArtifact | utility pole | 9,424 |
| ElectricShock | ElectricTransmission | electric shock | 9,317 |
| ElectricalSubstation | StationaryArtifact | electrical substation | 9,117 |
| Pantograph | ElectricalConductor | pantograph | 8,804 |
| ElectricSignal | ElectricTransmission, ContentBearingProcess | signal | 8,545 |
| HeatSink | Device | heatsink | 8,473 |
| Multimeter | Ammeter, Voltmeter, Ohmmeter | multimeter | 8,294 |
| Anode | Terminal | anode | 8,288 |
| StepperMotor | ElectricMotor | stepper motor | 8,263 |
| SynchronousMotor | ElectricMotor | synchronous motor | 8,216 |
| DigitalToAnalogConverter | ElectricalCircuit | digital-to-analog converter | 8,041 |
| Thermostat | Controller | thermostat | 7,937 |
| Cathode | Terminal | cathode | 7,867 |
| AnalogSignal | ElectricSignal | analog signal | 7,834 |
| Commutator | SwitchDevice | commutator | 7,636 |
| MercuryVaporLamp | ArcLamp | mercury vapor lamp | 7,612 |
| Klystron | VacuumTube | klystron | 7,237 |
| Phototransistor | Transistor | phototransistor | 7,225 |
| Photodiode | Diode | photodiode | 7,225 |
| SiliconControlledRectifier | Thyristor | silicon controlled rectifier | 7,209 |
| SurgeProtector | ElectricDevice | surge arrester | 7,126 |
| Switchgear | ElectricDevice | switchgear | 6,971 |
| RadioTransmitter | CommunicationDevice, ElectricDevice | radio transmitter | 6,913 |
| DCToDCConverter | ElectricalCircuit, DCPowerSource | dc-to-dc converter | 6,757 |
| TractionBattery | RechargeableBattery | traction battery | 6,593 |
| Galvanometer | Ammeter | galvanometer | 6,291 |
| VoltageRegulator | ElectricalCircuit | voltage regulator | 6,287 |
| LaserDiode | Diode, Laser | laser diode | 6,219 |
| ArcWelder | ElectricDevice | arc welder | 6,041 |
| Triac | Thyristor | triac | 5,769 |
| NeonLamp | LightFixture, ElectricDevice | neon sign | 5,636 |
| CompactFluorescentLamp | FluorescentLightBulb | compact fluorescent lamp | 5,582 |
| Varistor | ResistorElement | varistor | 5,571 |
| LinearMotor | ElectricMotor | linear motor | 5,429 |
| Autotransformer | ElectricalTransformer | autotransformer | 5,316 |
| RotaryEncoder | Transducer, ElectricDevice | rotary encoder | 5,197 |
| SlipRing | EngineeringComponent, ElectricalConductor | slip ring | 5,143 |
| ElectricityMeter | ElectricalMeter | electricity meter | 4,828 |
| ReedSwitch | SwitchDevice, ElectricalComponent | reed switch | 4,813 |
| Photoresistor | ResistorElement | photoresistor | 4,711 |
| Ammeter | ElectricalMeter | ammeter | 4,655 |
| TractionMotor | ElectricMotor | traction motor | 4,579 |
| DistributionBoard | ElectricDevice | distribution board | 4,497 |
| Triode | VacuumTube | triode | 4,423 |
| Contactor | Relay | contactor | 4,042 |
| CurrentTransformer | ElectricalTransformer | current transformer | 3,914 |
| PowerCable | Cable | power cable | 3,879 |
| Voltmeter | ElectricalMeter | voltmeter | 3,564 |
| Armature | EngineeringComponent, ElectricDevice | armature | 3,563 |
| IsolationTransformer | ElectricalTransformer | isolation transformer | 3,547 |
| DistributionTransformer | ElectricalTransformer | distribution transformer | 3,114 |
| CarbonBrush | ElectricalConductor | brush | 2,363 |
| Ohmmeter | ElectricalMeter | ohmmeter | 1,616 |
| currentRating | BinaryPredicate, SingleValuedRelation | ampacity | 1,586 |
| Wattmeter | ElectricalMeter | wattmeter | 1,120 |
| ElectricalMeter | MeasuringDevice, ElectricDevice | (helper) | – |
| DigitalSignal | ElectricSignal | discrete-time signal | 2,046 |
| Truss | EngineeringComponent | (helper) | – |
| forwardVoltageDrop | BinaryPredicate, SingleValuedRelation | (helper) | – |
| reverseRecoveryTime | BinaryPredicate, SingleValuedRelation | (helper) | – |

## Processes added

Thirty actions, events and processes from the glossary (and the Wikipedia articles it links to) whose descriptions are definite enough to formalize. Each sits under the most specific SUMO Process type its description justifies. One constraint shaped many choices: SUMO's ElectricalProcess is a NaturalProcess, which is disjoint from IntentionalProcess, so a physical effect goes under ElectricalProcess while an engineered flow of current goes under ElectricTransmission.

| Term | Parents | Why this parent | Wikipedia article | Views (60 days) |
|---|---|---|---|---|
| PiezoelectricEffect | ElectricalProcess | A physical effect of certain crystals. | Piezoelectricity | 26,015 |
| SemiconductorFabrication | Manufacture | Makes integrated circuits in a plant. | Semiconductor device fabrication | 16,230 |
| ElectromagneticInduction | ElectricalProcess | A physical effect that happens whether or not anyone intends it. | Electromagnetic induction | 16,103 |
| PulseWidthModulation | Modulation | Varies the length of pulses in a DigitalSignal. | Pulse-width modulation | 16,049 |
| Rectification | ElectricPowerConversion | A conversion from alternating to direct current. | Rectifier | 14,210 |
| GalvanicCorrosion | Corrosion, ElectricalProcess | Corrosion driven by a current between two metals. | Galvanic corrosion | 14,191 |
| PulseCodeModulation | Modulation | Samples and quantizes an AnalogSignal into numbers. | Pulse-code modulation | 13,523 |
| ThermoelectricEffect | ElectricalProcess | A physical effect at the junction of two metals. | Thermoelectric effect | 13,312 |
| WindPowerGeneration | ElectricalPowerGeneration, OtherSourcePowerGeneration | SUMO already classes generation from non-fossil sources as OtherSourcePowerGeneration. | Wind power | 12,858 |
| FrequencyModulation | Modulation | Varies the carrier’s frequency. | Frequency modulation | 12,073 |
| AmplitudeModulation | Modulation | Varies the carrier’s strength. | Amplitude modulation | 10,809 |
| ElectricPowerTransmission | ElectricTransmission | Engineered bulk transfer of power, which an IntentionalProcess can be, unlike an ElectricalProcess. | Electric power transmission | 10,378 |
| Degaussing | Decreasing | Decreases an object’s residual magnetism. | Degaussing | 9,228 |
| ShortCircuit | ElectricTransmission | A current through a circuit by an unintended path. ElectricTransmission rather than ElectricalProcess, which is a NaturalProcess and so disjoint from the engineered flows it is grouped with. | Short circuit | 9,011 |
| RemoteSensing | Measuring | Measures an object from radiation, without contact. | Remote sensing | 8,429 |
| RegenerativeBraking | Braking, ElectricalPowerGeneration | Slows the vehicle and generates electricity that is stored. | Regenerative braking | 8,215 |
| JouleHeating | Heating, ElectricalProcess | The heat comes from a current, so it is both a Heating and an ElectricalProcess. | Joule heating | 7,943 |
| SignalQuantization | Encoding | Replaces each value by the nearest of a fixed set of numbers, keeping the information in a digital form. | Quantization (signal processing) | 7,541 |
| SignalSampling | Measuring | Measures a signal at equal intervals. | Sampling (signal processing) | 6,674 |
| Modulation | Encoding | Puts information onto a carrier wave; the carrier then represents it. Uses the generalized Encoding. | Modulation | 6,652 |
| ElectricityDistribution | ElectricTransmission | Engineered transfer from a substation to buildings. | Electric power distribution | 6,356 |
| Cogeneration | ElectricalPowerGeneration | Generation of electricity that also delivers the waste heat for use. | Cogeneration | 6,178 |
| VoltageSpike | ElectricTransmission | A brief over-voltage in the current reaching a device. | Voltage spike | 5,892 |
| ThermionicEmission | ElectricalProcess, Radiating | A physical effect in which a hot conductor gives off electrons, so it is also a Radiating. | Thermionic emission | 4,911 |
| PhaseModulation | Modulation | Shifts the carrier’s phase. | Phase modulation | 3,615 |
| AluminumSmelting | ChemicalDecomposition | Electrolysis splits alumina into aluminum and oxygen. | Aluminium smelting | 3,097 |
| Demodulation | Decoding | The reverse of Modulation: recovers the information from the carrier. | Demodulation | 2,604 |
| DynamicBraking | Braking | Slows the vehicle, but the electricity is burned off as heat, so it is not classed as power generation. | Dynamic braking | 2,561 |
| InductiveCoupling | ElectromagneticInduction | Induction in which the changing field of one coil drives a current in a second coil, as in a transformer or wireless charger. | Inductive coupling | 1,811 |
| ElectricPowerConversion | ElectricTransmission | A current through a converter that leaves in a different form. | Electric power conversion | 1,365 |

Considered and left out: radiation, fax, broadcasting, holography, data compression and similar entries that are not specifically electrical or are already in SUMO, and overvoltage and DC injection braking, which are near-duplicates of VoltageSpike and DynamicBraking.

## Second batch (2026-12-29)

The next 27 physical terms, chosen the same way as the first batch: the glossary was fetched again, each entry's article was ranked by its English Wikipedia page views over the 60 days to 2026-12-29 (so the figures are not directly comparable with the first batch's), and the entries SUMO already defines, by name, near-name, `termFormat` or documentation, were set aside. The terms are in the section of `ElectricalEngineering.kif` headed "Second batch".

| Term | Parents | Glossary entry | Views (60 days) |
|---|---|---|---|
| Phonograph | MediaAppliance | phonograph / record player | 84,182 |
| PhonographRecord | AudioDataStorageDevice | (helper for Phonograph) | – |
| FaradayCage | Device | Faraday shield | 38,839 |
| Balun | ElectricalComponent | balun | 28,934 |
| Supercomputer | Computer, StationaryArtifact | supercomputer | 28,653 |
| SystemOnAChip | IntegratedCircuit | system on a chip | 24,950 |
| DynamicRandomAccessMemory | ComputerMemory, IntegratedCircuit, ElectronicDataStorageDevice | dynamic random-access memory | 22,493 |
| Category6Cable | TwistedPairCable | Category 6 cable | 19,461 |
| Category5eCable | TwistedPairCable | Category 5e cable | 16,219 |
| OverheadCatenary | Cable | catenary | 15,378 |
| PlugInHybridVehicle | Automobile | plug-in hybrid | 13,734 |
| ElectricMultipleUnit | Train | electric multiple unit | 12,565 |
| Memristor | ElectricalComponent | memristor | 12,278 |
| Maser | Device | maser | 12,255 |
| VariableFrequencyDrive | ElectricDevice, ACPowerSource | variable-frequency drive | 12,126 |
| MagneticCoreMemory | ComputerMemory, ElectronicDataStorageDevice | magnetic core memory | 11,846 |
| Actuator | Device | actuator | 11,407 |
| DiodeBridge | Rectifier | diode bridge / bridge rectifier | 9,558 |
| SchmittTrigger | ElectricalCircuit | Schmitt trigger | 9,395 |
| MercuryArcRectifier | Rectifier | mercury-arc rectifier | 8,044 |
| WindFarm | PowerStation | wind farm | 7,516 |
| ElectronicControlUnit | Computer | electronic control unit | 5,931 |
| HBridge | ElectricalCircuit | H-bridge | 5,421 |
| MarxGenerator | ElectricalCircuit | Marx generator | 4,986 |
| HelmholtzCoil | ElectricalComponent | Helmholtz coil | 4,811 |
| SparkGapTransmitter | RadioTransmitter | spark-gap transmitter | 4,718 |
| FlybackConverter | DCToDCConverter | flyback converter | 4,581 |

**Reused rather than redefined.** Three high-ranked entries were already in SUMO: Blu-ray (64,405 views) is `BluRayDisc`, JFET (5,188) is `JfetTransistor`, and AC adapter (11,628) is `DevicePowerSupply`, whose documentation already describes a device that takes wall-outlet alternating current. MRI (45,797) was left for the medical files.

**ElectronicControlUnit and EngineControlModule.** `Cars.kif` already had `EngineControlModule`, the computer that controls a car's engine. The new `ElectronicControlUnit` is the general case, a computer in a vehicle that turns a `Sensor`'s signal into a signal to an `Actuator`, and `ElectricalEngineering.kif` now states `(subclass EngineControlModule ElectronicControlUnit)`, so every engine control module inherits the ECU rules.

**Definitions.** Every term has documentation with `&%` links, `termFormat`s, disjointness from its nearest neighbours where one exists (`Supercomputer` and `PortableComputer`, `Maser` and `Laser`, `Memristor` and `ResistorElement`, `MagneticCoreMemory` and `DynamicRandomAccessMemory`, `PhonographRecord` and `CompactDisc`, `OverheadCatenary` and `OverheadPowerLine`, `MercuryArcRectifier` and `SemiconductorComponent`), rules for what its documentation states, and a rule for its everyday human use, such as a person listening to a record, driving a plug-in hybrid on battery or fuel, or setting a fan's speed with a variable-frequency drive. A second pass over the documentation, sentence by sentence, narrowed several strings that said more than their rules. For example, "usually of plastic" had been asserted of every record, and "many times the voltage" was formalized only as more than twice.

**Claims not yet formalized** are listed in `ElectricalEngineering-unformalized.md`, grouped by reason. Some need a construct SUMO lacks: stimulated emission, full-wave rectification, a coil pair's common axis and uniform field, a Schmitt trigger holding its output, and balanced and unbalanced lines. Some are blocked on a missing term: a record's groove, and an H-bridge's layout. The rest were skipped for time: the flyback switch timing, the Marx generator's parallel-then-series topology, DRAM's charge leakage, and reading core memory.

**Tests.** `tests/ElectricalEngineering/ELE001`–`ELE023` are 23 ground test questions: the premises are stated about constants and the consequent is queried, so there is no top-level quantifier to mis-negate. The 19 positive questions all prove with the native prover in under 7 seconds each, and every one of their proofs descends from the negated conjecture, so none comes from contradictory axioms. The four negative controls (ELE003, ELE008, ELE013, ELE016) remove or change the key premise, and none of them proves: each run stops with a timeout. No `tq-batch` run across all provers was made.

**Audit.** See Audits.

## Third batch (2027-01-01)

The next 29 physical terms and one relation, chosen the same way: the glossary entries SUMO does not yet define, ranked by the English Wikipedia page views of each entry's article over the 60 days to 2026-12-29. The terms are in the section of `ElectricalEngineering.kif` headed "Third batch".

| Term | Parents | Glossary entry (article) | Views (60 days) |
|---|---|---|---|
| PhaseLockedLoop | ElectricalCircuit | phase-locked loop | 19,770 |
| LowPassFilter | FrequencyFilter | low-pass filter | 17,442 |
| TunedCircuit | ElectricalCircuit | tuned circuit (LC circuit) | 10,020 |
| MicroelectromechanicalSystem | ElectricDevice | microelectromechanical systems (MEMS) | 9,037 |
| BuckBoostConverter | DCToDCConverter | buck–boost converter | 7,583 |
| HighPassFilter | FrequencyFilter | high-pass filter | 6,592 |
| SolarMicroInverter | PowerInverter | solar micro-inverter (Solar inverter) | 6,434 |
| SuperheterodyneReceiver | RadioReceiver | superheterodyne receiver | 6,345 |
| BandPassFilter | FrequencyFilter | band-pass filter | 5,966 |
| TransientVoltageSuppressionDiode | Diode | Transil (transient-voltage-suppression diode) | 4,923 |
| Autorecloser | CircuitBreaker | autorecloser (Recloser) | 4,483 |
| CockcroftWaltonGenerator | ElectricalCircuit, DCPowerSource | Cockcroft–Walton generator | 4,382 |
| Gyrotron | VacuumTube | gyrotron | 4,072 |
| LitzWire | Wire | litz wire | 3,902 |
| TransformerOil | Oil, InsulatorSubstance | transformer oil | 3,898 |
| SpectrumAnalyzer | ElectricalMeter | spectrum analyzer | 3,833 |
| Choke | Inductor | choke | 3,482 |
| RogowskiCoil | WireCoil, MeasuringDevice | Rogowski coil | 3,456 |
| FlybackTransformer | ElectricalTransformer | flyback transformer | 3,394 |
| TravelingWaveTube | VacuumTube | traveling-wave tube | 3,348 |
| BandStopFilter | FrequencyFilter | band-stop (notch) filter | 3,271 |
| LinearVariableDifferentialTransformer | ElectricalTransformer, MeasuringDevice | linear variable differential transformer | 3,249 |
| ElectroDieselLocomotive | Locomotive | electro-diesel locomotive | 3,225 |
| WilliamsTube | CathodeRayTube, ComputerMemory, ElectronicDataStorageDevice | Williams tube | 3,192 |
| ChargePump | DCToDCConverter | charge pump | 3,101 |
| HomopolarMotor | DcMotor | homopolar motor | 3,096 |
| ReluctanceMotor | ElectricMotor | reluctance motor | 3,084 |
| WienBridgeOscillator | ElectronicOscillator | Wien bridge oscillator | 2,958 |
| MagnetWire | Wire | magnet wire | 1,928 |
| cutoffFrequency (relation) | – | (helper for the four filters) | – |

**Reused rather than redefined.** Three entries were already in SUMO under other names. "Filter" is `FrequencyFilter` (engineering.kif), now the parent of the four filter classes. "Voltage doubler" is `DoublerSinglePhaseRectifier`, which now has the `termFormat` "voltage doubler" and is linked to `CockcroftWaltonGenerator`, the many-stage form. "Choke" became a subclass of the existing `Inductor`, not a new coil class. `TunedCircuit` is linked to `RLCCircuit`, which is a model of a circuit, not a device. MRI is still left for the medical files.

**The cutoffFrequency relation.** The four filters are told apart by one new relation, `(cutoffFrequency ?FILTER ?FREQ)`, a quantity in `Hertz`. A low-pass or high-pass filter has one cutoff, and a band-pass or band-stop filter has two. Each filter has rules for both sides of its cutoff: on one side a signal leaves at the same frequency, and on the other it leaves with less power than it had. `LowPassFilter` is disjoint from `HighPassFilter`, and `BandPassFilter` from `BandStopFilter`. The rules say that a real filter weakens a signal, not that it blocks it.

**Definitions.** Every term has documentation with `&%` links, `termFormat`s, rules for what its documentation states, and, for devices, a rule for its everyday human use. Examples: a person listening to the bass through a loudspeaker, tuning a radio to a station, taking a photo with a phone's LED flash supplied by a charge pump, cooking on an induction cooker wound with litz wire, or washing clothes in a machine driven by a reluctance motor. Where a neighbour exists the terms are told apart by disjointness or by a rule:
* `ChargePump` has no `Inductor` part and is disjoint from `BuckBoostConverter`, which has one.
* `RogowskiCoil` has no iron part and is disjoint from `CurrentTransformer`.
* `HomopolarMotor` has no `Commutator`.
* `ReluctanceMotor`'s `Rotor` has no coil or magnet.
* `WilliamsTube` is disjoint from `MagneticCoreMemory`, which replaced it.
* `SolarMicroInverter` is connected to exactly one `SolarPanel`.

`WienBridgeOscillator` carries its frequency formula, 1/(2 `Pi` R C) `Hertz` for equal resistors and capacitors. `FlybackTransformer` delivers more than 10,000 volts. `Gyrotron` emits between 20 and 530 GHz. The documentation was then read again sentence by sentence against the rules.

**Claims not yet formalized** are listed under "Third batch" in `ElectricalEngineering-unformalized.md`. Some need a construct SUMO lacks: the phase of a signal, the shape of a waveform, a rate of change, one object encircling another, a loss or bandwidth measure, and what an `Image` plots. Some need a circuit-topology term (the Cockcroft–Walton ladder). The rest were skipped for time.

**WordNet.** Seven noun synsets now map to the new terms or to `FrequencyFilter` (see the WordNet tables). No synset exists for the other new terms, by `wnlookup.py` on 38 names and spellings.

**Left for a later batch.** Butterworth filter needs a vocabulary for the shape of a filter's response. PIN diode needs one for a diode's doped layers. Ferrite core needs a term for ferrite. The larger systems (HVAC, CNC machine, SCADA, embedded system) fit a separate batch.

**Tests.** `tests/ElectricalEngineering/ELE024`–`ELE054` are 31 ground test questions in the same style as the second batch's, with seven negative controls (ELE025, ELE027, ELE034, ELE036, ELE039, ELE043, ELE047). Each control removes or changes the key premise, and none of them proves. Of the 24 positive questions, 23 prove with the native prover in under 35 seconds each, and every proof descends from the negated conjecture. They need `--max-lits 64`: at the native prover's default cap on clause length, ELE028 and ELE053 give up, because the long antecedents of the filter and MEMS rules produce clauses longer than the cap. ELE033 (the Wien bridge frequency) proves only with Vampire's CASC portfolio (`--backend subprocess --vampire-portfolio`). The native prover gives up on it, and so does Vampire in its default mode. The tests found three prover limits, which are why some rules are tested less directly than planned:
* The TPTP translation for Vampire drops every rule whose content is inside a `hasPurpose` formula, and rejects a query with an arithmetic comparison or a numeric variable inside `hasPurpose` as an input error. The native prover keeps those rules, so they were tested natively.
* The native prover did not prove an `or` inside a queried conjunction, a number bound through `equal` in a query, or a comparison inside a queried `hasPurpose` formula. So there is no proving test for the weakening half of the filter rules and the `Choke` rule, for the rotor material of `ReluctanceMotor` (ELE048 tests its no-coil rule instead), or for the one-millimeter bound in `MicroelectromechanicalSystem` (ELE053 tests the circuit and the part's length).
* While being tested, the weakening rules were rewritten from `(hasPurpose ?FL (lessThan ?P2 ?P1))` to a purpose that some output have less power, and the band rules with an `or` in their antecedent were split into one rule for each side of the band.

**All provers (tq-batch, 2027-01-02).** The 31 tests were run with `tq-batch` (run 20270102-035841) on eight provers, with Sigma-rs's SInE selecting the axioms and 60 s per prover. No prover gave a wrong verdict or found a contradiction, and every prover answered all seven controls correctly. The table counts the tests each prover answered correctly ("native" is Sigma-rs's own prover, SUPr; THA-Vampire is the Vampire build with THF arithmetic).

| topic | tests | Vampire (embedded) | Vampire (subprocess) | E | native | cvc5 | iProver | Leo-III | THA-Vampire |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Filters | 4 | 1 | 1 | 1 | 3 | 2 | 1 | 1 | 4 |
| Oscillators, PLL, receiver | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 3 | 3 |
| Power electronics | 4 | 2 | 2 | 2 | 4 | 3 | 2 | 3 | 4 |
| Components and materials | 6 | 3 | 3 | 3 | 5 | 3 | 4 | 4 | 5 |
| Machines | 3 | 0 | 0 | 0 | 3 | 1 | 0 | 1 | 3 |
| Tubes | 2 | 1 | 1 | 1 | 2 | 1 | 1 | 2 | 2 |
| Protection | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 |
| Controls | 7 | 7 | 7 | 7 | 7 | 7 | 7 | 7 | 7 |
| **all** | **31** | **15** | **15** | **15** | **28** | **17** | **16** | **22** | **29** |

* THA-Vampire proved 22 of the 24 positive tests, each with a proof that uses the negated conjecture. The native prover proved 21, but it prints no proof, so they are unchecked. Leo-III proved 15; E closed each of those inside Leo-III, so they are also unchecked.
* Vampire and E proved 8 positive tests each. E reported 8 of the others CounterSatisfiable, as expected from the translation dropping the rules inside `hasPurpose`.
* ELE033 (Wien bridge) proved on no prover, because `tq-batch` does not pass `--vampire-portfolio`; ELE028 (band-pass) timed out on the native prover, because it does not pass `--max-lits 64`. Both prove with those options (see above).
* ELE044 (litz wire) ended in an error after 1.9 s, with an empty log, on the five provers Sigma-rs runs itself; iProver and Leo-III proved it. The same command run by hand on a copy of the same knowledge base proves it in 2.8 s, so the error came from the batch run, not the test.

**Audit.** See Audits.

## Existing SUMO terms reused (not redefined)

Transistor, BjtTransistor, FetTransistor, MosfetTransistor, Diode, ZenerDiode, LED, Thyristor, Capacitor, Inductor, ResistorElement, Terminal, Collector, Emitter, ElectricalComponent, SemiconductorComponent, ElectricalCircuit, ElectricalConductor, Amplifier, Rectifier, Relay, SwitchDevice, Transformer, ElectricalTransformer, Generator, Alternator, ElectricMotor, DcMotor, InductionMotor, Rotor, Stator, Battery, RechargeableBattery, DCPowerSource, ACPowerSource, PowerSource, Electromagnet, Magnet, Solenoid, Antenna, Transceiver, RadioReceiver, Microphone, Loudspeaker, Earphone, SolarPanel, Laser, Microwave, LightBulb, FluorescentLightBulb, IncandescentLightBulb, ElectricLightFixture, Cable, WireLine, Wire, WireCoil, TelephoneLine, ElectricalPlug, ElectricalOutlet, DevicePowerSupply, Charger, BimetalTemperatureSensor, TemperatureControl, Thermometer, Spark, Lightning, Windmill, Turbine, CPU, ComputerMemory, Telegraph, TelevisionSet, Radar, ElectrifiedRailway, ElectrifiedRailwayCar, ElectricTransmission, ElectricalSignalling, Electricity, ConductorSubstance, InsulatorSubstance

New rules were also added about four existing terms: every SemiconductorComponent is made of a SemiconductorSubstance; Silicon and Germanium are SemiconductorSubstances; every SolarPanel has at least two SolarCells; and every Microwave oven has a Magnetron.

## Later refinements

* **Diodes.** Diode's documentation no longer claims that every diode has a p–n junction. A new PNJunctionDiode holds that sense, with ZenerDiode, LED and LaserDiode under it and a silicon forward voltage drop of 0.5–0.8 V. SchottkyDiode is disjoint from it and has a drop below 0.5 V and a reverse recovery time below 10 ns, which is why it is typically part of a SwitchedModePowerSupply. Every Diode has an Anode and a Cathode. Two new relations, forwardVoltageDrop and reverseRecoveryTime, carry the figures.
* **Klystron.** A rule now states what the documentation says: a Klystron amplifies radio waves between 300 MHz and 300 GHz (microwaves).
* **Everyday human applications.** Fifty-eight device terms, Potentiometer and Rheostat among them, now say what people use them for, mostly as a typicalPart fact and a hasPurpose rule with a Human agent. For example, a Potentiometer is typically part of a volume control that a person turns.
* **Safety purposes.** Fuse and CircuitBreaker are SafetyDevices. In a Building, their purpose is to stop an overload that could cause a Fire; in a device, to keep an electrical fault from destroying it. SurgeProtector's purpose is to keep a surge, for example from Lightning, from damaging the electronics behind it.
* **Towers and poles.** TransmissionTower and UtilityPole are now told apart. A tower is made of Metal, has a metal Truss part (a new term: a Rigid triangle of LongAndThin members), and stands on four legs that each meet the ground and are not connected to one another. A pole is a single LongAndThin support: any two of its parts that meet the ground are connected.
* **Documentation links.** Every mention of a SUMO term in a documentation string is a &% hyperlink, and every link resolves.

## Problems found in existing SUMO

* **Turbine was an internal-combustion engine (fixed).** Cars.kif stated `(subclass Turbine InternalCombustionEngine)`, so every Windmill, WindTurbine and SteamTurbine was entailed to be an internal-combustion engine. Fixed: that line is replaced by a new GasTurbine class under Turbine and ContinuousCombustionEngine, with a rule saying fuel burns inside it and the gas turns its rotor. Cars.kif now also states `(disjoint Windmill InternalCombustionEngine)`, and ElectricalEngineering.kif states the same for SteamTurbine. The JetAirplane rule in NavalModeling.kif now requires a GasTurbine. The KB validates with no new diagnostics, and Windmill and SteamTurbine are now provably not internal-combustion engines.
* **Duplicate motor classes (fixed).** ElectricMotor (Mid-level-ontology.kif) and ElectricalMotor (engineering.kif) named the same concept. Fixed: ElectricalMotor is removed and merged into ElectricMotor, which keeps the WordNet mapping `electric_motor =`. ElectricMotor is now also a subclass of Motor, and has a new rule stating its documentation (its purpose is Motion that uses Electricity as a resource). DcMotor, InductionMotor, the Brushless rule and Cars.kif's EngineCranking rule now use ElectricMotor. The duplicate termFormats in domainEnglishFormat.kif (keeping the Chinese 電動機/电动机 as extra ElectricMotor labels) and the duplicate image in pictureList.kif are gone. The generated tests/TPTP/SUMOMILODomains.tff still mentions ElectricalMotor until it is regenerated.
* **Duplicate transformer labels (fixed).** Transformer (the generic multipole element, a sibling of Gyrator) and ElectricalTransformer (the electrical device) are different concepts, but both carried the label “transformer”, the same Chinese labels and the same photographs, and DevicePowerSupply required a generic Transformer part. Fixed: Transformer is now labelled “ideal transformer”, and its documentation explains that it covers any physical domain. Every electrical label and photograph now belongs only to ElectricalTransformer, and its Simplified Chinese label is now tagged with the correct language. DevicePowerSupply (ComputingBrands.kif) now requires an ElectricalTransformer. The ElectricalTransformer documentation no longer says it always has two coils, which excluded autotransformers. The voltage-ratio rule in Cars.kif used ?T as both the transformer and a time and did not require the coils to belong to it; it now does.
* **Alternator was only for vehicles (fixed).** Cars.kif defined Alternator only as a generator that is part of a vehicle, with no rules, while the glossary and WordNet use the word for any AC generator. Fixed: Alternator is now a Generator and an ACPowerSource, with a rule saying it has a Rotor and a WireCoil and that turning the rotor causes ElectricalPowerGeneration. The vehicle sense moved to a new VehicleAlternator subclass, with rules saying it is part of a Vehicle, has a Rectifier, is turned by the vehicle's Engine, charges the vehicle's Battery and supplies its other ElectricDevices. The typicalPart facts moved with it. The WordNet mapping `alternator =` now fits as it stands.
* **Empty or thin definitions (fixed).** ZenerDiode had the documentation string “ ” (a single space) and no rules. It now has documentation (a Diode with a breakdown voltage that conducts from its cathode to its anode, with the voltage across it then approximately that breakdown voltage) and a rule in engineering.kif that states exactly that using Terminal, and its Simplified Chinese label is now tagged with the correct language. FluorescentLightBulb did have documentation in Cars.kif (an earlier version of this report said it had none), but no rules. It now has a rule for the WordNet gloss: a Glass tube containing Mercury gas and a coating, where current through the mercury causes ultraviolet radiation, which causes the coating to emit visible light. Its exact duplicate FluorescentBulb (HouseholdAppliances.kif, unused) was merged into it. IncandescentBulb (HouseholdAppliances.kif) duplicated IncandescentLightBulb (Cars.kif) in the same way and has been merged into it. Its rule made the bulb the agent of the heating, which is ill-typed because a device is not an agent. It is rewritten on IncandescentLightBulb: a current through a Wire filament causes Heating, with the bulb as instrument, which causes visible light. Cars.kif also stated `(subclass LED LightBulb)` with the label “LED light”, which made every LED diode (an indicator on a circuit board, say) a light bulb and a household lighting appliance, and duplicated LedBulb. That line is removed. LedBulb (the LED lamp) now has the labels “LED bulb”, “LED light” and “LED lamp”, and a rule saying it has an LED whose current causes visible light. The LED diode now has a proper documentation sentence, its English label “LE d” is corrected to “light-emitting diode”, and it has two rules: its purpose is that current through it causes light, and the light's intensity is proportional to the current. LEDLightFixture is the fixture counterpart, like the Incandescent and Fluorescent pairs, so it was left as it is.
* **Encoding and Decoding were only for writing (fixed).** Merge.kif made Encoding and Decoding subclasses of Writing, so they needed an intentional CognitiveAgent and covered only making and breaking secret codes; a note in Media.kif already called this problematic. They are now ContentBearingProcesses with rules: an Encoding (or Decoding) turns a patient that contains some information into a different result that contains the same information. Their documentation covers ciphers, file formats and analog/digital conversion. AnalogToDigitalConverter is now the instrument of an Encoding of an AnalogSignal into a DigitalSignal, and DigitalToAnalogConverter of a Decoding the other way. ElectricalSignalling is an IntentionalProcess (through Signalling and Guiding), so the device signals in ElectricalEngineering.kif now use a new ElectricSignal (an ElectricTransmission and ContentBearingProcess), with AnalogSignal (continuous voltage) and DigitalSignal (two voltage levels representing a BinaryNumber) under it.
* **How the proofs were checked.** `sumo ask` treats free variables in a query as existential, so an unquantified check such as `(=&gt; (instance ?D LED) (instance ?D LightBulb))` proves vacuously as soon as anything is a light bulb. Every check behind these fixes was re-run with an explicit `forall`: all 18 expected consequences prove, and none of the three entailments the fixes removed (a WindTurbine being an internal-combustion engine, every Alternator being in a vehicle, an LED being a LightBulb) proves. Two long chains (BrushlessDCMotor to Machine, LedBulb to a Diode part) time out in the native prover, although each of their links proves.
* **Cable had to contain a WireLine (fixed).** Hotel.kif required every Cable to have a WireLine as a part, which left out fiber-optic cables. Fixed: the Cable rule and documentation now accept a WireLine or an OpticalFiber. OpticalFiber moved from ElectricalEngineering.kif to Mid-level-ontology.kif, next to Wire and WireLine, so that Hotel.kif does not depend on the new file. FiberOpticCable and SubmarineCommunicationsCable are now Cables. A fiber-optic cable is no longer required to contain a wire, while a CoaxialCable still is. GymEquipment.kif also used Cable for the steel rope of a CableMachine, a structural sense. That is now a separate class, StructuralCable (Mid-level-ontology.kif): a Rope and EngineeringComponent whose purpose is to pull an object or hold it up. It is disjoint from Cable (Hotel.kif), and CableMachine now uses it.
* **Microscope was only optical (fixed).** Microscope was a subclass of OpticalDevice, so an ElectronMicroscope could not be one. Fixed (Mid-level-ontology.kif): Microscope is now a Device with a rule saying its purpose is to produce an Image that represents an object placed in it. A new OpticalMicroscope (Microscope and OpticalDevice, with a Lens through which visible light passes) holds the optical sense, and ElectronMicroscope is now a Microscope. The magnification itself is in the documentation but not in the rule.
* **Brushless was a class, not an attribute (fixed).** engineering.kif declared `(subclass Brushless InternalAttribute)`, so `(attribute ?M Brushless)` was ill-typed. Fixed: Brushless is now `(instance Brushless InternalAttribute)`, and its rule reads `(attribute ?O Brushless)` directly. That rule now allows a Generator as well as an ElectricMotor, since brushless alternators exist, and its documentation says what “no brushes” means. ElectricalEngineering.kif adds that a Brushless thing has no CarbonBrush part, and BrushlessDCMotor now has the Brushless attribute. Nonlinear, Backlashless and Autonomous, in the same block, were declared the same way; they are now instances of InternalAttribute too, so `(attribute ?X Backlashless)` and the like type-check. Nothing used them as classes. Each now has real documentation and rules. <b>Nonlinear</b> applies to Equations and Models, which are abstract, so it is used with `property`: anything Nonlinear is a NonlinearEquation or refers to one, and every NonlinearEquation and NonlinearCircuit is Nonlinear. <b>Backlashless</b> applies to a GearTrain or Gearbox: whenever the rotation of one part causes the rotation of another, both begin at the same moment. Vampire proves this; the native prover times out on its equality. <b>Autonomous</b> applies to an AutonomousAgent that is the agent of some Process during which no Human guides it, following the existing AutonomousMobileRobot pattern. Brushless's own rule says it applies to motors and generators, while “no brushes” is formalized in ElectricalEngineering.kif through CarbonBrush.
* **Validation used the workspace copy.** ~/.sigmakee/KBs/Merge.kif (Nov 5) lacks `supports`, which ~/workspace/sumo/Merge.kif has. Validation was run against the workspace files.

## WordNet → SUMO mapping changes

File: `WordNetMappings/WordNetMappings30-noun.txt`. All of these changes are applied and pushed.

### Mappings that become equivalences (=) (102)

| Synset | Words | Current | Proposed |
|---|---|---|---|
| 14821248 | semiconductor, semiconducting_material | Substance+ | SemiconductorSubstance= |
| 03577090 | integrated_circuit, microcircuit | EngineeringComponent+ | IntegratedCircuit= |
| 03020034 | chip, microchip, silicon_chip | ComputerHardware+ | IntegratedCircuit= |
| 03760310 | microprocessor | EngineeringComponent+ | Microprocessor= |
| 04004210 | printed_circuit | EngineeringComponent+ | PrintedCircuitBoard= |
| 03197446 | analog-to-digital_converter, digitizer | Machine+ | AnalogToDigitalConverter= |
| 03195799 | digital-to-analog_converter | Machine+ | DigitalToAnalogConverter= |
| 04257986 | solar_cell, photovoltaic_cell | EngineeringComponent+ | SolarCell= |
| 02714315 | anode (electrode) | EngineeringComponent+ | Anode= |
| 02714535 | anode (terminal of a voltaic cell) | Terminal+ | Anode= |
| 02984699 | cathode (electrode) | EngineeringComponent+ | Cathode= |
| 02984937 | cathode (terminal of a voltaic cell) | Region+ | Cathode= |
| 04494204 | vacuum_tube, electron_tube, thermionic_valve | ElectricDevice+ | VacuumTube= |
| 02985137 | cathode-ray_tube, CRT | ComputerTerminal+ | CathodeRayTube= |
| 04484432 | triode | EngineeringComponent+ | Triode= |
| 03708962 | magnetron | EngineeringComponent+ | Magnetron= |
| 03622526 | klystron | Device+ | Klystron= |
| 03991646 | potentiometer, pot | EngineeringComponent+ | Potentiometer= |
| 04086794 | rheostat, variable_resistor | ResistorElement+ | Rheostat= |
| 04420206 | thermistor, thermal_resistor | EngineeringComponent+ | Thermistor= |
| 03407369 | fuse, electrical_fuse, safety_fuse | ElectricalComponent+ | Fuse= |
| 03034244 | circuit_breaker, breaker | EngineeringComponent+ | CircuitBreaker= |
| 04364160 | surge_suppressor, surge_protector, lightning_arrester | Device+ | SurgeProtector= |
| 02702989 | ammeter | Device+ | Ammeter= |
| 04541320 | voltmeter | Device+ | Voltmeter= |
| 03842986 | ohmmeter | Device+ | Ohmmeter= |
| 04564278 | wattmeter | Device+ | Wattmeter= |
| 03413264 | galvanometer | Device+ | Galvanometer= |
| 03272810 | electric_meter, power_meter | MeasuringDevice+ | ElectricityMeter= |
| 03857828 | oscilloscope, scope, CRO | ElectricDevice+ | Oscilloscope= |
| 04420720 | thermocouple | Thermometer+ | Thermocouple= |
| 04422875 | thermostat, thermoregulator | Device+ | Thermostat= |
| 02738271 | armature | Device+ | Armature= |
| 03078670 | commutator | SwitchDevice+ | Commutator= |
| 04241573 | slip_ring | EngineeringComponent+ | SlipRing= |
| 02908605 | brush (of a motor or generator) | EngineeringComponent+ | CarbonBrush= |
| 03260504 | dynamo | EngineeringComponent+ | Dynamo= |
| 04315444 | stepper, stepping_motor | Machine+ | StepperMotor= |
| 04375615 | synchronous_motor | ElectricMotor+ | SynchronousMotor= |
| 04591517 | wind_turbine | Machine+ | WindTurbine= |
| 04587404 | windmill, aerogenerator, wind_generator | Windmill= | WindTurbine= |
| 04587559 | windmill (a mill powered by the wind) | Machine+ | Windmill= |
| 04310604 | steam_turbine | Turbine+ | SteamTurbine= |
| 03582959 | inverter | Machine+ | PowerInverter= |
| 03857430 | oscillator | Device+ | ElectronicOscillator= |
| 03143754 | crystal_oscillator, quartz_oscillator | Device+ | CrystalOscillator= |
| 04414675 | Tesla_coil | ElectricalTransformer+ | TeslaCoil= |
| 03059366 | coaxial_cable, coax | Cable+ | CoaxialCable= |
| 03852031 | optical_fiber, glass_fiber | Device+ | OpticalFiber= |
| 03995265 | power_cord | Device+ | PowerCable= |
| 03997027 | power_system, power_grid, grid | Device+ | ElectricalGrid= |
| 03996655 | power_station, power_plant, powerhouse | StationaryArtifact+ | PowerStation= |
| 04348702 | substation | StationaryArtifact+ | ElectricalSubstation= |
| 04028581 | pylon, power_pylon | StationaryArtifact+ | TransmissionTower= |
| 04402449 | telephone_pole, telegraph_pole | Artifact+ | UtilityPole= |
| 04426184 | third_rail | Device+ | ThirdRail= |
| 02735361 | arc_lamp, arc_light | Device+ | ArcLamp= |
| 03750206 | mercury-vapor_lamp | Device+ | MercuryVaporLamp= |
| 03818343 | neon_lamp, neon_tube | Device+ | NeonLamp= |
| 03204134 | dipole, dipole_antenna | Device+ | DipoleAntenna= |
| 04610274 | yagi, Yagi_aerial | Device+ | YagiAntenna= |
| 04045085 | radio_transmitter | Device+ | RadioTransmitter= |
| 04472726 | transmitter, sender (set used to broadcast) | Device+ | RadioTransmitter= |
| 03917622 | permanent_magnet, static_magnet | Magnet+ | PermanentMagnet= |
| 03510244 | heat_sink | Device+ | HeatSink= |
| 03279508 | electron_microscope | MeasuringDevice+ | ElectronMicroscope= |
| 02963503 | cardiograph, electrocardiograph | Device+ | Electrocardiograph= |
| 03760671 | microscope | Microscope+ | Microscope= |
| 03667829 | light_microscope | Device+ | OpticalMicroscope= |
| 02933842 | cable (thick rope of twisted hemp or steel wire) | StationaryArtifact+ | StructuralCable= |
| 04487081 | trolleybus, trolley_coach | Bus+ | Trolleybus= |
| 01004775 | sampling | Measuring+ | SignalSampling= |
| 06281295 | modulation | Communication+ | Modulation= |
| 06281594 | amplitude_modulation, AM | Communication+ | AmplitudeModulation= |
| 06281721 | frequency_modulation, FM | Communication+ | FrequencyModulation= |
| 06281848 | phase_modulation, PM | TimeInterval+ | PhaseModulation= |
| 06282209 | demodulation | Communication+ | Demodulation= |
| 07308450 | spike | Radiating+ | VoltageSpike= |
| 07416308 | rectification | Process+ | Rectification= |
| 11468172 | induction, inductance | Radiating+ | ElectromagneticInduction= |
| 11491308 | piezoelectricity, piezoelectric_effect, piezo_effect | Radiating+ | PiezoelectricEffect= |
| 11526894 | wind_generation, wind_power | PowerGeneration+ | WindPowerGeneration= |
| 13460991 | demagnetization, demagnetisation | Radiating+ | Degaussing= |
| 13566928 | thermionic_emission, thermal_emission | Radiating+ | ThermionicEmission= |
| 03426574 | gas_turbine | Turbine= | GasTurbine= |
| 04492375 | truss | EngineeringComponent+ | Truss= |
| 11447319 | signal | Radiating+ | ElectricSignal= |
| 02678384 | actuator | EngineeringComponent+ | Actuator= |
| 03706415 | magnetic_core_memory, core_memory | ComputerMemory+ | MagneticCoreMemory= |
| 03724176 | maser | Amplifier+ | Maser= |
| 03924069 | phonograph_record, phonograph_recording, record, disk, disc, platter | AudioRecording+ | PhonographRecord= |
| 04064401 | record_player, phonograph | Machine+ | Phonograph= |
| 04269668 | spark_transmitter | RadioTransmitter+ | SparkGapTransmitter= |
| 04358117 | supercomputer | Computer+ | Supercomputer= |
| 03694196 | low-pass_filter | Machine+ | LowPassFilter= |
| 03519226 | high-pass_filter | Machine+ | HighPassFilter= |
| 03516996 | heterodyne_receiver, superheterodyne_receiver, superhet | RadioReceiver+ | SuperheterodyneReceiver= |
| 03024518 | choke, choke_coil, choking_coil | ElectricDevice+ | Choke= |
| 04080237 | resonator, resonant_circuit | ElectricalCircuit+ | TunedCircuit= |
| 04389637 | tank_circuit | ElectricalCircuit+ | TunedCircuit= |
| 03340009 | filter | Machine+ | FrequencyFilter= |
| 04586761 | wind_farm, wind_park, wind_energy_facility | PowerStation+ | WindFarm= |

### Other corrections

| Synset | Words | Current | Proposed | Why |
|---|---|---|---|---|
| 03033986 | circuit_board, circuit_card, board, card | EngineeringComponent+ | PrintedCircuitBoard+ | An expansion card is a kind of PCB, not the same concept. |
| 03106898 | cord, electric_cord | Device+ | PowerCable+ | A light household power cord is a kind of power cable. |
| 03082280 | compound_microscope | Device+ | OpticalMicroscope+ | A compound microscope is a kind of light microscope. |
| 03924978 | photoelectric_cell, photocell, electric_eye | EngineeringComponent+ | Transducer+ | Covers photodiodes and photoresistors alike; no single new term is equivalent. |
| 04315342 | step-down_transformer | DistributionTransformer+ | ElectricalTransformer+ | DistributionTransformer was undefined until now, and it is narrower than step-down transformer, so the + mapping points the wrong way. |
| 11514672 | thermoelectricity | Radiating+ | ThermoelectricEffect+ | Thermoelectricity is the electricity produced, so the effect subsumes it rather than equals it. |
| 13460129 | degaussing | Radiating+ | Degaussing+ | This synset is degaussing a ship’s hull, one kind of Degaussing. |
| 03321103 | fanjet, fan-jet, fanjet_engine, turbojet, turbojet_engine, turbofan, turbofan_engine | Machine+ | GasTurbine+ | A turbofan or turbojet is a kind of gas turbine. |
| 03434285 | generator | Machine+ | ElectronicOscillator+ | The electronic signal generator is a kind of ElectronicOscillator. |
| 03596285 | jet_engine | Machine+ | GasTurbine+ | A jet engine is a gas turbine. |
| 03452267 | gramophone, acoustic_gramophone | Device+ | Phonograph+ | The synset is the antique acoustic gramophone, one kind of Phonograph. |
| 04110439 | rotary_actuator, positioner | Device+ | Actuator+ | The disk-drive head positioner is one kind of Actuator. |

### Checked and left alone

| Synset | Words | Current | Note |
|---|---|---|---|
| 02924713 | busbar, bus | Busbar= | Already mapped to Busbar, which no SUMO file defined; ElectricalEngineering.kif now defines it. |
| 11511523 | discharge, spark, arc, electric_arc | Spark= | Keep as it is. The synset mixes spark, arc and discharge, and its gloss (conduction through a gas) is the general Spark, so it is not equivalent to ElectricArc. |
| 14291823 | electric_shock (trauma) | Injuring+ | Keep as it is. It names the injury, while ElectricShock is the current through the body, which need not injure. |
| 04540397 | voltage_regulator | ElectricalTransformer+ | Keep as it is. WordNet glosses it as an adjustable-ratio transformer, which is not the electronic VoltageRegulator defined here. |
| 03995535 | power_line, power_cable | Cable+ | Keep as it is. The synset is ambiguous between OverheadPowerLine and PowerCable. |
| 03458552 | grid, control_grid | EngineeringComponent+ | Could become Terminal+ (the triode's control grid is a Terminal). |

## Conventions used in the axioms

* `(measure ?T (MeasureFn ?N Ampere|Volt|Watt|Hertz))` on an ElectricTransmission gives its current, voltage, power or frequency.
* `(measure ?O (MeasureFn ?N Volt|Ohm))` on an Object gives the voltage across it or its resistance.
* The meters follow Merge's Measuring pattern: the purpose is a Measuring with the meter as instrument, at whose end the agent `knows` the measure in the right unit.
* KIF follows the Merge.kif layout. Free variables inside an existential are scoped with an explicit `forall` where a constant (such as a step angle or a ratio) must not depend on them.

## Audits

* `sumo audit` checked every rule and fact in the file against all of SUMO, once with the native prover (10 s per check) and once with Vampire (30 s per check). The 417 sentences of the file as of f9ae704b were audited on 2026-12-20, and the 81 checkable sentences added since (Truss, the tower and pole rules, and the 30 processes) on 2026-12-23. Neither prover found a contradiction, but nearly every check hit its time limit, so this does not prove the file consistent. One Vampire result of “Unknown” (on the VacuumTube rule) was reported as a contradiction with no axioms; a rerun at 120 s found none.
* The 100 checkable sentences of the second batch were audited on 2026-12-29 in the same way, split into their own file on top of the rest of SUMO. Neither prover found a contradiction. Vampire found 8 of the 100 neighbourhoods consistent; every other check, all 100 native and 92 Vampire, hit its time limit, so again this does not prove the file consistent.
* The 122 checkable sentences of the third batch were audited on 2027-01-01 in the same way, with 30 s per check for both provers. Neither prover found a contradiction. Vampire found 5 of the 122 neighbourhoods consistent; every other check, all 122 native and 117 Vampire, hit its time limit, so this does not prove the file consistent either.

## Not done

* A few defining features have no SUMO vocabulary and were left out of both the documentation and the axioms: the twist of a twisted pair, the latching of an SCR, and the stability of a crystal oscillator.
