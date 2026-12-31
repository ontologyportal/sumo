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

Each test names its knowledge base with `(file F)` lines. MDC001-MDC087 name
six files: `Merge.kif`, `Mid-level-ontology.kif`, `Anatomy.kif`,
`Medicine.kif`, `WMD.kif` and `MedicalConditions.kif`. MDC088 onwards name
eight, adding `VirusProteinAndCellPart.kif`, which declares `Gene` and
`Lipoprotein`, and `Pharmacology.kif`, which declares `ClottingFactor` and
`Hypercholesterolemia`. The two extra files are not what makes those tests
hard: two chapter D failures were rerun against the old six-file knowledge
base and failed identically. MDC128 onwards name nine, adding `emotion.kif`,
which declares `Depression` and the `EmotionalState`s -- `Sadness`, `Fear`,
`Anxiety`, `Worry`, `Euphoria` -- that the mood and anxiety disorders of
ICD-10 chapter V are about. Chapter VI keeps the same nine: it needs nothing
further of its own, and it needs `emotion.kif` only because
`MedicalConditions.kif` as a whole now refers to what is in it.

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
| MDC108-MDC127 | chapterE | that a condition of a gland is one fact: the ternary `diseaseHyposecretion` and `diseaseHypersecretion` entail the gland, the hormone and the comparison; that `diseaseDysregulation` declines to say which direction; that one `diseaseEnzymeDefect` fact yields both the substrate piling up and the product running out, so that what phenylketonuria leaves short is what albinism has too much of; and that chapter III's `diseaseGene` carries cystic fibrosis unchanged |
| MDC128-MDC147 | chapterF | that a mental disorder needed almost no new machinery: `PsychologicalDysfunction` is already a `DiseaseOrSyndrome` in `Merge.kif`, so the relations of chapters I to IV apply to it unchanged, and `(ImpairmentFn Remembering)` was already what a dementia consists in. Also the two relations that were needed -- `diseaseSubstance` for the ten substance blocks, `diseaseEmotion` for the moods -- the delusion that is believed rather than perceived, the delusion that is shared with another person, and a regression test for a quantifier bug in `Mid-level-ontology.kif` |
| MDC148-MDC167 | chapterG | mostly that the earlier chapters carry this one: `AmyloidDeposit` from chapter IV puts amyloid in an Alzheimer brain, `Dementia` from chapter V gives it memory loss, `diseaseGene` from chapter III makes Huntington's inherited, `diseaseSequela` from chapter I links postpolio syndrome back to B91, `diseaseToxin` from chapter I carries a toxic encephalopathy with no organism, and `Paralysis` from chapter I carries cerebral palsy. Also the one new relation, `diseaseLocalDeficiency`, which is `diseaseDeficiency` moved off the blood |
| MDC168-MDC173 | documentation | claims that were in a documentation string and in no axiom: the fish tapeworm taking vitamin B12 out of its host and being the only tapeworm that does, the vitamin's part in making a red blood cell, where a tapeworm lives, and the antibody of an acquired hemolytic anemia |
| MDC174-MDC176 | sequela | that what a disease leaves behind is named by `diseaseSequela` on the disease and not by a term for the ICD category: `(ScarFn Lung)` is located in a lung, whatever a disease leaves is damage, and trachoma's residue is a scar in the conjunctiva |
| MDC177-MDC188 | chapterH | the eye and the ear: conditions stated by an absence (a lens that is not `Transparent`, a retina not `connected` to its choroid), `ScarFn` carrying corneal opacity and the scar trachoma leaves, an inflammation category mapped to the `Inflammation` class itself, and `Blind` and `Deaf` -- which SUMO already had as `Disability` instances |
| MDC189-MDC196 | inflammationFn | that an inflammation of a named part is stated with `InflammationFn`, which `Mid-level-ontology.kif` defines for exactly that and which seventeen classes in this file were not using: that a keratitis is an inflammation of a cornea, that mumps and a stye inflame the patient's own gland, that an intracranial thrombophlebitis inflames and clots one vein, and -- through the axiom the function was missing -- that SUMO's own `Pneumonia` and `Pyelonephritis` put their inflammation in the lung and the kidney |
| MDC197-MDC216 | chapterI | the circulatory system, and the one mechanism the whole chapter rests on: that an `Infarction` is an `Ischemia` that kills, so the dead heart muscle of I21, the dead brain of I63 and the gangrene of I96 are one thing in three places. Also the two new relations -- `diseaseOcclusion` for a vessel that nothing passes along and `diseaseStenosis` for one merely narrowed -- a heart valve placed by the direction of the flow through it rather than by a part-whole fact, and the combination category I11 stated as a plain implication to `HighBloodPressure`, which `Mid-level-ontology.kif` had already defined against 140/90 |
| MDC217-MDC236 | chapterJ | the respiratory system, the ICD-10 letter code with the most ready-made terms: twelve categories needed none. The one new relation, `diseaseInhalant`, for the block defined by what was breathed -- `diseaseToxin` cannot carry it, because silica and coal dust are inert and poison nothing, which is exactly why they are dangerous. Also the difference between a pneumoconiosis and a hypersensitivity (the first needs no previous exposure and the second does), the epiglottis mechanism that J05 and J69 are both failures of, and a regression test for two defects in `Mid-level-ontology.kif` |
| MDC237-MDC256 | chapterK | the digestive system, the chapter built out of holes: an ulcer is a hole through a lining, a fistula is a hole that has joined two places that were never joined, a hernia is a hole in a wall with the gut coming through it. Four of its five new relations are about holes and the fifth is about stones. Also `diseaseObstruction`, which generalises chapter IX's `diseaseOcclusion` -- that relation's axiom denies only that blood flows along the vessel, which of a blocked gut is true and empty, so `diseaseOcclusion` was declared a `subrelation` of the general one, which is what it always was -- and `diseaseCalculus`, whose whole content is that the stone is *not* a part of the organism, which is the only thing that tells a stone from a growth |
| MDC257-MDC276 | chapterL | the skin, and the ICD-10 letter code that reuses the most: the pressure ulcer of L89, its largest category at 207 codes, is chapter XI's `diseaseUlceration` caused by chapter IX's `Ischemia`; the vitiligo of L80 is chapter III's `diseaseCytopenia` with SUMO's own `Melanocyte` as the cell; the hyperhidrosis of L74 is chapter IV's `diseaseHypersecretion`; and the acne of L70 is `diseaseObstruction`, once the hair follicle is declared the tube with one way out that it is. Its two new relations are `diseaseContactant`, which completes the set with `diseaseSubstance` (what was swallowed) and `diseaseInhalant` (what was breathed), and `diseaseAutoantibody`, which says what the body is attacking in itself -- the only thing that distinguishes pemphigus from pemphigoid, and what decides which layer the blister forms in |
| MDC277-MDC296 | chapterM | the musculoskeletal system, ICD-10's largest ICD-10 letter code at 6,687 codes and one of its smallest in content: M84 alone is 928 codes for the single fact that the bone and not the force is what was abnormal. Four new relations, each for a mechanism no earlier ICD-10 letter code had -- `diseaseFragility` for the part that breaks under a load it should bear, which supplies the consequence SUMO's `Fragile` has documentation for and no axiom; `diseaseDeformity` for the categories where an abnormal shape is not a sign of the disease but is the disease; `diseaseEctopicTissue` for tissue of one kind forming where another belongs, which is the whole of M61's 154 codes; and `diseaseFusion` for the two bones that should move on each other and no longer do. Also the reuse that carried most of the ICD-10 letter code: chapter XI's `diseaseCalculus` says gout exactly, a joint full of urate being the same fact as a gallbladder full of stone; chapter VI's `diseaseLocalDeficiency` says osteoarthritis exactly, as cartilage missing from a joint; chapter XI's `diseaseHerniation` says the slipped disc; and chapter XII's `diseaseAutoantibody` carries the whole of M30-M36. And `TendonStructure`, added because `Tendon` is a `Tissue` and `Merge.kif` makes `CorpuscularObject` and `Substance` disjoint, so a tendon could not be both the stuff and the cord |
| MDC297-MDC316 | chapterN | the genitourinary system, and the inverse of the ICD-10 letter code before it: 85 categories over 838 codes, where chapter XIII had 79 over 6,687. The organs are paired but the diseases are of the system, so nothing multiplies by side and what is left is content. Its two new relations are `diseaseEctopicSubstance`, the companion of chapter XIII's `diseaseEctopicTissue` for a substance in a fluid it has no business in -- which is the whole of how N00-N08 are sorted, by which molecule has crossed the filter -- and `diseaseProlapse`, for an organ descended out of its place, which neither `diseaseHerniation` (nothing came through a wall) nor `diseaseDeformity` (nothing changed shape) could say. Mostly, though, this is the ICD-10 letter code that cashed in the previous one: N80 endometriosis, its largest category at 138 codes, is `diseaseEctopicTissue` unmodified -- the relation was written for bone forming inside a muscle and deliberately written generally, and this is the case that justified the generality. `EndometrialTissue` had to be added for it, because `Endometrium` is a `BodyCovering` and the relation needs a `BodySubstance`: the same mass-and-count split as `Bone`/`BoneTissue` and `TendonStructure`, drawn a third time |
| MDC317-MDC324 | docaxiom | the axioms added when chapters XIII and XIV were audited against their own documentation. `PeriprostheticFracture` prompted it: M97's prose said the implant is stiffer than the bone and concentrates load where it ends, and its facts said `BoneFracture` + `diseaseSite Bone`, which is true of every fracture in the file. `docaxiom.py` could not have caught it — the tool flags `&%` links that never co-occur with the term, and SUMO had no prosthesis of any kind, so there was no link to flag. MDC318 is the negative control in MDC317's exact shape (a pathological fracture is not caused by a prosthesis), which is what shows MDC317's proof uses the real `instrument` clause rather than merely the fact that a bone is broken |
| MDC325-MDC329 | docaxiom | the axioms added when ICD-10 letter codes A to L were audited the same way. The audit's main result was negative and is recorded in the commit: most of the 640 flags over those ICD-10 letter codes are over-reporting, and the largest apparent group — fourteen endocrine conditions whose documentation says a gland puts something "into the Blood" — is an artefact in its entirety, because `diseaseHypersecretion` and `diseaseHyposecretion` already carry that comparison over `Blood` in their own axioms. What was genuinely missing was mostly scars: `Cirrhosis` is documented as a liver replaced by scar, with hepatic failure and portal hypertension said to follow from it and nothing else needing to be said — and it had neither the scar nor either entailment. `Splenomegaly` had no formula of any kind. MDC328 is the negative control in MDC327's shape |
| MDC330-MDC349 | chapterO | pregnancy and childbirth, the one chapter whose subject is a state rather than an organ: the same hypertension is chapter IX before pregnancy and O10 during it. SUMO already had the state — `Pregnant`, in `Mid-level-ontology.kif` — so the chapter hangs on it once rather than category by category, through `PregnancyRelatedCondition`, a class of attributes like `ToxinMediatedDisease`, whose single axiom gives every member the entailment that its patient is `Pregnant` and, through MLO's own axiom, `Female`. SUMO also already had the event, spelled `Fertilization` with an s — which is why searching for the American spelling finds only `Fertilizer`, the stuff spread on fields — carrying both axioms this chapter would have written. Its one new relation is `diseaseFetalEffect`, for a condition of one organism whose harm falls on another, which is what O35 and O36's 630 codes are: categories of maternal care for someone else. The relation asserts that the fetus is NOT a part of the mother, and the whole of obstetrics follows from there being two patients |
| MDC350-MDC369 | chapterP | the perinatal period, the one chapter indexed by a window of time rather than by anything in the world. ICD-10's own note is that its codes are for conditions that originate in the perinatal period "even if death or morbidity occurs later", so a disease of a baby that began after the window is filed elsewhere and a disease of a forty-year-old that began inside it is filed here. That is `PerinatalCondition`, whose single axiom says there was a time at which the patient bore the condition and was a `Newborn` -- and deliberately not that the patient is a newborn now, which is what lets the condition outlast the window. `Newborn` is added as the fourth member of MLO's life stages, below `HumanBaby`, because a year is too coarse for a chapter that is over in four weeks. Two subclasses carry the rest: `TransitoryNeonatalCondition`, which is the idea ICD-10 names in P70 to P74 and which no earlier ICD-10 letter code had to express -- a condition that ends of itself, stated as a later interval in which the patient does not bear it -- and `BirthInjury`, whose cause is an event rather than a state. The two new relations run the opposite way to chapter XV's `diseaseFetalEffect`: `diseaseMaternalCause` for P00-P04, and `diseaseMaternalAntibody`, which is chapter XIII's `diseaseAutoantibody` with nothing wrong with either immune system |
| MDC370-MDC394 | chapterQ | congenital malformations, the only ICD-10 letter code whose subject is not something that happened to an organism but the way the organism was built. Eighty-nine categories that look like twelve chapters stacked and are better read as a cross-product: there are about seven ways for a structure to be built wrongly and ICD-10 applies the same seven to one body part after another, so a cleft palate and a hole between the ventricles are the same failure in different tissue. The leverage is entirely in the seven — `diseaseAgenesis`, `diseaseHypoplasia`, `diseaseAtresia`, `diseaseCleft`, `diseaseNonseparation`, `diseaseSupernumerary`, `diseaseMalposition` — and almost none of it in the anatomy, which SUMO already had. The eighth relation, `diseaseChromosomeCount`, carries Q90-Q99 and is a different kind of claim: about a cell rather than an organ. Two pairs of the seven are exact converses (agenesis against hypoplasia, cleft against nonseparation), which is why four of this block's six negative controls exist |
| MDC395-MDC424 | chapterR | symptoms, signs and abnormal findings -- the ICD-10 letter code indexed not by anything in the world but by what the clinician does not know. ICD-10's own note is that these codes are for cases where "no more specific diagnosis can be made even after all the facts bearing on the case have been investigated", so the chapter is the residue of all the others and a code in it records a state of knowledge rather than a state of a body. Three consequences shape the block. First, most of what the ICD-10 letter code names already existed: of the 103 terms an R code reaches, 25 were declared elsewhere in SUMO and 5 more already carried a code from another chapter -- `Hematuria` at N02 and R31, `HighBloodPressure` at I10 and R03.0, `Proteinuria` at N06 and R80 -- which is one condition under two codes differing only in what the investigation found. Second, SUMO already had the relation that ties a finding to a disease, three times over and with no axiom on any of them: `pathologicSymptom` in Merge.kif, `processSymptom` in Medicine.kif, `diseaseSymptom` in WMD.kif, differing only in the type of the second argument. This ICD-10 letter code declares the missing `subrelation` between the first two and gives the widest of them the rule that "possible manifestation" means, so 73 facts that entailed nothing now entail something. Third, the epistemic point itself, which SUMO could not say: `ClinicalFinding` and `InconclusiveDiagnosis`. What is deliberately NOT asserted is that a finding has a condition behind it -- ICD-10 codes R01.0 as a benign and innocent murmur -- and MDC408 is the control that keeps it that way |
| MDC425-MDC431 | prevalence | the proportion and superlative claims, formalized on the maintainer's guidance after they were recorded as needing constructs SUMO does not have. It had both. A proportion is `approximateValue` over the ratio of two populations counted with `CardinalityFn` over a `KappaFn` -- nineteen in twenty Turner conceptions ending before birth, one man in six hundred with Klinefelter's, a septal defect in about half of Down syndrome. A tendency is `modalAttribute` with `Likely` -- a child's murmur resolving, a nosebleed going uninvestigated, a fasciculation being harmless. And a superlative is a `KappaFn` class with both directions written out: for the only monosomy compatible with life, every member of the class of born living humans bearing a monosomy has Turner syndrome, and no human without it is a member. The two groups test oppositely, which is the thing to know about them: a `modalAttribute` conclusion is an ordinary consequent and closes in under a second, while a proportion goes through `KappaFn` and cannot be proved from at all, so the proportions join `diseaseCytopenia` and `diseaseChromosomeCount` as asserted and untestable. MDC428 tests the one part a prover can confirm, that `approximateValue` entails a `Likely` equality -- which is the reason for using it rather than defining a prevalence relation of this file's own. MDC430 is the control that makes the uniqueness claim survivable: a monosomy is not a chromosome count of one, because the Y is never paired, and without excluding it the axiom would conclude that every man with Klinefelter's has Turner syndrome |
| MDC432-MDC436 | coding | the coding event, built on the maintainer's guidance for the epistemic claims of section A3. Two things were asked for and both are here. A claim about what a doctor does or does not know is `modalAttribute` over SUMO's `knows`: MDC434 is Klinefelter's "most of those who have it are never diagnosed", said as it being `Likely` that no `MedicalDoctor` knows this man has it. And the act of choosing an ICD-10 code and writing it down becomes a Process of its own, `ICD10Coding`, declared below both `Deciding` and `Encoding` -- a selection among alternatives that produces a symbol standing for the selection -- with `codingSubject`, `codingFinding`, `codingCode` and `codingRecord`, and `Pathologist` added below `MedicalDoctor`, which SUMO lacked although it had `Pulmonologist`. MDC436 is what the whole section was built for and is the one that does not close: a lump coded R22.1 on Monday is coded otherwise if Tuesday's pathologist finds a neoplasm, and the antecedent says nothing whatever about the neck. It marks a precise boundary -- the native prover will PRODUCE a `modalAttribute` over a quantified formula (MDC434, half a second) and will match a ground `knows` against itself, but will not MATCH a `knows` premise whose embedded formula needs substitution, and the embedded backend returns input error at two seconds because the FOF translation cannot express it at all |
| MDC437-MDC439 | pursued | the last of the epistemic claims: "a finding that is pursued rather than watched", which six documentation strings in this file said and none stood behind. The maintainer's reading is what made it formalizable -- a physician is obligated to carry out further diagnostic work on someone bearing such a finding -- and SUMO has `Obligation` as a `DeonticAttribute`, so `modalAttribute` states it the way `Likely` stated the claims of sections 177 and 181. It is a `subclass` and not a relation, because a one-place property of a finding cannot be a predicate here: SUMO has no UnaryPredicate, which chapter XV established. So `PursuedFinding` carries one rule for five members -- `Hemoptysis`, `Dysphagia`, `Dysphonia`, `SubcutaneousMass`, `DigitalClubbing` -- and the next ICD-10 letter code that names a finding worth chasing adds a line. MDC438 is the control and the contrast the class exists to draw: `Fasciculation` and `DigitalClubbing` are both twitches of the periphery that a patient notices and neither hurts, and section 177 says the first is likely harmless while this says the second almost never is. Worth noting against MDC436: making the obligation conditional on the doctor already knowing of the finding was tried and dropped, both because it is wrong in substance -- the obligation is what makes a physician look, so it cannot presuppose one has looked -- and because it is the one construction these backends cannot match |
| MDC440 | pursued | the control for the last superlative, and a correction. `AbdominalPain` being the commonest reason for admission without a diagnosis had been recorded as unformalizable because SUMO has no hospital. It has two: `HospitalOrganization` below `CareOrganization` and `HospitalBuilding` beside it, with `medicalPatient` relating a `Human` to the organization that treats them. The organization is what was wanted, since a person is admitted to an institution. The search that missed them looked for the exact string and not for near-names -- what `AGENTS.md` section 1 asks for, and the same mistake that produced a duplicate `Anosmia` in this ICD-10 letter code. "Without a diagnosis" needed no clause of its own: the comparison ranges over `ClinicalFinding`, which by the definition in section 168 is already the class of what gets recorded when no diagnosis was made |
| MDC441-MDC452 | precision | six pieces of guidance that landed together and interlock. `precision`, a new `TernaryPredicate` in Mid-level-ontology.kif stating the range a `Quantity` is known to lie in -- a refinement of `approximateValue`, which says two numbers are nearly equal and declines to say how nearly. The `Urethra` retyped from `BodyOrifice` to `BodyVessel`, since its own documentation calls it "a tube that connects the urinary bladder to the urinary meatus" and the meatus is the orifice; `Vagina` likewise. `BodyOrifice`'s axiom corrected, which said an orifice is the `HoleHostFn` of some hole -- the body part rather than the opening -- against its own documentation. `Azoospermia` added, which is what Klinefelter's "no sperm" needed all along rather than a way to count cells. `Pallor`'s disjunction written out at length. And the sedimentation rate stated as equal times and unequal distances, since SUMO has no relation for a rate of any kind. MDC447 is the one to read: it would have PASSED before this work, because `Semen` carried an axiom asserting that every instance contains a sperm cell, which made azoospermic semen impossible and contradicted the term's own documentation three lines above it. MDC451 and MDC452 do not close, on the same nesting limit MDC436 found |
| MDC453-MDC472 | chapterZ | factors influencing health status -- the chapter for codes assigned when a diagnosis was not what the encounter was about, as ICD-10 letter code R is the chapter for codes assigned when no diagnosis could be made. Ninety categories in four kinds with almost nothing in common: encounters (half the ICD-10 letter code, a `Process` whose code names the purpose of a visit), statuses (an attribute that is not a disease), histories (a claim about another time or another person) and circumstances (not about the body at all). ICD-10 letter code Q was a cross-product of seven failure modes over body parts; this is the same idea one level up and larger -- about ten relations applied to the other twenty-one chapters, so thirty subcategories of screening differ only in what is screened for and thirty of personal history only in the body system. The suite therefore tests relations and not categories. `HealthStatus` is declared BESIDE `DiseaseOrSyndrome` where ICD-10 letter code R's `ClinicalFinding` went inside it, and that contrast is the point of both. `Screening`'s axiom is the one place the ICD-10 letter code depends on ICD-10 letter code R: without `ClinicalFinding` there is no way to say that nothing prompted the test. Five of the six negative controls are one point in different vocabularies -- a history, a carrier state, a susceptibility and an exposure are none of them the disease -- and if any proved, the chapter would collapse into the twenty-one beside it. MDC463 is the only deontic code in ICD-10: do-not-resuscitate, as a `Prohibition` |
| MDC473-MDC475 | cellshortage | two false facts, found while answering another session's question about which of its terms already existed. Eleven `diseaseCytopenia` facts were on master and two were wrong in the same way: the relation's DOMAIN takes any `Cell` and its AXIOM counts cells in `Blood`, so a shortage asserted over a cell that is not in blood said the cells were missing from the bloodstream. Melanocytes are the cells of the skin and sperm are in semen. `diseaseCellShortage` is `diseaseCytopenia` with the medium made an argument, and `diseaseCytopenia` is now derived from it with the medium fixed to `Blood`, so the nine genuinely haematological facts gain the general consequence and lose nothing. The third argument had to be a `SelfConnectedObject` subclass: `Blood` and `Semen` are `BodySubstance`s and so `Substance`s, `Skin` is an `AnatomicalStructure` and so a `CorpuscularObject`, and Merge.kif declares those two disjoint. MDC474 and MDC475 are regression guards rather than controls — they test no distinction the ontology draws, and fail if either false fact returns |
| MDC476-MDC483 | frequency | how often a finding goes with its condition. `diseaseSymptomFrequency` is a `TernaryPredicate` relating a condition, a finding and one of six `FindingFrequencyAttribute` bands taken from the Human Phenotype Ontology, from `ObligateFinding` (always) to `ExcludedFinding` (never). It is the one fact an importer writes, and it is defined in the house shapes rather than beside them: each band is a `precision` range on the proportion of the patients with the condition who also have the finding, counted with `CardinalityFn` over `KappaFn` as `TurnerSyndrome` is; a very frequent finding is `Likely` and an occasional or very rare one `Unlikely`; obligate and excluded are plain implications, so a missing obligate finding or a present excluded one rules a condition out. Each band entails `diseaseSymptom` by an axiom of its own, because a single axiom guarded by `(not (equal ?BAND ExcludedFinding))` cannot be discharged without unique names. `HPOFindings.kif`, generated from the Orphanet rows of HPO's annotations, states 530 such facts for 39 conditions of chapters I and II, and five findings it needed were added in section 194: `Thrombocytopenia` and `Leukopenia` by `diseaseCytopenia`, `Myalgia` as `AbdominalPain` is stated, `Photophobia` and `NeckStiffness`. All eight are written ground, with named premises, and all eight pass on both backends. MDC479 and MDC483 are the negative controls: the import must not promote a band |
| MDC484-MDC486, MDC489 | kappa | the correction to what this file said about `KappaFn`. It had claimed, in several commit messages and above, that every counting claim here is assertable and unprovable — citing Merge.kif's documentation and the `GaveUp` results on MDC379 and MDC382. Both were weaker evidence than they looked. SUPr computes a cardinality over a `KappaFn` from asserted instances (MDC484) and computes two and compares them in under a second (MDC485). MDC486 is the control that keeps those from being a closed-world default: with no instances asserted the count does not come out zero. What actually fails is the comparative relations' axioms, where the cell type and medium are variables inside the `KappaFn` needing unification against a ground instance — the MDC436 limitation, not a counting one. The practical upshot is that MDC379 and MDC382 are rewritable to prove |
| MDC487-MDC488 | findings | 89 symptom facts for seventeen infections of chapters I and II, written for the differential-diagnosis work after it found its coverage uneven. Those conditions had 0 to 4 findings each where the 39 with HPO annotations have 20 to 35, and the gap was costing top-5 accuracy. They now have 5 to 9. Three relations and a reason for each: `diseaseSymptom` for findings that are attributes, `processSymptom` for findings that are things happening, and `diseaseProcess` deliberately NOT used, because its documentation says the condition consists in the process and a symptom list should not claim that. These two tests check that the new facts do something — a `diseaseSymptom` fact makes its finding a `ClinicalFinding`, and a `processSymptom` fact entails the `increasesLikelihood` that "possible manifestation" means. Sources are the Wikipedia articles, as the file header states for all its clinical detail; no evaluation-corpus case text was consulted, at the requesting session's request, so the facts stay independent of the cases they will be scored against |
| MDC490-MDC503 | chapterS | injuries, the purest cross-product in ICD-10: the decade digit is a body region and the unit digit a kind of injury, so ninety-nine categories are ten by ten and S42 is read off the grid. The 39,714 codes — the largest ICD-10 letter code by a factor of six — are mostly seventh characters for the encounter and laterality digits, which are chapter XXI's business, so the chapter is among the smallest in content. The event/state distinction that looked like the difficulty was already drawn in SUMO before this file existed: `Injuring` in Merge.kif is the event, `Injury` in Medicine.kif the state it leaves, and `InjuryCausedFn` relates them — all three used twice in the whole KB, for `Bruise` and `BurnInjury`. One new relation, `injuredPart`, carries the region, and it is on the EVENT rather than the kind because a region is true of a particular wound and not of open wounds in general; `(diseaseSite OpenWound Head)` parses and is false. MDC500 is where the chapter meets chapter XXI: a traumatic amputation entails an `acquiredAbsence`, so a patient is coded here once and there for life. MDC492 does not close, on the two-distinct-witnesses limitation of MDC376 and MDC471 |
| MDC504-MDC522 | chapterT | the other half of chapter XIX, and the division between the ICD-10 letter codes is the thing to see first: **ICD-10 letter code S classifies an injury by where it is and ICD-10 letter code T by what did it**. S's grid is region crossed with kind; T has no grid, because a cause can act anywhere, and instead has seven groups with almost nothing in common. The dose trichotomy of T36-T50 is its best idea and forty-five of its seventy-three categories -- every one of those categories is titled "poisoning by, adverse effect of and underdosing of" a class of drug, so they differ in the drug and the three conditions differ in the dose. SUMO already had the two ends of that: `diseaseExcess` is poisoning and `diseaseDeficiency` is underdosing, and only the middle needed a term. The middle is the interesting one -- an adverse effect is the right drug at the right dose correctly taken, and harm anyway, the only injury in ICD-10 that nobody did anything wrong to cause -- and underdosing is the only condition in the classification where the harm is the ABSENCE of a substance, which is why it cannot be read as a small poisoning. Three of the block's five controls separate those three. MDC513 and MDC514 are a regression pair for a defect corrected in Medicine.kif rather than a claim of this chapter's: `Asphyxiation` was declared a `subclass` of `Death`, which had blocked three chapters -- XVI for a birth asphyxia the infant survived, XVIII for R09.0, and this one for the whole of T71 -- and whose own axiom bound the organism and then never used it, so the term had no content at all. MDC517 is the one to read: T74 and T76 have identical subdivisions and differ in one word, confirmed against suspected, so NOTHING ABOUT THE PATIENT DISTINGUISHES THEM and the only thing that can is chapter XVIII's `ICD10Coding`. It was predicted to fail on the MDC436 limitation and proves in under a second, which narrows that limitation: `knows` does not block a proof, and neither does an embedded formula whose free terms are all ground -- what blocks it is having to substitute INTO the embedded formula. **Nineteen of nineteen, with all five negative controls giving up** |
| MDC523-MDC540 | chapterV | transport accidents, and **the first ICD-10 letter code of the twenty-two in which no code describes the patient**. ICD-10 letter codes S and T ask where an injury is and what caused it, and both are questions about a body; ICD-10 letter code V asks how the causing event came about, and answers with a grid of vehicles -- there is nothing anatomical, physiological or pathological in any of the ninety-eight titles. A V code is always assigned WITH an S or T code and never instead of one, which is why the ICD-10 letter code is formalized as a kind of `Process` and not as a kind of `DiseaseOrSyndrome`. The grid is purer than ICD-10 letter code S's: V00-V79 are eight decades by ten units, the decade being what the injured person travelled in and the unit what they met, so BOTH digits are about vehicles and the victim appears only as an occupant. Eighty categories therefore map to one term and the discrimination lives in two relations, `accidentConveyance` and `accidentCounterpart`, both on the EVENT -- the third and fourth relations in this file to do that, after `injuredPart` and `injuringSubstance`, by now the file's method rather than a decision. SUMO already had almost the entire vocabulary, which has not happened in any previous ICD-10 letter code, including `Impacting`, documented as any `Touching` in which something comes into sudden forceful contact with something else -- a collision, so no collision term was needed. Two naming traps were caught by checking rather than assuming: `Skate` in SUMO is a FISH, and `Wheelchair` is a `TransportationDevice`, the PARENT of `Vehicle` rather than one of its subclasses, so a `Vehicle` domain would have rejected V00's wheelchair -- exactly ICD-10 letter code T's `injuringSubstance` error, applied as a lesson before writing instead of found by the validator. MDC532 and MDC533 are ICD-10 letter code T's `Asphyxiation` regression pair one subclass further down, now that `Drowning` can be an `Injuring`: four chapters wanted a survivable want of air and the fourth finally has it. MDC535-MDC539 formalize a distinction the maintainer raised mid-chapter, that a manual, a powered and a racing wheelchair differ in ways that matter to an injury -- ICD-10 draws the same line at V00.81 -- and MDC538 is the counterexample that corrected this file's own prose, since a racing chair travels at several times walking pace and the documentation had said pedestrian conveyances go at about walking pace. The axiom was right and the prose was wrong. **Eighteen of eighteen, with all four negative controls giving up.** MDC529 and MDC534 were both predicted here to fail and both close, which narrows the known limitation usefully: these backends are weak at BUILDING witnesses, not at modal operators or negation as such |
| MDC541-MDC552 | findings-CN | 665 symptom facts for 115 conditions of chapters C to N, written for the differential-diagnosis work after it reported that across those chapters the typical diagnosis had no finding at all -- 213 of its 298 case reports named a condition this file could not describe, and top-five accuracy per chapter was 4 to 16 per cent against 14 for chapter I, which had been given findings earlier. **The sources are the Wikipedia articles and the evaluation corpus was deliberately not read**, at the requesting session's request, so the facts stay independent of the cases they will be scored against. 665 facts do not need 665 tests: what needs testing is that the facts DO something, which MDC541 and MDC542 establish for the two relations, and that the distinctions the twenty-one new findings exist to draw actually hold. **The relation is forced by what the finding IS** -- `diseaseSymptom` takes a `DiseaseOrSyndrome` as both arguments, so a finding a patient bears must be an attribute, and `processSymptom` takes a `BiologicalProcess` subclass, so a finding that is something happening must be a process; a cough is a process and breathlessness is an attribute, and nothing here can state either as the other. Three findings exist to be distinguished from a neighbour: `Palpitation` is the PERCEPTION of the heartbeat and not the `Tachycardia` (MDC545), `UrinaryFrequency` is passing urine OFTEN where `Polyuria` is passing MORE (MDC546), and `Numbness` is sensation lost where `Paresthesia` is sensation that should not be there (MDC549). MDC552 is a control on a term that LOOKS usable and is not: SUMO declares `Hypoxia` an `InternalAttribute`, so `diseaseSymptom` rejects it and the pass used `Hypoxemia`; typing every term before writing any fact is the practice ICD-10 letter code T's `injuringSubstance` error taught. **Twelve of twelve, with all three negative controls giving up** -- but MDC548 FAILED when first written, because it asserted that both thyroid states carry fatigue, which I supplied from my own knowledge rather than from the article. Wikipedia does not list fatigue for hyperthyroidism, so the fact was never generated and the test failed against facts faithful to the source. It was corrected to the source rather than the fact invented to suit it. Two other conjectures were trimmed of clauses a prover cannot settle: SUO-KIF makes no unique-names assumption, so two distinct constants are not provably distinct, and no negative about the taxonomy is entailed in an open world |
| MDC553-MDC566 | chapterW | the non-transport accidents, and **the ICD-10 letter code is indexed by the OBJECT rather than by the injury or the mechanism**. W06 is a fall from a bed and W07 a fall from a chair: the same event, half a metre onto a floor, distinguished by nothing but the furniture. Three quarters of its seventy-three categories name a THING, so the ICD-10 letter code is a catalogue of the objects a clinician might have to write down, and SUMO had almost all of them -- `Falling`, `Firearm`, `Explosion`, `Shooting`, `Cutting`, `Biting`, `Electricity`, `Bed`, `Chair`, `Stairway`, `Ladder`, `Cliff`, `SwimmingPool` and the whole animal taxonomy. Nineteen fall categories map to one term and are told apart by `fallOrigin`, the FIFTH relation in this file to put the varying thing on the event rather than the kind; at five it is the method rather than a decision. **The one conceptual division is animate against inanimate at W49** -- was what hurt you alive? -- and the animal half carries the ICD-10 letter code's best fact: every one of W53 to W62 says NONVENOMOUS, because contact with a venomous animal is T63 among the toxic effects, so the same snake is in two chapters according to whether it envenomated and the species decides nothing. MDC557 draws that boundary with ICD-10 letter code T's own `injuringSubstance`, so the two ICD-10 letter codes meet on a relation and not on a list of animals. The exposure block is ICD-10 letter code T's conditions with a different index: W92 to W94 are T67 to T71 with "of man-made origin" added, so `Heatstroke`, `Hypothermia`, `Barotrauma` and `RadiationSickness` are reused unaltered (MDC565), and `Drowning` appears for the third ICD-10 letter code running. **Fourteen of fourteen, with all three negative controls giving up** -- but two failed first and both failures were worth having. MDC564 exposed a DUPLICATE: this ICD-10 letter code declared a `Bathtub` and SUMO already had `BathTub`, which a stem search missed because SUMO capitalizes it differently from `WhirlpoolBathtub` within one concept family; the search rule is now case-insensitive and the duplicate is gone. MDC560 exposed something subtler: **widening a relation's domain does not widen the axioms that use it.** `accidentCounterpart`'s domain was widened from `TransportAccident` to the new `AccidentalInjury` so a falling brick could have a counterpart, and its axiom still required a `TransportAccident` in the antecedent, so the relation accepted the brick and entailed nothing about it. The declaration is a type constraint and the rule carries its own guard; both have to move |
| MDC567-MDC578 | chapterX | **the ICD-10 letter code where intent arrives**, and the one that makes the division the whole of chapter XX is built on. ICD-10 letter codes V and W classify the unintended; this one classifies what somebody meant. **X71-X83 and X92-X99 are the same list twice** -- drowning, handgun, rifle, other firearm, explosive, fire, hot objects, sharp object -- eight pairs identical in mechanism and differing in one thing only, who intended it; and ICD-10 letter code W holds a THIRD copy of the same list, where nobody intended it at all. MDC578 checks that: W65 accidental drowning, X71 self-harm by drowning, X92 assault by drowning. A classification that repeats its mechanism list three times is saying the mechanism is not what it classifies, so this ICD-10 letter code adds three terms for the intent and almost none for the means -- the method subdivisions are the mechanisms ICD-10 letter codes T, V and W already formalized, and a term per method would duplicate them thirteen times over for a worse ontology. The intent is stated with `hasPurpose` and the two axioms are each other's negation (MDC567, MDC568). The branches then differ in one clause with its polarity reversed, whether the agent is the patient, and ICD-10 letter code T's `Maltreatment` already carried the negative form of it, so half the intentional block was written before this ICD-10 letter code began (MDC574). `Suicide` was in SUMO as a `subclass` of `Killing` and is placed under `IntentionalSelfHarm`, which is the genus ICD-10 needs: X71-X83 cover the harm WHETHER OR NOT IT KILLED, and a morbidity classification needs that because most of the people it describes are alive and being treated (MDC572, MDC573). **MDC577 is the one to read.** Overexertion (X50) and intentional self-harm have the same structure in every respect but one -- in both the patient is their own agent, in both there is no external object -- and nothing but the PURPOSE separates them. A patient who lifts too much is X50 and one who sets out to hurt themselves is X71-X83, and the wound may be identical. It is the clearest demonstration in the chapter of why intent had to be formalized. MDC570 is a control rather than a positive test because SUO-KIF has no unique-names assumption, so an inequality of two constants cannot be proved directly, only the identity left unproven. **Twelve of twelve, with all five negative controls giving up** |
| MDC579-MDC591 | chapterY | **the last ICD-10 letter code of ICD-10**, and the one that stops being a classification of causes. Y21 to Y33 is the FOURTH copy of chapter XX's mechanism list -- ICD-10 letter code W has it with nobody intending, ICD-10 letter code X twice with the patient and with an assailant -- and here the intent is UNDETERMINED. **It is not a third kind of event**: ICD-10 letter code X made `IntentionalInjury` and `AccidentalInjury` disjoint, so an undetermined event is one of the two with the coder unable to say which, and the branch is a statement about what somebody KNOWS. So it is formalized with ICD-10 letter code R's `ICD10Coding` and `knows` (MDC579, MDC580), with both answers left possible (MDC581), which is what separates undetermined from a residual: the question was asked and not answered. **That makes three epistemic code blocks across the classification** -- R69 where no diagnosis could be made, T74 against T76 where maltreatment is confirmed or suspected, and this -- each recording the limits of what the coder knows rather than anything about the patient, and none of them expressible as an attribute of a body. `ICD10Coding` was written in ICD-10 letter code R to explain why a lump recoded on Tuesday is not a new lump; it has turned out to be the only thing in the file that can express any of the three. **Y07 is the only code in ICD-10 that describes somebody other than the patient** -- its subdivisions are a list of relationships, spouse, parent, carer -- and `assaultPerpetrator` therefore takes the CODING as its first argument, not the injury: the assailant is already recoverable from an `Assault`'s agent, and what Y07 adds is that somebody wrote it down (MDC584). Y35 to Y38 are a fifth kind of agent, a state or an army; **MDC586 and MDC587 are the pair worth reading**, since an officer effecting an arrest satisfies every clause of `Assault` and nothing entails the two are different, so one separation had to be asserted by hand while the other came free from ICD-10 letter code X's disjointness. Y62 to Y84 finish a division ICD-10 letter code T left half-made: T79-T88 code the HARM from medical care and these code the FAILURE that produced it (MDC588). **MDC591 is the last test of the ICD-10 pass and asserts an absence** -- the fourth copy of the mechanism list maps to no term, because an undetermined injuring is an intentional one or an accidental one and which it is happens to be unknown, so a mapping would have to point at a class that cannot exist. If a later ICD-10 letter code invents one, that test fails, which is exactly when somebody should read section 221. **Thirteen of thirteen, with all six negative controls giving up** |
| MDC592-MDC598 | letterU | **the last ICD-10 letter code of ICD-10**, and three codes: a vaping-related disorder, COVID-19 and a post COVID-19 condition. Every other ICD-10 letter code classifies what medicine knows; **U00-U49 is the slot the WHO holds open for what it does not know yet** -- the order file's own heading reads "Emergency use of U07" -- so the smallest ICD-10 letter code is the one that says the most about what a classification is. The three entries are three ways of being new: a disease that did not exist (U07.1, coded weeks after the first cases), a disease caused by a PRODUCT that did not exist (U07.0, where the lung is old and the device is new), and a sequela of a disease that did not exist, **defined by persistence rather than by pathology** (U09.9 -- the only code in ICD-10 whose definition is that it has not gone away). **MDC593 and MDC594 are the pair to read**: a condition is an INSTANCE of `DiseaseOrSyndrome`, because conditions are attributes and `attribute` takes an instance, so `COVID19` is declared an instance and can be borne — while `Influenza` is a `subclass` in Medicine.kif and therefore cannot be, which is why a differential engine reading this file cannot name influenza as a diagnosis. That is a defect this project reported and deliberately did not fix, and MDC594 records the state of affairs so a later change to it is noticed. `diseasePathogen` is chapter I's relation and `priorCondition` is chapter XXI's, so the last ICD-10 letter code is built from the first and the last-but-one. Declaring `COVID19` also resolved three dangling `&%` references that Medicine.kif and VirusProteinAndCellPart.kif had been making to a term nobody had written: the virus was formalized and the disease it causes was not. **Seven of seven, with both negative controls giving up** |
| MDC599-MDC610 | closing-gaps | **the 58 categories the ICD-10 letter code pass left behind.** When the ICD-10 letter codes finished, 58 of the 1,921 level-1 ICD-10 categories were still pending -- real gaps rather than declared decisions, concentrated in Z (28), R (14), E (7) and H (6), left by ICD-10 letter codes written before the practice of driving pending to zero. **They turned out to be five families rather than 58 omissions**, closed by 26 terms and 3 relations: eleven abnormal results differing by the new `findingSpecimen` (R83-R94, every one of them the same sentence with a different object); nine organ buckets differing by `diseaseSite` (D73 spleen, E32 thymus, H04 lacrimal, H05 orbit, H15 sclera, H43 vitreous, H44 globe, I78 capillaries, J35 tonsils) -- formalized rather than written off, because a residual keyed to an ORGAN is still a condition of that organ; nine circumstances under the new `SocialCircumstance` (Z57-Z74), which chapter XXI could not fit into `HealthStatus` because that is a `BiologicalAttribute` and nobody is homeless in themselves; eleven encounters differing by the new `encounterPurpose` (Z02-Z70), which needed `MedicalEncounter` -- chapter XXI formalized the PURPOSES of encounters and never declared the visit; and six inborn metabolic errors differing by `diseaseAbnormalLevel` (E71-E83), one term for six substrates on the same reasoning that gave fifteen drug classes three terms in ICD-10 letter code T. **MDC603 and MDC608 are the two the second pass caught**: that a social circumstance is not a health status, and that an underimmunized patient has not been immunized, were both argued in documentation and asserted nowhere. MDC606 records why an encounter is a `SocialInteraction` and not a therapeutic process -- Z02 is an examination for a driving licence and Z53 a visit at which nothing was done. MDC605 is the category that made `encounterPurpose` necessary rather than decorative: Z53 is the only encounter code in ICD-10 that records an ABSENCE, so the relation gives a purpose and not an outcome. MDC610 holds three families at once so the closure is checkable rather than asserted in a commit message. **Twelve of twelve, with all three negative controls giving up, and level-1 pending now stands at zero of 1,921** |
| MDC611-MDC624 | level2 | **the first increment of the level-2 pass, and it is a pass over the properties a subcategory records rather than over conditions.** The level-1 pass named 1,921 categories; below them sit 10,109 subcategories, and sorting the 6,237 of them that no rule of the file yet accounts for by what the title adds to its parent's gives about 30 per cent a site, 14 per cent a complication, 7 per cent a severity, 6 per cent an etiology and 1 per cent each a laterality and a pathogen, with the remaining two fifths conditions in their own right -- many of those a pathogen or a strain under another phrasing. So **the subcategory digit mostly names an AXIS over a condition that is already named**, and most of those properties were built for the first level: `diseaseSite`, `diseaseSubstance`, `diseaseToxin`, `diseasePathogen`. Two were missing and they are the two largest after the site. **The two are not the same shape, which is the thing to take from this block: a complication is a fact about the DISEASE and a severity is a fact about the CASE.** That ketoacidosis may follow diabetes is true of diabetes, so `diseaseComplication` is binary over two conditions and sits beside `diseaseSymptom` and `diseaseSequela` -- a symptom is the disease showing, a sequela is what remains when it is over, a complication is a second disease it caused. That a particular person's asthma is severe is true of the person and not of asthma, so `conditionSeverity` is ternary and takes an `Organism` first, which of the file's sixty-odd relations only `burnSurfaceFraction` had done. MDC614 and MDC620 are the two halves of that: a case of a severity is a case, and a case has one band at a time -- the second stated with `holdsDuring`, which a first-order translation drops, so it is a native-backend claim. **Staging is deliberately NOT the same property**: the five stages of N18 are thresholds of filtration rate and the four of a neoplasm are how far it has spread, which are measurements with bands drawn on them, the shape `burnSurfaceFraction` already has for T31. The properties are then applied to E08-E13, **the one block of ICD-10 built out of nothing but complications** -- five kinds of diabetes crossed with the same eight columns, 51 subcategories and not one of them a condition, so the block earns relation facts rather than `codeMapping` facts. Most of what it needs SUMO already had (`Hypoglycemia`, `Hyperglycemia`, `Cataract`, `Gangrene`, `Coma`, `Mononeuropathy`, `Polyneuropathy`) and six terms are added. **MDC611 and MDC612 are the pair to read**: E10 has no hyperosmolarity column and that is not an oversight, because ketoacidosis is type 1's crisis and the hyperosmolar state is type 2's -- ICD-10 says it by the shape of the grid and the facts say it outright. MDC623 keeps the two new relations apart: a complication must not come out a symptom. **Fourteen of fourteen, with all three negative controls giving up** -- but MDC619 was rewritten. Its first form stated the ten premises of `diseaseExcess`'s concentration axiom as ground facts and asked for the `greaterThan`; the native backend times out on the full knowledge base and gives up on a trimmed one of five constituents, so the limitation is the size of the unification rather than a refutation, and it is recorded beside MDC492's two-distinct-witnesses failure rather than worked around. A cheaper consequence of the same fact is tested instead |
| MDC625-MDC637 | level2-site | **the property most level-2 subcategories record, and the first in the file to have both a kind-level and a case-level form.** 1,903 pending subcategories add a site to their parent, against 839 that add a complication. `diseaseSite` cannot carry them, and it says so itself: its documentation reads "every `Organism` that has ?DISEASE has a part of that kind", so `(diseaseSite Tuberculosis Lung)` would assert that everybody with tuberculosis has it in the lung -- false of everybody coded A18.5. **So the site splits exactly as the severity did**, and `conditionSite` is `diseaseSite` for one patient. What is new is that this property has both forms, and they are ORDERED: a disease with a site gives every case that site (MDC627) and never the reverse (MDC628), so the kind-level fact is strictly stronger and is never weakened by being restated per case. MDC636 is the payoff -- ICD-10 letter code A gave `MiliaryTuberculosis` five `diseaseSite` facts, and the bridge puts all five into any case of it. **A site earns a term only when something is true of every case at that site beyond the location**, which has to be settled or the pass mints twenty terms per disease. A15-A19 is the fairest test available: ICD-10 gives tuberculosis about twenty sites over three levels, and the criterion admits four -- `PulmonaryTuberculosis` on transmission (the lung is the only site that spreads), `MiliaryTuberculosis` on not being a site at all, `TuberculousMeningitis` on treatment (twelve months and a steroid), `PrimaryTuberculosis` on timing (the first infection, hence node rather than cavity) -- each for a DIFFERENT reason, and refuses sixteen for the same one. SUMO already had two of the four. MDC634 is the criterion refusing a site out loud: nothing is mapped to A18.5. **MDC629 and MDC637 are the pair to read, and they record a gap in Merge.kif rather than in this file.** `subAttribute`'s inheritance is stated over `property`, and `attribute` is a `subrelation` of `property`, so `(attribute O TuberculousMeningitis)` rises to `(property O ...)`, inherits to `(property O Tuberculosis)` and **cannot come back down** -- a subrelation licenses the upward step only. The property shape proves in 1.5 seconds and the attribute shape gives up, which is how the pair is written. The inference is sound and the omission is an incompleteness, not a modelling choice: `(attribute O A1)` already establishes by its own domain that O is an `Object`, so `(attribute O A2)` follows and it is one axiom in Merge.kif. It is not added here, because a general rule about SUMO's core relations does not belong in a medical file, and the discovery corrected a claim of section 236's that had read the inheritance the convenient way. **Thirteen of thirteen, with five negative controls** |
| MDC638-MDC650 | level2-grade | **the severity grading applied, and applying it corrected one claim and sharpened another.** Section 235 built `conditionSeverity` and applied it to nothing, which left two claims untestable. N18 and J45 are where ICD-10 grades most explicitly. **The staging claim was right and understated, and ICD-10 says so in its own titles**: "stage 2 (mild)", "stage 3 (moderate)", "stage 4 (severe)". The classification does not treat stage and grade as rivals -- it DEFINES the stage by a filtration rate and GLOSSES it with a severity word, which is the relation a measurement bears to a grading. So they are separate properties and ordered, the measurement determining the grade, exactly as the site's two forms turned out to be ordered in section 237. MDC638 is the band and MDC640 the gloss, both from the same code. `glomerularFiltrationRate` takes `burnSurfaceFraction`'s shape, and the stages are `precision` bounds in T31's pattern rather than five terms. **The severity claim needed its scope cut**, and ICD-10 shows where: only three of the five stages carry a severity word. Stage 5 has none because it is past severe -- a fourth band would not be a worse case of the same thing -- and stage 1 has none because it is **the one stage not defined by the rate at all**, being damage with filtration still normal, so no band is written for it. MDC642 asserts that absence. `DiseaseSeverityAttribute`'s `exhaustiveAttribute` fact therefore means what it says and no more: three bands of that attribute, not three gradations a disease can have. N18.6 is the only one of the six subcategories given a term, by section 237's criterion -- what is true of end stage renal disease beyond the number is that it does not come back. **J45 is one ladder of four steps written as two words each**, and two of the six cells a severity-by-persistence cross-product would allow are missing: there is no moderate intermittent and no severe intermittent asthma, because being persistent is what makes a case moderate or severe. That absence is stated as two implications, the same move section 236 made on E10's missing hyperosmolarity column, and MDC646 and MDC647 are its two sides. The persistence needed a property of its own, `conditionCourse`, the third per-case relation after `conditionSeverity` and `conditionSite`; the three now divide the per-case facts between them -- how bad, where, and whether it lets up. J45's third level is deferred: SUMO has no term for an exacerbation or for status asthmaticus, and inventing both to finish a grid is the wrong order of work. **Thirteen of thirteen, with four negative controls** -- but MDC641 asserts a premise it should be able to derive. MDC640 derives the `conditionSeverity` from the code and MDC614 proves the step from there to the `attribute` in seconds; **chaining the two does not close**, and it still does not at five times the time limit, so the obstacle is saturation rather than depth. The general form constrains any consumer of this file: **the obstacle is the size of the search space, not the shape of the rule** -- `tests/Chaining/CH13` states these same two rules as bare premises against Merge.kif alone and closes the chain in about a second, and CH01-CH12 chain through several rules there too. The chain fails only once this suite's own `MedicalConditions.kif` is in scope, and at five constituents as readily as at twelve. The earlier wording here blamed the four-premise code-triggered rule and was wrong. It joins MDC619 and MDC492 as a thing these provers will not do IN THIS KNOWLEDGE BASE |
| MDC651-MDC662 | level2-cause | **the last sizeable level-2 property, and most of it was already built twice over.** 357 subcategories add a cause, and they divide by what KIND of thing the cause is. **The condition causes need no new relation, because they are `diseaseComplication` read from the other end**: "gout due to renal impairment" and "renal impairment with gout" are the same fact, and ICD-10 files the first under the gout and the second under the kidney. So a good part of these 357 and the 839 counted as complications in section 234 are one property, stated once. **The substance causes do need one, and the asymmetry is the finding.** `diseaseSubstance` is universal -- its own axiom says every patient has ingested the substance -- so `(diseaseSubstance Gout Lead)` would assert that every gout patient has swallowed lead, while `(diseaseComplication ChronicKidneyDisease Gout)` asserts nothing false, being a modal claim about kidney disease rather than about gout. **A condition cause can be stated of the kind and a substance cause cannot**, because of which end the universal falls on; MDC656 is that as a control. `conditionSubstance` is therefore per case, **which makes four per-case relations, and at four it is the result of the pass rather than a series of accidents: at the first level ICD-10 names kinds and at the second it describes cases.** The third kind of cause is epistemic -- idiopathic gout is gout whose cause nobody found -- so M10.0 goes to `ICD10Coding` and `knows`, joining R69, T74-against-T76 and Y21-Y33, and it is the first such block outside chapters XVIII to XX. MDC661 and MDC662 are its two halves: the gout is real, and the coder knows of no cause. M10 is the smallest category in ICD-10 that exercises the whole property, which is why it was chosen. I15 is the reversal at scale, and it is where `diseaseComplication`'s documentation gets tested: section 234 declined to assert asymmetry and gave this exact pair as the reason, so both directions of kidney disease and blood pressure are now asserted (MDC657), ICD-10 coding each as its own category, while MDC658 shows the relation is not symmetric either. **Twelve of twelve, with four negative controls** -- but MDC660 was written as a fifth control and was wrong. It assumed I10 and I15 are disjoint conditions; they are not, and chapter IX had already written `(=> (attribute ?ORG SecondaryHypertension) (attribute ?ORG HighBloodPressure))` and said as much in its documentation. The prover returned a FALSE VERDICT and the test was at fault. It is kept, flipped, for what it incidentally shows: **it is a two-rule chain and it closes in under a second**, so chaining as such is not MDC641's obstacle. CH13 later settled what is: the ambient axiom count, not the rule's shape. That also corrected the "local workaround" framing in sections 241 and 245, and then counting corrected the correction: chapter IX wrote its implication INSTEAD OF a `subAttribute` fact rather than alongside one, so it is no evidence of a practice. **This file states 168 `subAttribute` facts and, before section 245, exactly one had the matching `attribute`-shaped implication written out.** The other 167 entail nothing in the shape the file reasons in, which is a much larger consequence of the Merge.kif gap than the two tests suggested. The sumo-ddx session then measured the same thing from the other side: of its stated site and pathogen rows Vampire proves 940 of 1,023, and of the rows inherited through `subAttribute` only 6 of 42 |
| MDC663-MDC672 | subtype-inheritance | **168 `subAttribute` facts that did no work, and the fix the maintainer chose over the obvious one.** Merge.kif states `subAttribute`'s inheritance over `property`, and `attribute` is a `subrelation` of `property`, so `(attribute ?ORG ?CHILD)` rises to a property, inherits to the parent as a property, and cannot come back down -- a subrelation licenses the upward step alone. Everything in this file is written with `attribute`, so a patient with a subtype was not a patient with its parent in the shape the file reasons in. Measured both ways: 168 `subAttribute` facts with exactly one matching implication, and, from the sumo-ddx side, **nought of 42 matrix rows proved through a `subAttribute` link** -- the six that prove are each proved from the child's own facts with the parent never entering. **The obvious fix, bringing `property` back down to `attribute` under an `Object` guard, was rejected: it is a general claim about SUMO's core relations, and it would propagate everything.** What a subtype inherits is not all of it. So the inheritance is stated PER RELATION, which is 50 axioms and the better bargain, because stating it relation by relation is what makes it possible to withhold. The criterion, applied from each relation's own documentation rather than from an impression of it: **a relation descends if what it asserts is a claim about every patient or a modal claim about patients, and does not descend if what it asserts is how the disease is ACQUIRED or a PROPORTION over the population that has it.** Fifty descend; five do not. **MDC666 is the test that justifies the whole approach**: plague is carried by the flea, and pneumonic plague is carried person-to-person through the air by no flea at all, so a blanket descent would have asserted the flea of it. MDC667 withholds `diseaseSymptomFrequency`, a share of a population not being a share of a subpopulation, and MDC668 shows the asymmetry that creates and that it is correct -- a subtype inherits WHICH findings its parent shows, not HOW OFTEN. 331 facts across the knowledge base become derivable, `(diseasePathogen PulmonaryTuberculosis MycobacteriumTuberculosis)` among them. **Nine of nine, three negative controls, and all 132 pre-existing controls re-run against the change: none flips.** Two caveats are in the file's prose rather than only here. The exclusions cost this file nothing, because every child of a transmission- or vector-bearing parent already carries its own route and `PneumonicPlague` carries two that differ from its parent's -- luck rather than foresight. And **the axioms make facts derivable without making them usable in a further step**: MDC663 derives the pathogen in under a second and MDC671 shows that fact reaching a patient in under a second, and the two together do not close, so MDC668 and MDC671 each assert a premise the file now derives. A consumer that materializes the inherited facts gets the benefit; one that expects a prover to find them en route to a patient-level conclusion does not. **MDC672 is the one that makes a twenty-chapter-old paragraph true.** Chapter IV asserted `(diseaseExcess Diabetes Glucose)` once and wrote that "because SUMO propagates an attribute up a `subAttribute` chain, the single fact reaches both types and the gestational form without being repeated". It did not -- that is this whole section's subject -- and it does now, by the other route: the fact descends to the subtype rather than the patient rising to the parent. The paragraph is left standing with its correction beside it rather than quietly rewritten |
| MDC673-MDC680 | side | **the largest thing ICD-10 records below the category, and it needed nothing new.** A hundred and one subcategories say right, left, bilateral or unilateral, and below the second level there are twenty-two thousand more. SUMO's `BodySideFn` takes a side and a kind of paired `BodyPart` and returns the kind on that side; `BodyPart` is a subclass of `AnatomicalStructure`, which is what `conditionSite`'s third argument takes, so `(conditionSite ?PATIENT OvarianCancer (BodySideFn Right Ovary))` typechecks as written. No term and no relation was added. **Four words say four different things and only two of them are a side.** A named side is `conditionSite` with `BodySideFn` (MDC673). Bilateral is the conjunction of the two and wants no term for itself (MDC676). Unilateral is a COUNT, since ICD-10 does not say which side, so it is written as a disjunction (MDC678). And **a part whose NAME contains the word is not a laterality at all** -- the left ventricle, the left bundle branch, the left colon -- because there is no pair for it to be one of, and `(BodySideFn Left Ventricle)` would assert a pair that does not exist (MDC680). A fifth trap is not a word: "cleft" contains "left", so C10.4 and the whole of Q35-Q37 answer a naive search. **Eight of eight, three negative controls**, and two of them record things that do not follow. **MDC679:** `BodySideFn`'s only axiom says a right kidney is a kidney, and nothing connects the side argument to any property of the instance, so the `contraryAttribute` of `Left` and `Right` cannot reach it and **a right kidney is not provably distinct from a left one** -- a gap in Mid-level-ontology.kif, recorded not fixed. **MDC674 names a plain class where this section's facts name a function**, because written with `(BodySideFn Right Ovary)` it fails and written with `Ovary` it passes in a second, and asserting the patient is an `Organism` makes no difference. So **a function term as `conditionSite`'s third argument does not discharge through `conditionSite`'s own axiom**: the side is recorded, and the anatomical consequence does not follow from it. That is the third shape of one finding, after MDC641's two-rule chain and MDC671's inherited fact |
| MDC681-MDC688 | pathogen | **the last and smallest of the properties a subcategory records, and the fifth per-case relation.** `diseasePathogen` cannot carry it for the reason `diseaseSite` could not carry a site subcategory: its axiom is universal over patients, so `(diseasePathogen Shigellosis Shigella)` is true and `(diseasePathogen Shigellosis ShigellaSonnei)` would be false of the three patients in four whose shigellosis is something else. `conditionPathogen` is the per-case form, ordered against the kind-level one the same way the site's two forms are -- what is true of the kind is true of each case (MDC684) and never the reverse (MDC685). **At five relations the pattern is worth naming rather than repeating**: `conditionSeverity`, `conditionSite`, `conditionCourse`, `conditionSubstance` and `conditionPathogen` differ only in what their third argument is, and each exists because ICD-10's second level describes a patient where its first level names a kind. They are deliberately not generalized into one relation, because their third arguments have different sorts and the sorts are what catch the errors. **The words mislead here as they did for the side**: A02.0 to A02.2 are salmonella enteritis, sepsis and localized infection -- one organism at three extents, which is the site (MDC688). Six terms: the relation, the three `Shigella` species SUMO lacked, and the two cholera biovars, which are the finest distinction ICD-10 draws anywhere in the organism -- el tor displaced the classical biovar and carries more asymptomatically, which is what made the seventh pandemic the one that would not end. **A03.0 is the nearest thing to a term this block refuses**: Shigella dysenteriae type 1 makes `ShigaToxin`, which is something true beyond the organism and so passes section 237's test, but what the sentence describes is a TOXIN and `diseaseToxin` is the property for it, so no term is minted and no fact written, the toxin being per-case too. **Eight of eight on the first run, three negative controls** |
| MDC689-MDC692 | agent-role | **four classes in WMD.kif that could have no instances, and the modelling mistake behind them.** `BacterialAgent` is declared `(AgentOfOrganismFn Bacterium)`, which resolves through `BiologicalAgent` and `BiochemicalAgent` to `BiologicallyActiveSubstance` and so to `Substance`; `SalmonellaTyphimurium`, `GiardiaLamblia`, `YersiniaPseudotuberculosis` and `BacillusCereus` were declared subclasses of it. SUMO holds `CorpuscularObject` and `Substance` disjoint and every `Organism` is a `CorpuscularObject`, **so each of the four was a class that can have no instances**, and the full-knowledge-base validator does not catch it, an empty class being consistent. **The fix is the distinction the maintainer named: being a biological agent is a ROLE and not a kind of organism.** Anthrax and Marburg virus are organisms whatever anybody intends by them; what makes a quantity of either into an agent is that somebody prepared it in order to injure people. So the four are declared as the organisms they are -- three `Bacterium` and one `Protozoa` (MDC689) -- `BiologicalAgent` now carries that purpose as a `hasPurpose` axiom, from which Merge.kif's own axiom gives a `hasPurposeForAgent` and so the cognitive agent whose purpose it is, and their four facts about use as agents are restated of the preparation that `AgentOfOrganismFn` returns for each, which is the form all 114 such facts in the file now take. **Two assertions were needed to keep those facts working.** `AgentOfOrganismFn` is now declared monotone over `subclass`, which does not follow from its existing axiom because that axiom is a necessary condition and not a sufficient one, and `BacterialAgent` is declared to coincide with its value at `Bacterium` rather than merely to be contained in it. Together they put `(AgentOfOrganismFn SalmonellaTyphimurium)` under `BacterialAgent` (MDC691), without which the file's rule deriving `BacterialDisease` from an agent's syndrome would have stopped firing for every re-homed species. `AerosolizedBacillusAnthracis` is the one species-level class that stays a `BacterialAgent`, and belongs there because it is a preparation and not an organism -- milled spores, an `Aerosol` (MDC690). **MDC692 is the control that is the point**: the organism itself is not a biological agent, which is what distinguishes the role from the kind. **Four of four, one negative control.** Five misspelled `&%` links in the same file are corrected alongside (`ChorineGas`, `StaphylococcalEnterotoxicB`, `LaCrossEncephalitis`, `Micotoxin` twice), each resolving to a term declared in that same file, and a duplicated assertion is resolved by stating the aerosol's delivery and syndrome of the aerosol rather than of the organism |
| MDC693-MDC697 | agent-role | **finishing the role model on the two sibling classes, and a claim withdrawn after measuring it.** `ViralAgent` and `FungalAgent` were subclasses of `ToxicOrganism` and of `Virus` or `Fungus`, so they were classes of ORGANISM. Nothing was inconsistent on that account -- which is why the four empty classes were under `BacterialAgent` and not under these -- but it made `MarburgVirus` a biological agent by declaration, whether or not anybody had ever prepared any, and that is what the role model denies. Both are now declared to coincide with `AgentOfOrganismFn`'s value at `Virus` and at `Fungus`; eleven virus classes move to `Virus` (MDC694) and **not one fact had to be rewritten**, because all 114 of the file's agent facts were already stated of `AgentOfOrganismFn`. No class at all was declared under `FungalAgent`. The `ToxicOrganism` claim is **dropped and not relocated**: for the eleven viruses it asserted, through that class's own axiom, that every one of them contains a `Toxin`, which is not how a virus harms anything, and keeping it beside the preparation would have made both classes empty for exactly the reason the four under `BacterialAgent` were. The `Mycotoxin` axiom's premise moves from `FungalAgent` to `Fungus`, a toxin being secreted by the organism whether or not anybody prepared it, and four `externalImage` facts in `pictureList.kif` move to `Fungus` -- one of them a photograph of brewer's yeast, which is not a weapon. **MDC697 is a negative result, recorded rather than hidden.** WMD.kif's rule concluding `ViralDisease` from an agent's syndrome **was structurally incapable of firing before this change** -- the species facts were stated of `AgentOfOrganismFn`'s values and `ViralAgent` was a class of organism, so nothing was ever both -- and **it is capable now and still does not close**. `AcquiredImmunoDeficiencySyndrome` is the only syndrome in the file whose `ViralDisease` membership is not asserted some other way, and it times out at 60 seconds and again with MedicalConditions.kif unloaded. **The bacterial twin looks as though it fires and does not**, which is the finding that corrected the claim this row would otherwise have made: `(instance TyphoidFever BacterialDisease)` proves in 1.5 seconds and goes on proving with that rule deleted, the route being one step through `(=> (diseaseMedicine ?DISEASE Antibiotic ?PROCESS) ...)` and a `diseaseMedicine` fact on typhoid. There is no antiviral counterpart, so the viral side has nothing to fall back on, and `(instance TyphoidFever ViralDisease)` times out, so this is not a prover proving whatever it is asked. **So neither rule is known to have derived anything, before or after, and what this change buys is the removal of an obstacle and not a conclusion.** Five of five, three negative controls |
| MDC698-MDC711 | mechanism | **the first block of the first chapter taken to the second level, and the first to reach zero pending there.** A00-A09 has sixty subcategories and twenty-six were pending; all twenty-six are now resolved, fourteen by a term, six as site variants of `Amebiasis` and two as serovar variants keyed to the coding act, which is what ICD-10 letter code S managed at level 1 and no block had managed at level 2. **The whole of A00-A09 is indexed by the ORGANISM**, so at the first level the organism is the condition and `diseasePathogen` carries it. **The second level is where the MECHANISM appears, and A04.0-A04.3 are the clearest case in the classification: four codes, ONE SPECIES, four mechanisms** -- adheres and effaces, secretes an enterotoxin, invades the lining, secretes `ShigaToxin`. `diseasePathogen` cannot separate them because the pathogen is the same, and neither can `conditionPathogen`, which section 248 wrote for the case where the species differs. **And no new relation is needed**, which is the result worth having and the one section 247 reached for the side: `diseaseToxin` says what poisons and `diseaseProcess` says what happens, and between them they separate all four (MDC700, MDC701). Only two processes had to be named, SUMO having had `Dysentery` and `SecretoryDiarrhea` but no term for a bacterium sticking to a surface or getting inside one -- and the pair is distinguished by one predicate, an adherent bacterium being `connected` to the lining and an invasive one `located` in it. `Enterotoxin` is declared as the genus SUMO lacked while carrying two of its species, and `CholeraToxin` is placed under it, so A04.1's toxin and the toxin of a disease written 250 sections earlier now share an axiom (MDC702, MDC709). **A05 is the same idea one category up** -- an intoxication is not an infection, the toxin being made in the food beforehand -- **and two of its five members are not intoxications**: Vibrio parahaemolyticus invades and Vibrio vulnificus reaches the blood. Both are declared against the category they are filed under, because what ICD-10 groups a code with is a fact about ICD-10. **`docaxiom.py` earned its place twice here**: both A05 conditions were declared `ToxinMediatedDisease` with no `diseaseToxin` fact, which that class's own axiom requires, and the second pass caught it (MDC707). **A07 holds the new terms, and giardiasis needed no new organism**: `GiardiaLamblia` had been in WMD.kif since before this file existed, as a weapon agent with its documentation calling it a bacterium, and both were corrected in the two commits before this one -- so the term is usable as a `diseasePathogen` for the first time (MDC704). `WaterborneTransmission` was missing from SUMO and is the route three of A07's five take; **declaring the `subAttribute` was all it needed**, a rule at line 263 of this file having generalized routes since long before. **MDC705 was written as a control and was wrong**, which is the correction worth recording: I expected the new route not to reach `IngestionTransmission` because section 246 withheld `diseaseTransmission` from subtype inheritance, but that exclusion is about a `subAttribute` of the DISEASE and this is a `subAttribute` of the ROUTE. FALSE VERDICT in 0.84 s, and the rule was found before the explanation was written. **Fourteen of fourteen, four negative controls.** Four typing errors were caught before the file was written and a fifth by the validator, all of them the same mistake: `Diarrhea` and `GastrointestinalHemorrhage` are `DiseaseOrSyndrome` instances and not process classes, `AcuteKidneyInjury` and `Dysentery` are process classes and not attributes, and `ToxinMediatedDisease` is a class and not an attribute. `Sepsis` could not be used with `diseaseComplication` at all, being declared a `subclass` of `AutoImmuneDisorder` -- one of the class-shaped conditions catalogued earlier and still not corrected, and not an autoimmune disorder either |
| MDC712-MDC723 | docaxiom | **a term whose documentation said more than its axioms did, and the check that finds the next one.** `Osteonecrosis` carried 575 characters of prose and ONE implication, and three claims in it were asserted nowhere: that the `Ischemia` CAUSES the `Necrosis` rather than merely accompanying it, that the three sites the condition occurs at are each fed by one named vessel, and that the dying is painless while the collapse is not. **`docaxiom.py` structurally cannot see this.** That tool checks whether the `&%`-linked terms in a documentation string co-occur with the term in some axiom, and every link in this one did; the unformalized claims were the sentences with no `&%` links at all. `thinaxioms.py` is the complementary check -- documentation length against the number of implications mentioning the term -- and on the current file it reports 156 terms with no implication and 180 with exactly one, out of 1,550. **The anatomy was almost all there already**: `arteries.kif` has the three vessels, `Anatomy.kif` has `ScaphoidBone` and the `suppliesBlood` relation, and what was missing was the heads -- SUMO names the femur and the humerus but not their heads, and the head is the part that dies, a shaft having a nutrient and a periosteal supply and surviving the loss of either (MDC716). Note the name hazard the documentation records: `HeadBone` is a bone OF the head, the opposite reading. **The single supply is written as a closure and not as a count**, `KappaFn` cardinality not being provable here: every artery supplying the part is `connected` to one of the named kind (MDC721). **The first form of that axiom excluded the named vessel with `(not (equal ...))` and the prover gave up on it in 15 s**, which is the `equal` weakness this backend is known for; `connected` being a `ReflexiveRelation` the exception is unnecessary, and `connected` not being transitive, dropping it leaves the claim with its content -- sharing a boundary with a medial femoral circumflex artery is what being its branch amounts to. **The scaphoid is written one level up and this corrects the prose**: its distal tubercle takes the superficial palmar branch as well, so the part with no supply of its own is the proximal pole rather than the whole bone, and with no term for the pole the closure is asserted of the `RadialArtery`, which both branches come from. **The painlessness is the pair MDC717 and MDC720**: the `Necrosis` causes no `Pain`, asserted because an absence of facts says nothing, and a `Breaking` of the necrotic bone does cause it (MDC718), so a patient with the condition and nothing else is not entailed to be in pain -- which is why it presents months late. **No `diseaseSite` fact was written for the three sites, and MDC723 is why.** That relation reads CONJUNCTIVELY -- its axiom gives every patient a pathologic process in every site listed -- so adding the femoral head would have claimed that every osteonecrosis is in it, false of the drug-induced osteonecrosis of the jaw at M87.18. **This is a defect the file already has**: `(diseaseSite Osteonecrosis Femur)` and `(diseaseSite Osteonecrosis Humerus)` were both there and together make exactly that claim, and `Amebiasis`'s own documentation names the colon, liver and lung as alternatives while the relation reads them as a conjunction. Not touched here; it needs a decision about a disjunctive sibling. **One claim is left in prose with the reason in the documentation**: that the joint above the collapsed bone is lost. SUMO has no term for an anatomical joint -- `JointPain` is a `DiseaseOrSyndrome` and `MechanicalJoint` is a machine part -- so writing it would have meant asserting it of a term that does not mean it. **And one validator defect found by the baseline moving.** The closure axioms first used `connectedBodyPartTypes`, whose third argument is a `subclass` of `Organism`, and the validate came back at 726 against the 723 baseline: the checker rejects `Human` there, **409 times across the existing knowledge base**, although `(subclass Human Organism)` is a theorem from Merge.kif alone in 0.36 s through Hominid, Primate, Mammal, WarmBloodedVertebrate, Vertebrate and Animal. **The diagnosis recorded here first -- that the check does not compute the transitive closure -- was wrong, and the correction is in sigma-rs 81fe259.** The closure is computed correctly: a minimal KIF carrying the whole chain produces no such error, and probing every class in it showed `Hominid` passing while only `Human` failed. `(instance Human BiologicalSpecies)` at Merge.kif:16132 with `(subclass BiologicalSpecies SetOrClass)` at Merge.kif:17974 makes `Human` denote a class by way of a metaclass under `SetOrClass`, and the checker's `is_class` accepted `instance` edges only into `Class` or below. Nine symbols in the constituents are both subclass and instance -- Cattle, Chicken, DomesticCat, DomesticDog, Donkey, Horse, Human, Pig and Sheep -- and all nine are instances of `BiologicalSpecies`. Widening the walk to accept `SetOrClass` takes the full-SUMO baseline from 723 errors to 239 with no new error reported, so two thirds of it was that one false positive. **Twelve of twelve, four negative controls** |
| MDC724-MDC741 | zoonosis-forms | **A20-A28 at the second level, and the block's twenty-six pending subcategories go to zero: seventeen mapped and nine variant.** **A subcategory here names the FORM the disease takes, and the form is decided by the ROUTE the organism came in by**: a spore in a cut, breathed in or swallowed is cutaneous, pulmonary or gastrointestinal anthrax, and tularemia's five are the same list with the eye and the typhoidal form added. Each form earns a term for the reason `PulmonaryTuberculosis` did, the route being true of every case beyond the site, and section 246 deliberately does not pass `diseaseTransmission` down. **The finding is at the first level**: the parents were written from their commonest form, so `Anthrax` had the `Skin`, `Tularemia` the `LymphNode` and the ulcer, `RatBiteFever` Streptobacillus as its only pathogen and `Leptospirosis` the liver and kidney of Weil's disease -- each universal by `diseaseSite`'s axiom and each false of a form the second level names. Section 246 had been passing them down: **MDC727 asked as a positive proves against master's file in 1.66 s**, so `(diseaseSite InhalationalAnthrax Skin)` was derivable, and with the fifteen facts moved to the forms it no longer is (MDC727, MDC736). The non-forms are rules keyed to the coding act -- a site of one case (A20.1), a complication (A20.3, MDC730), a `Sepsis` (A22.7, A26.7, MDC739), a species (A23, MDC731, MDC732) -- and **A24.2 is a duration, which needed the block's one new relation, `conditionChronicity`**, because `DiseaseCourseAttribute` is exhaustive over intermittent and persistent and a chronic case may be either (MDC733, MDC734). It also states what section 249 claimed for A06.0 and A06.1 and could not (MDC740). **One typing error from the last block fixed**: `VibrioVulnificusInfection`'s rule made a `Sepsis` an attribute, and `Sepsis` is a `PathologicProcess`. **Eighteen of eighteen native, six negative controls.** MDC738 gave up at 19 s while its `diseasePathogen` fact proves alone in 1.6 s and the rule is one step; restating the fact as a premise, as MDC671 does, closes it in 1.6 s, and the test is written that way and says so |
| MDC791-MDC800 | site-modality | **the relation that read conjunctively, and the 901 facts stated through it.** `diseaseSite` is universal over patients, so two facts of it for one disease say that EVERY patient is damaged at BOTH sites. That is right where the sites nest or go together -- `Lung` and `Alveolus`, `Kidney` and `Nephron` (MDC799) -- and false where they are alternatives, and **the file had been using it both ways**. Its own documentation gave `Amebiasis` at the colon, the liver or the lung as the example, in a per-case reading its axiom does not have, and that sentence is what misled the later uses; it is corrected here. **The fix needed no new idiom**: `diseasePossibleSite` takes a `modalAttribute` with `Possibility`, as the `Leptospirosis` lung axiom of section 257 already wrote by hand, and `diseaseSite` is declared a `subrelation` of it, **which is the same ordering `diseaseProcess` and `processSymptom` already had for processes** -- the distinction this file had drawn for what a disease does and never for where it does it. So a certain site is also a possible site (MDC791) and never the reverse (MDC792). **MDC793 and MDC794 are the pair that matters**: a certain site still entails a lesion and a possible one no longer does -- before this change every amebiasis patient had an abscess of the liver AND the lung AND the brain AND the skin, nine infections in ten causing no illness at all. **Both were re-pointed at `Cholera` by the commit that followed**, which found that amebiasis keeps no certain site either: its colon was kept here on the ground that the organism is swallowed and emerges there in every case, and that conflated the infection with the disease, a patient coded A06.4 for an abscess of the liver needing no lesion of the colon. **Nineteen conditions converted, fifty facts**: the four the A20-A28 run reported (`Brucellosis`, `Melioidosis`, `Glanders`, `Amebiasis`), `Osteonecrosis` from the commit before it, and fourteen ICD-10 neoplasm grouping categories where a tumour is at one of the listed organs by definition (MDC798). Five keep a universal site beside the possible ones and fourteen now entail no organ lesion at all, none of their sites being true of every case (MDC800). **141 conditions still carry more than one `diseaseSite` fact and are NOT reviewed**, each needing a clinical judgement this commit does not make; they are listed with the three shapes to sort them into in `MedicalConditions-diseaseSite-triage.tsv`. **Ten of ten, four negative controls.** Test numbers start at MDC791, reserved as the highest on `origin/master` plus fifty, after a scheduled run and this session collided on MDC712 earlier the same day |
| MDC851-MDC860 | process-modality | **the same defect in the process relation, and the relation that was waiting for it with no axiom.** `(diseaseProcess Amebiasis Dysentery)` said every amebiasis patient has dysentery, and **ICD-10 refutes it directly**: A06.2 is *amebic nondysenteric colitis*, a coded subcategory of the same term, and the term's documentation adds that nine infections in ten cause no illness at all. `processSymptom` was already there to hold it -- `diseaseProcess` is declared a `subrelation` of it and its documentation in Medicine.kif says "a possible manifestation" -- **but it had no axiom at all**, so its 263 facts across the knowledge base asserted nothing derivable and moving a fact into it would have lost the content rather than weakened it. The axiom is written first, in the form `diseasePossibleSite` uses for the same modality, and **it gives content to all 263 at a stroke** (MDC852, MDC853). All four amebiasis processes move, and cholera's diarrhea is untouched to show the strong relation still bites (MDC854). **That test needed the `diseaseProcess` fact restated as a premise**, as MDC671 and MDC738 are: without it the conjecture times out at 60 s, and **it times out identically against `origin/master` without this block's axiom**, so the weakness is in reaching the fact and not in anything changed here. Restated, it closes in 0.91 s. **The sharpest case of the conjunction is a sex-specific organ**, which `diseaseSite`'s documentation now states: the axiom says the patient HAS a part of the kind named, so a `diseaseSite` fact giving `Gonorrhea` the `Uterus` says every patient with gonorrhea has a uterus (MDC855). **Nine conditions asserted such a site beside one that is not sex-specific, and six were wrong** -- `ChlamydialInfection`, `Gonorrhea`, `Trichomoniasis`, `ZikaFever`, `IntersexCondition` and `Listeriosis`, the last keeping its gut because the organism is swallowed in every case (MDC859, MDC860). The three that are right name conditions a patient cannot have without the organ: `ObstructedLabor` (MDC858), `Preeclampsia`, and the newborn affected by a placental complication. **MDC856 corrects the commit before this one** and MDC791 and MDC793 are re-pointed at cholera because of it. **Ten of ten, five negative controls** |
| MDC911-MDC914 | names | **one term for each of two duplicated conditions, and two terms clinical text needs.** `GestationalDiabetes` is merged into Medicine.kif's `DiabetesGestational`, which now takes its code, site, excess and its place among the `PregnancyRelatedCondition`s, so that a patient with it is `Pregnant` (MDC911). `HeartPalpitation` is merged into `HeartPalpitations`, and whoever experiences such a process has the finding `Palpitation` (MDC912). `PhysicalExamination` is new: its examiner perceives the patient (MDC913). `Epigastrium` is new: a person's epigastrium overlaps their `Stomach` (MDC914). The block also gives English names clinical case text uses ("enlarged liver", "swollen lymph nodes", "racing heart", "jaundiced", "coughing up blood") and drops the article from `Fever`'s and `Goiter`'s names |
| MDC965-MDC984 | site-modality | **all 135 multi-site conditions reviewed against their own documentation, and 73 of them were wrong.** The split of `diseaseSite` from `diseasePossibleSite` fixed nineteen conditions and left the rest of the file unreviewed: 135 conditions carried more than one `diseaseSite` fact, and under the conjunctive axiom each says EVERY patient is damaged at EVERY site listed. **126 facts moved and 62 conditions were left alone**, and what separates them is whether the sites NEST (a `Glomerulus` inside a `Kidney`, an `Alveolus` inside a `Lung` -- 23 of the 62), go TOGETHER in every case (the `Enthesis` and the `SpinalColumn` of an `AnkylosingSpondylitis`), or are ALTERNATIVES. **The alternatives were mostly stated as such in the prose the axioms contradicted**: "in the &%Liver or the &%Lung" of an `Echinococcosis`, "the &%Brain or the &%SpinalCord" of an `Encephalomyelitis`, "whichever organ it settles in" of an `Amyloidosis`, "an inflamed &%Testis or &%Epididymis" of an `Orchitis`, "an &%Ovary or &%FallopianTube built wrongly" of an `OvarianMalformation` -- six conditions whose documentation contains the word *or* joining the two sites the axioms had conjoined. **The flagship is `SystemicLupusErythematosus`**, whose documentation says the disease "can appear in any organ and in almost any combination, which is why it is diagnosed on a list of criteria rather than on a finding", and which carried five `diseaseSite` facts: the axioms had said the exact opposite of the prose, joint, kidney, skin, heart and brain damage in every patient. MDC966 and MDC967 are that claim gone, MDC968 what replaced it. **Two conditions were wrong about whether the site is damaged at all rather than about how often**: `Flatulence`, whose documentation says the finding "is not about the anus it leaves by", and `PlacentaPrevia`, whose says "nothing is wrong with the placenta itself" -- the defect there is position and not pathology, so it keeps no certain site. **23 conditions now carry no certain site**, which is the `Osteonecrosis` precedent of MDC723: a disease whose sites are all alternatives states them all weakly and keeps the argument in its documentation. **What was kept on purpose**: `PrimaryTuberculosis` keeps both sites because its documentation argues for them -- "the focus and the node are the primary complex, and a case with only one of them is something else" -- and MDC975, MDC976 and MDC983 check that the strong reading survives where it was meant to. `MiliaryTuberculosis` keeps four of five, being defined by having seeded every organ, with only its `Meninges` moved as those are a third of adults. **Twenty of twenty, eleven of them negative controls** |
| MDC1035-MDC1039 | findings | **findings clinical case reports name that SUMO had no term for** (section 259 of MedicalConditions.kif): that `Hepatosplenomegaly` is both enlargements (MDC1035), that `Pancytopenia` includes `Thrombocytopenia` (MDC1036), that `EpigastricPain` is `AbdominalPain` (MDC1037), that a patient with `Rigors` experiences `Shivering` (MDC1038), and that `NightSweats` is `Sweating` (MDC1039). The block also adds `diseaseCellExcess`, the counterpart of `diseaseCellShortage`, for `Leukocytosis`, `Neutrophilia` and `Thrombocytosis` |

