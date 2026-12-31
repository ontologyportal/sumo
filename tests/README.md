# SUMO inference tests

Choose a directory for the reasoning you want to exercise. Each test has one
home, based on its main inference. For example, TQG25 uses the four seasons
to test elimination by partition. It belongs in `Partitions`. TQG46 through
TQG49 exercise row variables and belong in `RowVariables`.

A directory can contain tests from several ontologies. Load the files each
case needs before running it. The original filenames identify the source
series, and the category inside each test is unchanged.

## Find and run tests

From the SUMO checkout, use Bash to find an individual test, run a case, or
run a whole directory.

```bash
find tests -name 'TQG8.kif.tq'
sumo test tests/Partitions/TQG25.kif.tq
sumo test tests/Arithmetic/*.kif.tq
sumo test tests/COLREG/*.kif.tq
sumo test tests/ROE/*.kif.tq
```

## Reasoning families

| Directory | What the prover must establish |
| --- | --- |
| Arithmetic | Evaluate operations or distinguish numeric values |
| Attributes | Detect incompatible properties |
| Capabilities | Infer what an individual or class can do |
| CaseAnalysis | Derive the same conclusion from alternative premises |
| Chaining | Chain several SUMO rules, such as parent, ancestor and location rules, to reach a conclusion no single rule gives. CH13 is a control on the knowledge base rather than on the rules: it is a two-rule chain that closes here in about a second and does not close at all once MedicalConditions.kif is loaded, which is where that file's MDC641 limitation comes from |
| Classification | Apply inheritance, disjointness and classification rules |
| Combined | Combine modal, temporal and spatial reasoning in one proof; THA-Vampire typically needs a few minutes and the other provers do not prove them |
| Constraints | Check prerequisites and feasibility |
| [DateTime](DateTime/README.md) | Compute calendar dates and solve scheduling problems |
| Deontic | Determine permissions, obligations and policy compliance |
| Equality | Use identity or uniqueness |
| HigherOrder | Reason about a class defined by a formula |
| Lists | Infer properties of lists and evaluate list functions |
| Measurements | Convert units or check bounds |
| Modals | Reason about knowledge, belief, likelihood, necessity and possibility |
| Partitions | Infer consequences of decomposing a class |
| PartWhole | Propagate containment and component relationships |
| Quantification | Establish existence or apply a universal statement |
| Relations | Apply transitivity, asymmetry or implications between relations |
| RowVariables | Apply rules to varying numbers of arguments |
| [Spatial](Spatial/README.md) | Infer position, contact, containment and relative motion |
| Temporal | Reason about time intervals |

## Find a source suite

[COLREG](COLREG/README.md) and [ROE](ROE/README.md) each have a single
directory so you can run the suite with its own ontology. Only DateTime
uses nested inference test directories. Its variants separate calendar
calculations from scenario reasoning.

[WinogradSchema](WinogradSchema) and [WinoGrande](WinoGrande) hold the
Winograd Schema Challenge (WSC285) and WinoGrande sentences formalized with
[WinogradTerms.kif](../WinogradTerms.kif) and
[WinogradBackground.kif](../WinogradBackground.kif): 281 and 498 tests, each
with a `_control` twin that asks for the wrong candidate and must not be
proved (`(answer no)`).  They are generated, with their source formalizations
and reports, in [apease/winograd](https://github.com/apease/winograd); edit
them there, not here.

For other series, use a pattern such as `find tests -name 'Astronomy_*.kif.tq'`.
Historical TQG notes are in [docs/tq_notes.txt](docs/tq_notes.txt).
TPTP and TQSP contain separate prover resources.

## Scenario tests from shauns-tq-tests

The 227 cases imported from commit `4e303ac4` retain their original identifiers
and are grouped by reasoning type. For example, `ARI001_1` is in Arithmetic
and `SYN002+1` is in Classification. Quote paths containing `^` or `+` when
passing them to tools that interpret those characters.

The GEG cases reference [full.sources](axiom-sets/full.sources). Each path
is relative to the repository root. For the flight and logistics cases
CSR029 through CSR040, load [VehicleTransportation.kif](../VehicleTransportation.kif)
with the supporting ontology files. For example, from the SUMO checkout in Bash:

```bash
db=$(mktemp -d)/flight.lmdb
sumo --db "$db" -f Merge.kif -f Mid-level-ontology.kif -f Transportation.kif \
  -f NavalModeling.kif -f VehicleTransportation.kif -f WorldAirports.kif \
  test tests/Constraints/CSR{029,03?,040}_1.kif.tq
```
