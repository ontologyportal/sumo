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
| MDC049-MDC060 | definitions | the rules written for the terms that had none: the three routes of transmission that only had a `subAttribute`, `Pathogen`, the toxins, `Scarring`, `BodyLouse` and `Shigella` |
| MDC061-MDC067 | chapterB | the helminth framework, shingles as reactivation, the skin eruption, and the corrected cause of valley fever |

Seven are negative controls that must not prove: MDC020 (cholera is not
vector-borne), MDC021 (cholera is not a viral disease), MDC031 (yaws is not
passed from mother to child), MDC038 (Creutzfeldt-Jakob disease has no
pathogen), MDC039 (Lyme disease has no toxin), MDC047 (nothing is mapped to
A04) and MDC059 (a food-borne disease need not have come from excrement, which
is what keeps the routes apart).

**Higher-order axioms are in the file and will not appear in FOF or TFF proofs.**
`holdsDuring` is dropped by those translations, so the axioms that say a sequela
follows its disease, that shingles follows chickenpox, and that panencephalitis
follows measles are present in the ontology and absent from any proof fed by
them. No test asserts them; a test that did would fail for a reason that is not
about the content.

**MDC007 is fragile.** It asks that a vector carries the pathogen of the disease
it carries, of every disease having both a `diseaseVector` and a
`diseasePathogen`, so its cost grows with the number of such diseases. It proved
in 3 seconds under Vampire, stopped closing within two minutes once chapter B
added `Onchocerciasis` and `Filariasis`, and closes again in 26 seconds now that
the rest of the chapter is in. Nothing is wrong with the axiom or the content:
bisecting the rules cleared every one of them. Treat its timing as unstable, and
prefer MDC060's shape -- the same claim about one named disease, 2.5 seconds --
for a framework claim asked of a growing set.

**Pick the backend per test; neither dominates.** MDC064 proves on the native
backend in 7 seconds and does not close under Vampire. MDC065 is the reverse:
Vampire proves it in 7 seconds and the native backend times out. MDC062, the
negative control, is confirmed on the native backend at 60 seconds. If a test
fails, try the other backend before concluding anything.

45 of the 67 prove with the native backend. Of the 22 it does not close, 20
prove with the embedded Vampire, so run that backend before concluding anything
from a native failure:

```bash
sumo -f Merge.kif -f Mid-level-ontology.kif -f Anatomy.kif -f Medicine.kif \
  -f WMD.kif -f MedicalConditions.kif test --backend embedded tests/MedicalConditions
```

The four route tests MDC049-MDC052 are the slow ones: each asks for the large
existential a route axiom introduces, and only Vampire closes them.

The definition rules are not free. The native run of this suite went from 146
seconds for 48 tests to 653 seconds for 59 when they were added. One of them, an
earlier form of the RespiratoryDropletTransmission axiom, cost MDC007 its proof
outright -- 3 seconds to over 4 minutes under Vampire -- and the conjunct
responsible was the disequality saying the organism that breathed the pathogen
out is not the one that breathed it in. It was dropped; the term's documentation
says so. Re-run MDC007 after touching any axiom that concludes or triggers on
`located`.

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