One hundred and eighty-two are negative controls that must not prove: MDC020 (cholera is not
vector-borne), MDC021 (cholera is not a viral disease), MDC031 (yaws is not
passed from mother to child), MDC038 (Creutzfeldt-Jakob disease has no
pathogen), MDC039 (Lyme disease has no toxin), MDC047 (nothing is mapped to
A04), MDC059 (a food-borne disease need not have come from excrement, which
is what keeps the routes apart), MDC082 (nothing is mapped to C80), MDC083
(a melanoma is not a carcinoma), MDC090 (a carcinoma in situ of the breast is
not a cancer), MDC097 (nothing is mapped to D49), MDC107 (sarcoidosis has
no pathogen), MDC112 (hyperthyroidism is not a shortage of thyroid hormone),
MDC116 (type 2 diabetes is not a shortage of insulin), MDC127 (nothing is
mapped to E07), MDC132 (a patient with a delusional disorder does not
hallucinate), MDC146 (a hallucination does not confer nicotine dependence) and
MDC147 (nothing is mapped to F99), MDC166 (a transient ischemic attack is not
a stroke), MDC167 (epilepsy has no pathogen), MDC187 (nothing is mapped to
H57), MDC188 (a cataract is not an inflammation), MDC196 (an inflammation of
a cornea is not thereby a keratitis, the converse none of the seventeen classes
claims), MDC215 (a narrowed neck artery does not mean the brain has died, which
is the whole content of I65), MDC216 (nothing is mapped to I99), MDC235 (an
acute bronchitis is not chronic obstructive pulmonary disease, which
`Mid-level-ontology.kif` asserted that it was), MDC236 (nothing is mapped to
J99), MDC243 (a gallstone in someone is not a part of them, which is the whole
of what `diseaseCalculus` says and the only thing that tells a stone from a
growth), MDC255 (someone with functional dyspepsia has no ulcer in the stomach,
which is what makes K30 a category defined by what is not found), MDC256
(nothing is mapped to K95), MDC259 (an irritant contact dermatitis does not
mean the patient is allergic to the irritant, which is the whole of what
separates L24 from L23), MDC271 (alopecia areata leaves no scar, which is what
makes the scarring hair loss of L66 a different category), MDC275 (someone
with pruritus has no rash, which is the definition of L29), MDC276 (nothing
is mapped to L99), MDC280 (pseudogout puts no urate in the joint, which is the
whole of what separates M11 from M10 and is decided by looking at the fluid),
MDC290 (osteoporosis puts no bone inside a muscle -- the same ground shape as
MDC291, which is how MDC291's proof is known to use the real
`diseaseEctopicTissue` fact) and MDC296 (M99 is mapped but is given no
`diseaseTissue`, because ICD-10's own note is that the category asserts a
disturbance of movement and nothing about tissue), MDC300 (hematuria puts no
protein in the urine, which is the distinction the whole first block of
chapter XIV is sorted by), MDC307 (a pelvic infection puts no endometrial
tissue in an ovary -- the same ground shape as MDC306, which is how MDC306's
proof is known to use the real `diseaseEctopicTissue` fact), MDC316
(nothing is mapped to N29), MDC332 (pre-eclampsia puts no protein in the
amniotic fluid -- the leak is into the urine, and the two fluids are what
chapter XV keeps apart), MDC336 (an ectopic pregnancy implants nothing in the
uterus, which is the whole of the category), MDC349 (nothing is mapped to
O9A), MDC353 (a human baby is not thereby a newborn: the four weeks are
narrower than the year, so the `subAttribute` runs one way only), MDC361
(hemolytic disease does not entail kernicterus -- broken red cells leave
bilirubin and bilirubin may reach the brain, but it is the quantity that
decides, and an entailment here would make the treatment of the whole
P50-P61 block pointless), MDC367 (neonatal jaundice puts no bilirubin in the
brain, the same chain asked at the other end, which is the difference between
the ordinary yellow infant of the third day and the rare one who is harmed)
MDC369 (a stillbirth is not a perinatal condition, because a perinatal
condition is one its patient bore while a newborn and a stillborn infant never
is one), MDC479 (fever, which HPO puts in cholera at 1 to 4 percent, is not an
obligate finding of it) MDC483 (nor, at 80 to 99 percent, of dengue), MDC612 (a type 1 diabetic is not thereby liable to the hyperosmolar state, which is the shape of the E10 column asserted rather than read off the grid), MDC621 (a case that is mild this week is not also severe this week) and MDC623 (a complication is not thereby a symptom), MDC628 (one patient is not every patient, which is the site bridge being one-way), MDC631 (tuberculosis as such is not a disease of the meninges), MDC634 (nothing is mapped to A18.5, the criterion of section 237 refusing a site out loud), MDC635 (a case may be at two sites at once, so the sites are not forced equal) and MDC637 (a subAttribute does not deliver an attribute-shaped conclusion), MDC639 (stage 3 is not in stage 4's band), MDC642 (stage 5 carries no severity word, because it is past severe), MDC647 (mild asthma is not thereby persistent, which is why J45 has two mild rungs) and MDC650 (mild intermittent asthma is not persistent, which is the whole of J45.2 against J45.3), MDC654 (M10.1 names lead and not a medicine), MDC656 (lead is not a cause of gout in general, which is why the cause is recorded per case), MDC658 (the aldosterone pair runs one way, so the complication relation is not symmetric either) and MDC662 (an idiopathic gout's coder knows of no substance that caused it), MDC666 (pneumonic plague is not carried by the flea, which is why the vector does not descend to a subtype), MDC667 (inhalational anthrax does not inherit anthrax's finding frequencies) and MDC670 (nothing runs upward: a parent does not acquire its child's facts), MDC677 (a right-sided code says nothing about the left), MDC679 (nothing makes a right kidney and a left kidney different things) and MDC680 (a left anterior fascicular block is not a side of anything), MDC683 (a flexneri code says nothing about the other three species), MDC685 (one patient's species does not become the disease's pathogen) MDC688 (nothing is mapped for salmonella enteritis, which is an extent and not an organism) MDC692 (a bacterium is not thereby a biological agent, which is the role distinction the WMD.kif correction turns on), MDC695 (nor is a virus), MDC696 (and the preparation is not the organism either, a fungal agent not being a fungus), MDC701 (the enteropathogenic pathotype is not toxin-mediated, which is the mechanism and not the species), MDC703 (one pathotype is not another), MDC706 (cyclosporiasis is not passed from person to person) and MDC708 (cereulide is not an enterotoxin, acting on the brain and not the gut), MDC719 (an ischemia of a whole humerus is not an ischemia of its head, the head being the part with one vessel), MDC720 (a patient with osteonecrosis and nothing else is not entailed to be in pain, which is the painless phase asserted), MDC722 (the vessel of the femoral head does not supply the humeral head, the sites being independent) and MDC723 (osteonecrosis does not entail necrosis of the femoral head, which is why no diseaseSite fact was written for it), MDC725 (a septicemic plague does not damage a lymph node, the absent bubo being what defines it), MDC727 (inhalational anthrax does not inherit the skin, which it did before this block), MDC729 (cutaneous anthrax is not caught by breathing), MDC732 (a Brucella abortus code says nothing about Brucella melitensis), MDC734 (an acute melioidosis code does not make the case chronic) and MDC736 (spirillosis is not caused by Streptobacillus), MDC792 (a possible site is not a certain one, which is the whole point of the pair), MDC794 (an amebiasis does not entail a lesion of the liver, which it did before the split), MDC797 (nor an osteonecrosis one of the femoral head, the jaw at M87.18 having neither head) and MDC798 (a respiratory benign tumour is not in all four of its organs at once), MDC851 (an amebiasis does not entail dysentery, A06.2 being nondysenteric colitis), MDC855 (a gonorrhea patient is not entailed to have a uterus), MDC856 (nor an amebiasis patient a lesion of the colon, which corrects the commit before), MDC857 (nor a trichomoniasis patient a vagina) and MDC859 (nor a listeriosis patient a placenta).  The enumeration above stops at MDC483 and the controls of ICD-10 letter codes S to U are counted but not listed, which is a gap in this README rather than in the suite.

