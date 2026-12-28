# Guidance for agents working on SUMO

This repository holds SUMO, the Suggested Upper Merged Ontology. It is a theory
in an expressive logic (SUO-KIF), not a taxonomy. Read `CONTRIBUTING.md` first:
make small, incremental changes, don't reformat whole files with automatic tools,
and show with a proof what an addition lets a prover conclude.

The rules below come from the maintainer. Follow all of them for every term you
add or change.

## 1. Before you add a term

**Look for an existing term.** Search every `.kif` file in this repository,
`development/` included, not just the files your task loads. Also search the
SigmaKEE copy in `~/.sigmakee/KBs` if there is one. Search for:

- the name and near-names (plurals, other word orders, abbreviations);
- synonyms in `termFormat` strings in every file, `domainEnglishFormat.kif`
  included;
- the meaning in `documentation` strings;
- functions that already build the concept. Grapefruit juice is
  `(JuiceOfFn Grapefruit)`, from `Food.kif`;
- relations with a near meaning.

`emotion.kif`, for example, already defines `Compassion`, `Annoyance`, `Boredom`,
`Embarrassment`, `SpeakingLoudly`, `NotSpeaking` and `PassionateLove`.

If an existing term or expression already means the concept, use it. If you
still need a name, state that the two are equal, for example
`(equal GrapefruitJuice (JuiceOfFn Grapefruit))`. Otherwise relate the new term
to the closest existing ones with `subclass`, `relatedInternalConcept` and
similar relations. Never define a duplicate.

**When building from a source list** (a glossary, a standard), rank the
candidates by how often people use them. Take physical things before
mathematical or abstract ones, and reuse every entry SUMO already defines.

## 2. What a complete definition contains

A parent and a documentation string are not a SUMO definition, even when they
are enough for a test. Every new term needs all of these:

1. **A parent**, from `subclass`, `instance`, `subrelation`, `subAttribute`
   and so on. For relations, also give `domain` (or `domainSubclass`) for every
   argument, and `range` (or `rangeSubclass`) for functions.
2. **A `documentation` string** that says what the term means (section 3).
3. **`termFormat`**, plus `format` for relations.
4. **Links to related terms** wherever they apply: `disjoint`, `partition`,
   `contraryAttribute`, `relatedInternalConcept`, `subAttribute`, `equal`.
5. **Axioms (implications) that state at least everything the documentation
   says.** This is the most important part. Axioms that are true but partial are
   not enough. Some examples:
   - A term for being delayed must say that someone intended a process to
     happen by a particular time, and it did not.
   - A relation for hearing one sound over another must say that one agent
     hears both sounds, that hearing them gives the hearer new knowledge, and
     that the noise is a `RadiatingSound` caused by a `Physical` thing in
     `Motion`.
   - A term for refusing must say that the requester desires some formula to
     be true, believes the addressee can make it true, and that the refuser
     says they do not intend to make it true.
6. **How the term relates to similar terms, and how it differs from them.**
   Put this in the documentation, and state it in axioms
   (disjointness, distinguishing properties).
7. **The everyday human uses of devices and components**, as well as their
   structure and physics. Ask "what do people use this for?", write the uses
   into the documentation, and formalize them. Use `typicalPart` for the usual
   whole, and a conditional `hasPurpose` rule that names the `Human` agent and
   the effect the person controls. For example:
   - a `Potentiometer` is the volume knob of an `AudioAmplifier`, where a person
     turning it changes the loudness, and the position sensor of a `Joystick`;
   - a `Rheostat` lets a person control an `ElectricMotor`'s speed (a fan, a
     sewing-machine pedal) or a `LightFixture`'s brightness (an old dimmer).

   See `Potentiometer` in `ElectricalEngineering.kif`.

When writing axioms:

- **Use the most specific SUMO class** that is true, such as `RadiatingSound`
  rather than `Physical`.
- **State intentional content** with SUMO's `desires`, `believes`, `knows`,
  `hasPurpose`, `capability`, `inScopeOfInterest` and similar relations.
- **State what can happen** with `(modalAttribute ... Possibility)`, as
  `ShortCircuit` does for the fire a short can cause.
