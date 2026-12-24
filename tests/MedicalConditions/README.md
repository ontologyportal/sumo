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
| MDC068-MDC087 | chapterC | the neoplasm framework: that a condition needs only a `diseaseNeoplasm` and a `diseaseSite`, that a neoplasm is a population that divided, that a leukemia is a neoplasm and not a `Tumor`, that `neoplasmOrigin` puts the right cell in the growth, the viruses that cause cancer, and the secondary growth defined by `Metastasizing` |
| MDC088-MDC107 | chapterD | the third behaviour of a growth: that a carcinoma in situ is confined to its epithelium, seeds nothing and is not a carcinoma; the benign growths and the cells they come from; and then the relations of ICD-10 chapter III, which say what a condition consists in lacking -- less of a substance than a well person has, fewer of a cell, or a gene got from a parent |

Twelve are negative controls that must not prove: MDC020 (cholera is not
vector-borne), MDC021 (cholera is not a viral disease), MDC031 (yaws is not
passed from mother to child), MDC038 (Creutzfeldt-Jakob disease has no
pathogen), MDC039 (Lyme disease has no toxin), MDC047 (nothing is mapped to
A04), MDC059 (a food-borne disease need not have come from excrement, which
is what keeps the routes apart), MDC082 (nothing is mapped to C80), MDC083
(a melanoma is not a carcinoma), MDC090 (a carcinoma in situ of the breast is
not a cancer), MDC097 (nothing is mapped to D49) and MDC107 (sarcoidosis has
no pathogen).

A negative control checks that nothing in the knowledge base asserts the
claim. It never establishes the negative itself: no open-world prover can do
that, and a test that asks one to is a defect in the test. MDC085 was written
that way and corrected.

**Higher-order axioms are in the file and will not appear in FOF or TFF proofs.**
`holdsDuring` is dropped by those translations, so the axioms that say a sequela
follows its disease, that shingles follows chickenpox, that panencephalitis
follows measles, that a carcinogen was taken in at an earlier time
(`diseaseCarcinogen`) and that a herpesvirus stays in a living host are present
in the ontology and absent from any proof fed by them. No test asserts them;
MDC079 and MDC087 ask only for the facts those axioms act on, and say so in
their own derivation notes. A test that asked for the consequence would fail
for a reason that is not about the content.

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

The 20 chapter C tests split the same way: 11 prove natively, seven more under
Vampire (MDC068 1.1s, MDC069 2.0s, MDC074 3.5s, MDC075 2.4s, MDC078 0.7s,
MDC080 0.7s, MDC085 0.6s), and two close in neither.

Chapter D is the sharpest split of the four. Eight of its 20 prove natively,
and the other twelve do not time out: the native backend gives up after four to
twenty seconds. Eleven of those twelve then prove under Vampire in **under
three quarters of a second each**, which is as plain a statement as this suite
makes that a native failure says nothing about the content.

64 of the 107 prove with the native backend. Of the 43 it does not close, 38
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

**Chapter D's tests load eight files, not six.** `Gene` is declared in
`VirusProteinAndCellPart.kif` and `ClottingFactor` in `Pharmacology.kif`, both
of which chapter D depends on, so MDC088-MDC107 name those two files as well.
The extra files are not what makes those tests hard: two of the native
failures were rerun against the old six-file knowledge base and failed
identically.

**The embedded backend does not honour `(time 60)`.** The native backend stops
at the limit the test file names and reports a timeout; the embedded Vampire
runs unbounded. A chapter C run of nine tests proved four in under nine seconds
and then sat on the fifth for ten hours. Run the embedded backend one test at a
time under an external wall-clock cap, or a single hard query will hide every
result behind it:

```bash
for t in MDC076 MDC077; do
  timeout -s KILL 300 sumo -f Merge.kif -f Mid-level-ontology.kif -f Anatomy.kif \
    -f Medicine.kif -f WMD.kif -f MedicalConditions.kif test --backend embedded dir/$t
done
```

Five tests do not close in any prover tried. MDC017 and MDC046 each need a
single resolution step against an axiom asserted in the file; both ask for an
existential whose witness is typed only by membership of a heavily axiomatized
process class. MDC076 and MDC077 ask the `neoplasmOrigin` claim of every
`Carcinoma` and every `Adenocarcinoma`, which needs a class variable
instantiated in `instance` position over a universally quantified set -- the
shape that MDC007 and MDC064 also stall on. MDC085 is the same claim asked of
one named condition, and proves in 0.6 seconds; the universal pair is kept
because the claim is the one worth asking, and what it records is a limit of the
provers, not of the content.

MDC105 is the fifth, and it was expected. It asks the general axiom of
`diseaseCytopenia`, which counts the cells in equal volumes of blood with
`CardinalityFn` over a `KappaFn`; the second argument of `KappaFn` is a
`Formula`, so the axiom is higher-order and a translation to first-order logic
need not carry it. It is in the file because it is what the condition consists
in, and the test is in the suite to record that no prover here reaches it.

```bash
sumo -f Merge.kif -f Mid-level-ontology.kif -f Anatomy.kif -f Medicine.kif \
  -f WMD.kif -f MedicalConditions.kif test tests/MedicalConditions
```

`gen_tqs.py` in `~/workspace/Medicine/tools/` regenerates the `.kif.tq` files.
It does not write this README.
