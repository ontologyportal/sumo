# Medical condition tests

> **Disclaimer.** This information is provided for general educational and
> informational purposes only and does not constitute medical advice,
> diagnosis, or treatment. It is not a substitute for professional clinical
> judgment or an evaluation by a qualified healthcare provider who knows your
> medical history. Always seek the advice of a physician or other qualified
> health professional with any questions about a medical condition, and never
> disregard or delay seeking professional care because of something you have
> read here.

Test questions for `MedicalConditions.kif`, the SUMO ontology of medical
conditions built from ICD-10-CM. Like COLREG, ROE and Pharmacology, the suite
has its own directory so it can be run with its own ontology.

Each test names its knowledge base with `(file F)` lines: `Merge.kif`,
`Mid-level-ontology.kif`, `Anatomy.kif`, `Medicine.kif`, `WMD.kif` and
`MedicalConditions.kif`.

| Tests | Topic | What the prover must establish |
| --- | --- | --- |
| MDC001-MDC012 | framework | that the general axioms on `diseasePathogen`, `diseaseSite`, `diseaseProcess`, `diseaseVector`, `diseaseToxin` and each route of `diseaseTransmission` do the work, so a condition needs only facts |
| MDC013-MDC021 | cholera | the worked example: five facts about cholera entail the organism's presence, the damaged organ, the swallowing, the toxin and the diarrhea |
| MDC022-MDC028 | site and cause | that a site is not a disease: amebic abscess of the liver and of the lung are one condition, pulmonary tuberculosis is tuberculosis, pinta damages nothing but the skin |
| MDC029-MDC034 | transmission | sexual, vertical, vector-borne, animal-bite and airborne routes |
| MDC035-MDC046 | conditions | polio and the motor neurons, the two kinds of paralysis, prion disease, cat-scratch disease, sepsis, meningitis, abscesses |
| MDC047-MDC048 | coding | that a residual ICD-10 category is mapped to no term, and that cholera is A00 |

Six are negative controls that must not prove: MDC020 (cholera is not
vector-borne), MDC021 (cholera is not a viral disease), MDC031 (yaws is not
passed from mother to child), MDC038 (Creutzfeldt-Jakob disease has no
pathogen), MDC039 (Lyme disease has no toxin) and MDC047 (nothing is mapped to
A04).

34 of the 48 prove with the native backend. Of the 14 it does not close, 12
prove with the embedded Vampire in about a second each, so run that backend
before concluding anything from a native failure:

```bash
sumo -f Merge.kif -f Mid-level-ontology.kif -f Anatomy.kif -f Medicine.kif \
  -f WMD.kif -f MedicalConditions.kif test --backend embedded tests/MedicalConditions
```

MDC017 and MDC046 do not close in any prover tried, although each needs a single
resolution step against an axiom asserted in the file. Both ask for an
existential whose witness is typed only by membership of a heavily axiomatized
process class.

```bash
sumo -f Merge.kif -f Mid-level-ontology.kif -f Anatomy.kif -f Medicine.kif \
  -f WMD.kif -f MedicalConditions.kif test tests/MedicalConditions
```

`gen_tqs.py` in `~/workspace/Medicine/tools/` regenerates the `.kif.tq` files.
It does not write this README.