- **Don't give animals emotions or character traits.** Trait and emotion
  attributes, such as being impatient, cautious or bold, take `Human` bearers.
  Physical and physiological states (hot, hungry, in danger) are fine for
  animals. Leave out a commonsense problem whose answer needs a psychological
  state of an animal, rather than widening a term to `Animal`.

### The second pass over the documentation

Writing the axioms while you write the term is not enough, and relying on it is
the commonest way this rule is broken. **After a term, a block of terms or a
chapter is finished, go back over every `documentation` string sentence by
sentence and check that each factual claim has an axiom behind it.** Do this as
a separate, deliberate pass, not as part of drafting.

`tools/docaxiom.py` in the Medicine working directory does the mechanical half:
for each term it lists the `&%` links in its documentation that never co-occur
with it in any axiom of the loaded KB. Treat its output as a worklist, not as
background. It does not catch a claim made without a link, so read the prose
too.

Two failures to guard against:

- **Do not delete documentation to make the check pass.** A factual sentence
  from a reputable source deserves an axiom. Cutting it is a loss and silently
  makes the ontology say less.
- **Do not let the prose generalize beyond the axioms.** If the documentation
  says a condition always has some property and the axiom says it usually does,
  one of the two is wrong.

When a claim cannot be formalized now, record it rather than leaving it. Append
it to `MedicalConditions-unformalized.md` (or the equivalent for the file you
are working in), saying which term, which sentence, and which of these it is:

- **needs higher-order logic** or some construct SUMO lacks -- ask the
  maintainer for guidance before inventing one;
- **blocked on a missing term** -- name the term that would be needed;
- **skipped for time** -- say so plainly in your report to the maintainer. Never
  let a time budget silently reduce what a term says.

## 3. Documentation strings

- **Hyperlink every SUMO concept** with `&%`: `&%Diode`, and for plurals the
  term name plus "s", as in `&%Diodes`. Then check that every `&%` link resolves
  to a defined term, allowing that trailing "s".
- **Don't link a word inside a compound name** that means something else, such
  as "electron microscope" or "wire rope".
- **Don't create cross-file dependencies.** In an existing core or domain file,
  don't link a term that is defined only in a new file, so that the existing
  file doesn't come to depend on it.
- **Don't escape quotes.** SUO-KIF strings have no backslash escapes. Inside a
  documentation string, use single quotes ('A', 'compressor').
- **Say no more than the axioms say.** Section 2 requires axioms for everything
  the documentation states. The converse matters just as much: don't let the
  prose generalize past what you assert. A draft of `CYP2C9` said it
  "metabolizes `Warfarin` and NSAIDs such as `Ibuprofen`" while only
  `(metabolizedBy Ibuprofen CYP2C9)` was asserted; asserting it for the whole
  `NSAID` class would have been false, because `Acetaminophen` is an `NSAID`
  in SUMO and is not a CYP2C9 substrate. The prose was narrowed instead. Cut
  hedges of the same kind, such as "among many other drugs".
- **Keep a term's axioms near its definition.** A reader checking a claim
  should find the formula without searching the file. Where a fact belongs with
  another term, as `(metabolizedBy Warfarin CYP2C9)` belongs with `Warfarin`,
  say so in the documentation of both.

### Checking that the documentation is formalized

Read each documentation string against the axioms, claim by claim. To find
candidates mechanically, list for every term the `&%` terms its documentation
mentions that never appear in any axiom alongside it. Two things make a naive
version of this check useless, so allow for both:

- A claim is often formalized through one intermediate term. `Acetaldehyde`'s
  documentation names `AlcoholDehydrogenase`, and the two are connected through
  `EthanolOxidation`: the reaction's axiom gives the product, and
  `catalyzesReaction` gives the catalyst. Allow one indirection, then look at
  what is left by hand.
- Co-occurrence is not entailment. The check finds that some axiom mentions
  both terms, not that the axiom says what the prose says. It narrows the
  reading; it does not replace it.

## 4. Layout

Write axioms in the `Merge.kif` layout:

- each opening parenthesis except the first starts a new line, indented two
  spaces more than the expression it is in;