MDC373, MDC378, MDC392 and MDC394 are chapter XVII's controls on its own
relations, and they are the reason that chapter's eight relations can be said
to be doing work rather than merely being asserted. Two pairs of them are
exact converses: `diseaseAgenesis` entails that no part of the type exists and
`diseaseHypoplasia` that one does, so MDC373 asks whether renal agenesis
leaves a kidney; `diseaseCleft` says two parts of a type are not connected and
`diseaseNonseparation` that they are, so MDC378 asks whether a cleft palate
joins two palates. MDC392 asks whether syndactyly gives extra fingers, which
separates two relations that both act on `Finger` and say unrelated things,
and MDC394 asks whether an undescended testis is an absent one, which
separates malposition from agenesis. The other two are MDC391 (a cleft lip
does not entail a cleft palate -- if it did, ICD-10's Q36 would be empty) and
MDC393 (Down syndrome does not entail a septal defect, which is the difference
between `increasesLikelihood` and entailment, and a proof there would make the
half without a heart defect impossible).

Also negative, and omitted from the list above until chapter XVI was added:
MDC062, MDC318 and MDC328.

MDC116 and MDC132 are the two negative controls in the suite whose negative is
*asserted* rather than merely absent: in type 2 diabetes the pancreas is
working, often harder than usual, and F22 is by definition the psychosis
without hallucinations, so `MedicalConditions.kif` carries both negated facts
outright. Each test still asks the positive and still requires it not to prove,
because that is what a negative control can check -- but a prover that can use
the asserted negative refutes it instead of giving up, which is why these two
return `CounterSatisfiable` in under a second where the others run out their
sixty.

A negative control checks that nothing in the knowledge base asserts the
claim. It never establishes the negative itself: no open-world prover can do
that, and a test that asks one to is a defect in the test. MDC085 was written
that way and corrected.

**Higher-order axioms are in the file and will not appear in FOF or TFF proofs.**
`holdsDuring` is dropped by those translations, so the axioms that say a sequela
follows its disease, that shingles follows chickenpox, that panencephalitis
follows measles, that a carcinogen was taken in at an earlier time
(`diseaseCarcinogen`) and that a herpesvirus stays in a living host are present
in the ontology and absent from any proof fed by them. MDC079 and MDC087 ask
only for the facts those axioms act on, and say so in their own derivation
notes.

This was read for eleven ICD-10 letter codes as meaning that a `holdsDuring` axiom cannot
be tested at all, and that is wrong. The sentence that used to stand here --
that a test asking for the consequence would fail for a reason that is not
about the content -- was disproved by chapter XVI, where MDC354, MDC355 and
MDC363 each ask for the consequent of a `holdsDuring` axiom and each proves on
the native backend in about a second. The drop happens in the FOF and TFF
*translations*, which is to say on the subprocess and embedded backends; the
native prover treats `holdsDuring` as an ordinary predicate. So a temporal
axiom is testable, natively, even though it would not survive export -- and
the right conclusion from the eleven ICD-10 letter codes is only that such a test must be
run natively and its failure interpreted with care, not that it must not be
written.

**MDC007 is fragile.** It asks that a vector carries the pathogen of the disease
it carries, of every disease having both a `diseaseVector` and a
`diseasePathogen`, so its cost grows with the number of such diseases. It proved
in 3 seconds under Vampire, stopped closing within two minutes once chapter B
added `Onchocerciasis` and `Filariasis`, and closed again in 26 seconds once
the rest of the chapter was in.

**It does not close now, and it is not chapter E that broke it.** Chapter E
added `ThyroidInflammation`, whose axiom concludes `located`, which obliges a
re-run; MDC007 was killed at 300 seconds under Vampire and timed out at 15
seconds on the native backend. The same test was then run against the chapter D
file, with every line of chapter E removed, and was killed at 300 seconds
**there too**. So the proof was already gone before chapter E was written: it
was last confirmed at the end of chapter B, and chapters C and D never re-ran
it, because neither added a rule that concludes or triggers on `located` and
nothing else prompted the check.

The axiom and the content are not in question -- bisecting the rules cleared
every one of them when this happened before. What the test asks grows with the
knowledge base, and the knowledge base has grown by two chapters. Do not read a
failure of MDC007 as a fault in whatever was added last, and re-run it against
the previous commit before concluding anything. Nothing is wrong with the axiom or the content:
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

Chapter D is the sharpest split of the five. Eight of its 20 prove natively,
and the other twelve do not time out: the native backend gives up after four to
twenty seconds. Eleven of those twelve then prove under Vampire in **under
three quarters of a second each**, which is as plain a statement as this suite
makes that a native failure says nothing about the content.

Chapters E and F are the two blocks where every test is confirmed. Twelve of
chapter E's 20 prove natively, nine of them in under a second, and all eight of
the rest prove under Vampire. Chapter F is better still: 14 of its 20 prove
natively, eleven of those in under a second, and all six of the rest prove
under Vampire in three to five seconds each.

Two negative controls in the suite can be settled by a prover rather than
merely left unproven, and both are in these two chapters: MDC116 returns
`CounterSatisfiable` in 0.61 seconds and MDC132 in 0.28, because in each case
the file asserts the negated fact outright instead of leaving the claim
unstated. Every other negative control returns `GaveUp` after its full 60
seconds, which is all an open-world prover can offer when the claim is simply
absent. That is the argument for asserting known negatives, stated in
measurements.

**MDC146 is a regression test, not a content test.** It asks whether a
hallucinating patient thereby has nicotine dependence. Until chapter F was
written, `Mid-level-ontology.kif`'s axiom on `Hallucination` had its second
variable quantified in the antecedent only, so it entailed that anybody who
hallucinates has *every* `PsychologicalDysfunction` -- and the query proved.
The axiom now carries the existential that was meant. If MDC146 ever proves
again, that axiom has been reverted.

Chapter G is the third block in a row with every test confirmed, and the most
lopsided: only 10 of its 20 prove natively, and all ten of the rest prove under
Vampire in three to six seconds each. The ten it loses are the cross-chapter
ones -- the proofs that run from a chapter VI condition back through chapter
IV's amyloid, chapter V's dementia, chapter III's genes or chapter I's
sequelae. A proof that crosses chapters is the kind the native backend gives
up on.

**MDC168-MDC173 do not add content.** They check claims that were already in
the file's documentation strings and in no axiom: that the fish tapeworm takes
vitamin B12 out of its host, that it is the only tapeworm which does, that
making a red blood cell needs the vitamin, that a tapeworm lives in the gut,
and that an acquired hemolytic anemia marks the patient's own red cells with
an antibody. Four prove natively and two under Vampire. A documentation string
is not a place to put content, and these six are the check that it has been
moved.

Chapter H is the suite's easiest block: 11 of its 12 prove natively, nine of
them in under a second, and the twelfth under Vampire in nine. The chapter
needed no new relation, and almost every test is one axiom deep -- a lens that
is not transparent, a retina not connected to its choroid, an inflammation
located where it is named for. A chapter that reuses everything also proves
quickly.

Chapter K is the first block written with ground conjectures rather than the
`(forall (?P) (=> (attribute ?P X) ...))` shape the earlier chapters use, for
the reason set out under the prover notes below: that shape is mis-negated by
the embedded backend, which proves it whether it is true or false. Written
ground, 18 of the chapter's 20 prove natively -- against 11 of the same twenty
in the forall shape -- and the six that changed verdict are the evidence that
the content was always there and the shape was hiding it. Of the two the
native backend does not close, MDC246 proves under Vampire in the ground shape,
which is a confirmation that can be relied on for the reason given below.
MDC245 closes on neither backend and joins the five others in the suite that
close nowhere: both halves of its claim are asserted -- `diseaseUlceration`
puts the ulcer in the duodenum and the duodenum's own axiom connects it to a
stomach -- and neither prover combines the two existentials.

So nineteen of the chapter's twenty are confirmed: eighteen natively, one more
under Vampire.

Chapter L is the suite's best block and the ground shape is why: all twenty
prove on the native backend, sixteen positives as `Theorem` and four negative
controls giving up as they should. No Vampire run was needed for any of them.
That is a chapter whose every mechanism was reused from an earlier one, stated
in a shape no prover can fake, and it is the standard the earlier chapters
should be brought to.

Chapter M is eighteen of twenty natively -- fifteen positives as `Theorem` and
all three negative controls giving up -- and **nineteen of twenty confirmed**,
because the nineteenth proves under Vampire in a shape that makes the answer
worth having.

MDC293 asks the `TendonStructure` axiom: that such a thing is made of
`Tendon` and `connects` a `Muscle` to a `Bone`. The native backend returns
`Timeout` at 30 seconds although the axiom is three lines long and the premise
names its one trigger, and the embedded backend proves it in 6.1 seconds. The
conjecture is ground, so that is a real confirmation and not the artefact the
forall defect produces -- which is the whole reason the ground shape is worth
the extra premises. A forall-shaped version would have "proved" on Vampire
immediately and told us nothing.

MDC283 closes on neither backend and joins the others in the suite that close
nowhere. It asks the comparative half of `diseaseLocalDeficiency`: that an
osteoarthritic knee holds less cartilage than a sound one, measured in the
same unit. Its antecedent has fourteen conjuncts -- two patients, two knees,
two cartilages, two measures and a negated attribute -- and SUPr returns
`GaveUp` after twenty seconds rather than timing out, which is the signature
of a search space abandoned rather than unfinished; Vampire was killed at 240
seconds without closing it. Nothing about the content is in doubt, and the
existence half of the same relation proves in both places. What defeats the
provers is the number of premises that must be matched at once.

What the two have in common is that the witness must come from an existential
in a rule's consequent while a ternary relation -- `measure` here, `connects`
there -- is also in play. That is the shape to expect trouble from, and the
one to try the other backend on first.

Chapter N is nineteen of twenty natively -- sixteen positives as `Theorem` and
all three negative controls giving up -- and the failure is worth recording
because it is not a content failure and its twin passes instantly.

MDC298 asks the second axiom of `diseaseEctopicSubstance`: that protein is not
a `typicalPart` of urine. MDC308 asks the identical claim for the identical
axiom shape of `diseaseEctopicTissue` -- that endometrial tissue is not a
typical part of an ovary -- and proves it in 0.42 seconds, as MDC292 did for
bone tissue and muscle in chapter XIII. MDC298 returns `GaveUp` at 11.8
seconds natively and Vampire was killed at 200 seconds without closing it. The
three `diseaseEctopicSubstance` facts it needs are in the file and the axiom
is three lines long.

The obvious explanation is that `Protein` and `Urine` are more connected in
the knowledge base than `BoneTissue` and `Ovary`, and it does not survive
checking: `Muscle` occurs 115 times against `Protein`'s 80, and MDC292 proves
in under half a second. So the cause is not established. What can be said is
that identical axiom shapes over different class pairs differ by more than two
orders of magnitude in difficulty, which is worth knowing before concluding
anything from a single failure.

The audit block is six of eight natively. MDC321 asks that a synovial
membrane secretes synovial fluid, which `secretesSubstance` entails through an
axiom that has to match a class variable, and returns `GaveUp`. MDC322 is the
more interesting failure and is the reason item 4 was added to the prover
notes below: it asks exactly the consequent of a single axiom whose antecedent
is a premise in the test file, so it is entailed by one instantiation, and the
native backend returns **`CounterSatisfiable`** in 0.47 seconds. That verdict
claims a countermodel. It is wrong, and three checks show it: a deliberately
false claim in the same shape returns `GaveUp` rather than
`CounterSatisfiable`; asking for bone-plus-osteoclast returns `GaveUp` while
asking for bone-plus-osteoclast-plus-osteoblast, which is strictly stronger
and entails it, returns `Theorem`; and embedded Vampire closes none of them in
180 seconds. **A `CounterSatisfiable` from the native backend is "no answer",
not a disproof** -- which matters most for negative controls, whose expected
answer is "no" and which such a verdict would pass for the wrong reason.

Chapter O is fifteen of twenty natively and is the weakest block since the
ground shape was adopted, which is worth stating plainly along with the reason
it is not a content problem: **all five failures return `GaveUp`, none returns
a disproof.**

The five are harder conjectures than earlier ICD-10 letter codes asked, and in a way that
follows from what the chapter is about. MDC331 chains three axioms across two
files -- an Eclampsia is a `PregnancyRelatedCondition`, so its patient is
`Pregnant`, so by `Mid-level-ontology.kif`'s own axiom she is `Female` -- and
MDC330, which stops one step short of that, proves in 0.47 seconds. MDC333
asks for both of `Fertilization`'s existing axioms at once, which means two
distinct gametes and a zygote from two separate rules. MDC341, MDC343 and
MDC345 each need two witnesses or a nested negative existential: a zygote in a
tube and in no uterus, two distinct fetuses in one mother, a hemorrhage in a
myometrium that is not contracting.

That is the shape of this chapter's content -- relations between two
organisms, and categories defined by what is absent -- so the difficulty is
not incidental to it. MDC342 asks a nested negative and proves in 0.44
seconds, so the shape is not uniformly fatal either; which of these the prover
closes is not predictable from the formula.

Chapter P is **twenty of twenty** -- sixteen positives as `Theorem` and all
four negative controls giving up -- which is the first clean block in the
suite and, after fifteen ICD-10 letter codes, worth saying plainly. Nothing about it was
expected: three of the twenty were written down as likely failures.

MDC354, MDC355 and MDC363 each rest on `holdsDuring`, which is this chapter's
defining machinery -- a perinatal condition is one borne at a time when its
patient was a newborn, a transitory one has a later time at which the patient
does not bear it, and a low birth weight is a weight measured while the patient
was a newborn. They were asked expecting them *not* to close, on the ground
recorded in the prover notes above that `holdsDuring` is dropped in FOF and
TFF. All three proved, in about a second each.

The expectation was wrong and the distinction it missed is the useful part:
`holdsDuring` is dropped by the FOF and TFF *translations*, not by the native
prover, which treats it as an ordinary predicate. A temporal axiom is
therefore testable here even though it would not survive export. That is worth
knowing before writing a temporal axiom off as untestable, which this project
had been doing since chapter X.

The four negatives are the only part of the block that took time: MDC353
returns `Timeout` at 45.6 seconds and MDC361, MDC367 and MDC369 return
`GaveUp` at 29.9, 19.8 and 43.8 seconds, against sixteen positives that
average under one and a half.

Chapter Q is fifteen of twenty-five positives natively, with all six negative
controls giving up, and the four that do not close divide cleanly into two
shapes -- which is more informative than chapter XVI's clean sweep was.

MDC376 and MDC377 ask the consequents of `diseaseCleft` and
`diseaseNonseparation`, each of which requires **two distinct witnesses of the
same type**: two palates that are not connected, two fingers that are. The
prover has to produce two constants and show they differ, and
`(not (equal ?P1 ?P2))` inside an existential in a rule's consequent is the
same shape chapter XIV found trouble with. MDC379 and MDC382 are the two that
go through `CardinalityFn` over a `KappaFn` -- the comparative count of
`diseaseSupernumerary` and the chromosome count -- and Merge.kif says of
`KappaFn` in as many words that "the use of this function is discouraged, since
there is currently no axiomatic support for it", so a failure there is
documented in advance rather than surprising. Chapter III's `diseaseCytopenia`
uses the same idiom and has never been asked for either.

The embedded Vampire backend closed none of the four either. It was given all
four together and killed at 900 seconds having returned no verdict on even the
first, which is a weaker result than chapters XIII and XIV got -- there, the
backend at least settled some of what the native prover gave up on.

So the four failures are two facts about the prover and none about the
content: a distinctness requirement between two witnesses, and a function with
no axiomatic support. None returns a disproof. What they do mean is that the
two converse relations cannot be confirmed by proof in the direction that
matters, and the negative controls MDC373 and MDC378 are what carry the
confidence instead -- they show the relations are not vacuous even where the
positive will not close.

The `KappaFn` pair is the one worth acting on eventually. Two of this file's
relations now count things with it, `diseaseCytopenia` from chapter III and
`diseaseChromosomeCount` from this chapter, and neither can be proved from.

**That used to read "every counting claim in this file is asserted and untested",
on the authority of Merge.kif's documentation for `KappaFn` -- "the use of this
function is discouraged, since there is currently no axiomatic support for it" --
together with these two failures. It was too broad and is corrected by
MDC484-MDC486.** SUPr computes `CardinalityFn` over a `KappaFn` perfectly well:
one count from asserted instances proves, and two counts computed and compared
prove in under a second. What fails is narrower and is not about `KappaFn` at
all.

**Nor is it reified-formula unification, which is what this paragraph said next
and is also wrong.** A ground-specialized axiom, with no variable anywhere inside
the `KappaFn`, gives up just the same. Probed term by term, the cell class is
irrelevant and **the medium decides**. Counting three things of one kind inside
one container:

| cell | medium | result |
|---|---|---|
| `Platelet` | `Blood` | Theorem, 0.7s |
| `Chromosome21` | `Blood` | Theorem, 0.6s |
| `Chromosome21` | `CellNucleus` | GaveUp, 21.5s |
| `Platelet` | `CellNucleus` | Timeout, 68.2s |
| `Finger` | `Human` | Timeout, 67.6s |

`Blood` is a `BodySubstance` and carries few `part` axioms. `Human` and
`CellNucleus` are richly axiomatized anatomical classes, so the `(part ?X
?MEDIUM)` subgoal opens a search the prover does not come back from. MDC379
counts fingers in a `Human` and MDC382 chromosomes in a `CellNucleus`, which is
why both are unprovable — for a reason that has nothing to do with counting,
with `KappaFn`, or with the relations they test. MDC489 is the same count in
`Blood` and closes in under a second.

**The practical rule: count in a body substance, not in an organ or an
organism, or expect the claim to be true and unreachable.** Chapter III's
`diseaseCytopenia` is the one counting relation here whose medium was chosen
well, and it was chosen because blood is what haematology counts in rather than
for any reason to do with provability.

## Chapter XVIII, symptoms and signs (MDC395-MDC424)

All thirty prove on the native backend: twenty-three close and the seven
negative controls correctly give up. It is the second clean block in the suite
after ICD-10 letter code P's, and unlike that one it did not need the embedded backend for
anything.

Seven controls, and they come in two kinds. Five are the converse of a pair
this ICD-10 letter code asserts in one direction only -- MDC410 (making too little urine is
not making none), MDC411 (a poor voice is not an absent one), MDC412
(drowsiness is not stupor), MDC415 (starved tissue does not mean blue skin) and
MDC423 (a Y chromosome does not entail a male patient). The reduction-and-absence
pattern recurs through the ICD-10 letter code wherever the absence of a function means
something different from its reduction, which is most places it occurs, and the
control in each case is what shows the pair of terms is doing work rather than
duplicating one term. MDC415 is a real clinical trap rather than a formal one:
a patient with too little hemoglobin can be dangerously hypoxemic and never look
blue, because the blue is the quantity of hemoglobin carrying no oxygen and not
the proportion of it.

The other two are about the relations. MDC409 checks that
`diseaseAbnormalLevel` does not give back its direction, which is the whole
reason for having it: R74.9 says an enzyme level is abnormal and a prover must
not be able to conclude which way it ran.

And MDC408 is the one to read. It is the chapter's thesis as a conjecture: a
patient bears a heart murmur, nothing else is known, and it must NOT follow that
any condition lies behind it. ICD-10 devotes a whole subcategory, R01.0, to
murmurs that have been chased and found to mean nothing, so an axiom making
every finding the symptom of some disease would be false of precisely the cases
ICD-10 letter code R exists to record. A proof here would mean this file had written one.

MDC420-MDC424 are a different kind of test and were added after the fact. The
maintainer found that `TurnerSyndrome` and `KlinefelterSyndrome` had clauses in
their documentation -- "those born are female, of short stature", "the Y is
present, so the body is male", "makes little testosterone" -- with no axiom
behind any of them, and asked for a second pass over every documentation string
in the file as standing practice. These five make the repaired claims provable,
which is the only way to show a repair of that kind actually landed. The term
`ShortStature` that the first of them needed did not exist and is added in this
ICD-10 letter code at R62.52, so a gap in chapter XVII was filled by a term from chapter
XVIII. What could not be formalized is recorded in
`MedicalConditions-unformalized.md` rather than cut from the prose, and the
practice is written into `AGENTS.md`, section 2.

One test is worth a note on method. MDC395 asks that a `Fever` is a
`ClinicalFinding`, which follows from any of the 73 `diseaseSymptom` facts in
the loaded KB. Asked of the KB's own facts the native prover gives up at sixty
seconds, because it must search 73 candidates for the one that matches; given
the premise directly it closes in a quarter of a second. The premise is asserted
in the test file, which is this suite's convention anyway, but the difference is
worth knowing before reading a `GaveUp` as a claim about the ontology.

356 of the 503 prove with the native backend. Of the 147 it does not close, 84
were recorded as proving with the embedded Vampire -- but 'recorded' is the
right word for the forall-shaped ones among them, which that backend proves
regardless of their truth. Run the embedded backend before concluding anything
from a native failure, and read the proof before believing what it returns:

```bash
sumo -f Merge.kif -f Mid-level-ontology.kif -f Anatomy.kif -f Medicine.kif \
  -f WMD.kif -f VirusProteinAndCellPart.kif -f Pharmacology.kif \
  -f MedicalConditions.kif test --backend embedded tests/MedicalConditions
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

Two ways of running these produce answers that look like results and are not.

`sumo test` does not load the constituents a `.kif.tq` names in its own `(file
...)` lines: they have to be passed as `-f` flags, as every command here does.
Run without them, the KB is empty, and every test reports "Disproved" in 0.00
seconds -- a verdict with nothing behind it rather than a failure.

**Judge a negative control on the native backend only.** Every negative control
here has the shape `(forall (?P) (=> (attribute ?P X) ...))`, and the embedded
Vampire returns `Theorem` for all of them -- MDC196, MDC215 and MDC235 were
each checked and each "proves". The reason is the one `sumo ask` falls over on
as well: SUMO's variables carry no sorts and the KB makes no unique-names
assumption, so nothing stops the Skolem witness of the negated conjecture from
being identified with the attribute `X` itself, and `attribute` is irreflexive,
so a contradiction follows and anything is derivable from it. The native
backend gives up on all three, which is the answer a negative control wants.

**It affects the positive tests of that shape too, and this README said
otherwise until chapter K.** It claimed the positives were "proved from the
content". They are not, on that backend. A probe settles it: the deliberately
false conjecture

```
(forall (?P)
  (=>
    (attribute ?P Cholelithiasis)
    (attribute ?P Pneumonia)))
```

returns `Theorem` from `test --backend embedded` and `GaveUp` from `test`. The
TPTP proof of a real one, MDC242 in its first form, closes in a single
resolution step of `attribute(X0,'Cholelithiasis')` against
`~ attribute(X,X)` and never mentions `diseaseCalculus`, `Gallbladder` or
`Solid`. So a forall-shaped positive confirmed only under Vampire is not
confirmed at all. Native confirmations stand, in this and every earlier
chapter; the embedded ones for that shape do not, and the counts above should
be read with that in mind.

**Write the conjecture ground instead.** A `.kif.tq` may carry bare premises --
`tests/Spatial/SP076_water_in_glass.kif.tq` has done so all along -- so name
the patient in the test file and ask what follows about that constant:

```
(instance Patient242 Human)
(attribute Patient242 Cholelithiasis)

(query
  (exists (?G ?S)
    (and
      (instance ?G Gallbladder)
      (part ?G Patient242)
      ...)))
```

There is then no quantifier to mis-negate and no free variable to instantiate
to the condition. All twenty of chapter K are written this way, and the six
that had failed natively in the forall shape prove natively in this one, which
is the evidence that the content was always there and the shape was hiding it.
A sort guard on the antecedent does not help: the defect is in the negation of
the quantifier, not in the antecedent. Rewriting the earlier chapters the same
way is the obvious next job and has not been done.

The embedded backend is sound on a **ground** conjecture, so it may still be
used for one of those: given the same false claim ground -- a named patient
with cholelithiasis, asked whether that patient has pneumonia -- it ran for
three minutes without closing, where the forall form returned `Theorem` in
about a second. The degeneracy is in the quantifier and nowhere else.

`sumo ask` is not a way to run a test. Given a conjecture of the form `(forall
(?P) (=> (attribute ?P SOMETHING) ...))` it negates it as though the quantifier
were existential, so what gets refuted is the claim that *no* `?P` satisfies the
implication, which any `?P` falsifying the antecedent settles. Since `attribute`
is irreflexive and SUMO's variables carry no sorts, instantiating `?P` to the
condition itself does it, and the prover returns "Proved" in a second with a
proof that never touches the content. Use `test --backend embedded` on the
`.kif.tq`, which quantifies it correctly.

`gen_tqs.py` in `~/workspace/Medicine/tools/` regenerates the `.kif.tq` files.
It does not write this README.
