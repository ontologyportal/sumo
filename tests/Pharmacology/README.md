# Pharmacology tests

> **Disclaimer.** This information is provided for general educational and
> informational purposes only and does not constitute medical advice,
> diagnosis, or treatment. It is not a substitute for professional clinical
> judgment or an evaluation by a qualified healthcare provider who knows your
> medical history. Always seek the advice of a physician or other qualified
> health professional with any questions about a medical condition, and never
> disregard or delay seeking professional care because of something you have
> read here.

One hundred test questions for `Pharmacology.kif`, the SUMO ontology of
medicines, their biochemistry and their interactions. Like COLREG and ROE,
the suite has its own directory so it can be run with its own ontology.

Each test names its knowledge base with `(file F)` lines: `Merge.kif`,
`Mid-level-ontology.kif`, `Medicine.kif`, `WMD.kif`, `VirusProteinAndCellPart.kif`,
`Food.kif`, `emotion.kif` and `Pharmacology.kif`.

| Tests | Topic | What the prover must establish |
| --- | --- | --- |
| PHA001-PHA018 | chemistry | functional groups, compound classes, organic reactions |
| PHA019-PHA051 | pathways | glycolysis, the Krebs cycle, oxidative phosphorylation, fermentation, gluconeogenesis, beta oxidation, the urea cycle, the pentose phosphate pathway, cholesterol, prostaglandin and ethanol metabolism, the vitamin K cycle |
| PHA052-PHA057 | enzymes | enzyme classes and what they catalyze |
| PHA058-PHA066 | pharmacokinetics | administration, absorption, metabolism, excretion, prodrugs |
| PHA067-PHA076 | pharmacodynamics | inhibition, hindered pathways, receptor agonists and antagonists |
| PHA077-PHA082 | labels | adverse effects, boxed warnings, contraindications |
| PHA083-PHA100 | interactions | interactions derived from enzymes and receptors, severities; PHA099 and PHA100 must *not* prove |

```bash
sumo -f Merge.kif -f Mid-level-ontology.kif -f Medicine.kif -f WMD.kif \
  -f VirusProteinAndCellPart.kif -f Food.kif -f emotion.kif \
  -f Pharmacology.kif test tests/Pharmacology
```