- the variable list of `forall` and `exists` stays on the same line, as in
  `(forall (?T ?Y)`;
- atoms that follow a nested expression stay on its line, as in
  `(RemainderFn ?N1 ?N2) ?NUMBER)`;
- closing parentheses are written together, as in `(YearFn 2034))))))`.

```
(=>
  (duration ?I
    (MeasureFn ?N DayDuration))
  (dayOffset ?I
    (FloorFn ?N) ?I))
```

Use the same layout when you show an axiom in a report or a message.

### Search for an existing term case-insensitively, with checkdupes.py

Before declaring a term, search for it **case-insensitively**. SUMO's
capitalization of compound names is not consistent -- it has `BathTub` and
`WhirlpoolBathtub` within one concept family, and `Covid19` alongside
documentation that links to `COVID19` -- so a case-sensitive grep for the name
you are about to declare finds nothing and you declare it anyway.

This project has made three duplicate terms that way: a second `Anosmia`, a
second bath tub, and a second COVID-19. **Twice after the rule had been written
down.** A rule that has to be remembered is not a rule, so it is now mechanical:

    python3 -I tools/checkdupes.py MedicalConditions.kif

It reports any term the file declares that collides, ignoring case, with a term
declared in another constituent, and exits non-zero if there are any. Run it
alongside `checkdefs.py` and `ruleaudit.py` before every commit. It would have
caught two of the three.

### Check parenthesis balance yourself

**An unbalanced parenthesis does not show up as a validation error.** The parse
stops where the imbalance is, every form after it is dropped, and the validator
then has less to complain about -- so a file truncated two thousand lines early
can report exactly the error and warning counts it reported when it was whole.
A clean validate is not evidence that a file parsed.

After any edit, check the depth outside string literals before trusting any
other check, and do it in the same script that writes the file so a bad edit
never reaches disk:

```python
def depth(src):
    d = 0; ins = False; i = 0
    while i < len(src):
        c = src[i]
        if ins:
            if c == '"': ins = False
        elif c == '"': ins = True
        elif c == ';':                    # skip to end of line
            while i < len(src) and src[i] != '\n': i += 1
        elif c == '(': d += 1
        elif c == ')': d -= 1
        i += 1
    return d

assert depth(open(path).read()) == 0
```

**Comments must be skipped, not just strings.** A version of this check that
skipped only string literals reported `Mid-level-ontology.kif` at depth 2 and
`Merge.kif` at depth 1 — both of which parse perfectly. Commented-out axioms
leave unbalanced parentheses behind, and there are enough of them in the core
files to make a naive counter useless. Compare depth against zero, not against
whatever the file measured before your edit, once comments are skipped.

A term count that falls when nothing was deleted is the other symptom; the
`ruleaudit.py` figure is worth watching for that reason.

## 5. Files

**New `.kif` files** start with the standard header. Copy it from
`ElectricalEngineering.kif`. It has:

- a description of the file;
- the GPL notice;
- `Author: Adam Pease`;
- the request to cite Niles & Pease 2001 (FOIS-2001, with
  http://www.ontologyportal.org) and Pease 2011 (*Ontology: A Practical Guide*).

Never add or change headers in existing files, even ones that lack one.

**Medical content** carries this disclaimer, word for word. That covers `.kif`
files, their test files, READMEs and reports. Put it in the `.kif` header, in
each test file's header comment, and at the top of any report:

> This information is provided for general educational and informational
> purposes only and does not constitute medical advice, diagnosis, or
> treatment. It is not a substitute for professional clinical judgment or an
> evaluation by a qualified healthcare provider who knows your medical
> history. Always seek the advice of a physician or other qualified health
> professional with any questions about a medical condition, and never
> disregard or delay seeking professional care because of something you have
> read here.

See `Pharmacology.kif` and `tests/Pharmacology/` for examples.

## 6. WordNet mappings

Every time you add a term, check whether a WordNet-SUMO mapping in
`WordNetMappings/WordNetMappings30-*.txt` can be made more specific by
pointing it at the new term. Do it in the same change that adds the term.

- **Search every word of the term**: its synonyms and `termFormat` strings
  against the synset word lists and glosses, not just the CamelCase name.
- **If the new term is exactly the synset's concept**, change the subsuming
  mapping (`+`) to equivalence: `&%NewTerm=`.
- **If the new term is a closer parent** than the current target, change the
  mapping to `&%NewTerm+`.
- **A synset broader than the new term** can't map to it with `+`.
- **Before you edit:**
  - confirm the line's current mapping;
  - change only the final `&%Term[=+@]` token;
  - make sure the target term is defined.

`@` maps a synset to an instance of the term, as with units.

## 7. Testing

**Validate** the changed files on top of the full KB, with `sumo validate`,
and fix every error and warning they report.

**Write test questions** as `tests/<Domain>/<ID>.kif.tq`. Each one gives:

- a header comment with the derivation and the expected result;
- `note`, `category` and `time`;
- the `file` lines it needs;
- one `query`;
- an `answer`.

`tests/Pharmacology/` has examples.

When you write conjectures:

- **Quantify every variable.** Write conjectures as
  `(forall (?X ...) ...)`. `sumo ask` reads free variables existentially, so
  `(=> (instance ?D LED) (instance ?D LightBulb))` "proves" as soon as anything
  is a light bulb.
- **State argument types.** Since sigma-rs 2.4.5, every translated rule applies
  only to arguments of the types its relations declare, so a `forall`
  conjecture must say what types its variables have. Facts that reach their
  type only through a long subclass chain need longer timeouts.
- **Add negative controls**: the same problem with a key premise removed, which
  must not prove.

**A proof that doesn't use the negated conjecture proves nothing.** It shows that
the axioms are inconsistent (ContradictoryAxioms). Check every Theorem or
Unsatisfiable result for the negated conjecture among the proof's leaves, and
report the ones without it separately, as contradictions, never as passes. Not
every prover reports this correctly: embedded Vampire says Unsatisfiable, and E
and SUPr can say Theorem.

Known prover pitfalls:

- **Formula arguments are dropped.** The FOF and TFF translations drop formulas
  with formula arguments, such as `holdsDuring`, `knows`, `believes` and
  `modalAttribute`. When a rule matters for proving, also state an untimed,
  "snapshot" version of it. If a query times out, look at the TPTP (`ask -k`)
  before blaming the prover.
- **There are no unique names.** Different constants may denote the same thing,
  so list excluded values explicitly or assert `(not (equal A B))`.
- **`SingleValuedRelation` isn't used.** Its axiom has row variables and isn't
  selected, so state `(=> (and (r ?X ?A) (r ?X ?B)) (equal ?A ?B))` directly.
- **Two-rule chains can time out** even when each step proves. State the
  composed rule too.
- **Unit arithmetic over `MeasureFn`** (for example, ampere hours to coulombs)
  times out in TFF.
- **Use the current repository.** If every TFF query proves, check whether the
  KB you loaded is out of date. An old copy of `Economy.kif` made every class
  non-empty, which contradicts the `DayFn` bound of 31 days.
- **Concurrent queries need separate databases.** `sumo` processes sharing one
  LMDB database can run out of reader slots (`MDB_READERS_FULL`). Run the
  queries one at a time, or give each its own database.

**Batch runs** with tq-batch must include Leo-III. It is in the default prover
list, so leave out `--provers`, or keep `leo3` in it. Summaries show every
prover, Leo-III included, both by topic and by proof characteristic.

**For any job that may take more than five minutes**, report the current time
(from `date`), the expected duration, and the clock time it should finish. If it
overruns, say so and give a new finish time.

## 8. Commits

- **Don't name any AI assistant, model or vendor** in commit messages,
  trailers, author or committer fields, or file contents. Where attribution is
  needed, end the commit message with this line:

      Written with the help of a Frontier model LLM.

- **Check each commit before pushing it:**

  ```bash
  git log --format='%an %ae %cn %ce%n%B' origin/master..HEAD
  ```

- **Never rewrite published history without asking.** `master` doesn't allow
  force pushes.
- **Commit only what the change is about.** Leave unrelated working-tree files,
  such as reports and scratch output, out of the commit.
