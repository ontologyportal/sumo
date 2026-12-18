# Date and time inference tests

The eight `datetime_*.kif.tq` cases in Ground test SUMO calendar rules using
named years and explicit premises. The remaining cases adapt the temporal benchmark at commit `d7513e5`. Its ground
and quantified cases come from the Gregorian calendar theory of P. Stanica
and A. Pease in [temporal_vampire](https://github.com/pstanica/temporal_vampire).
The original conjectures are retained in comments for comparison.

| Directory | Cases | Coverage |
| --- | ---: | --- |
| Ground | 208 | Month and year lengths, interval boundaries, specific dates, weekday scheduling and clock arithmetic |
| Quantified | 12 | Existence, validity and uniqueness properties |
| [WordProblems/Core](WordProblems/Core) | 100 | Calendar calculations used in each scenario |
| [WordProblems/Assisted](WordProblems/Assisted) | 100 | Scenario reasoning with calendar results supplied as facts |
| [WordProblems/Full](WordProblems/Full) | 100 | Calendar calculations and scenario reasoning together |

## Loading the knowledge base

Load `Merge.kif`, `Mid-level-ontology.kif`, `DateTime.kif` and
[DateTimeReasoning.kif](../../development/DateTimeReasoning.kif) for the
ground, quantified and Core cases. The extension supplies weekday calculations,
scheduling, clock arithmetic and year spans. The source benchmark's
precomputed calendar anchors are excluded.

For Assisted and Full cases, also load `Media.kif`, `FinancialOntology.kif`,
`TransportDetail.kif` and
[DateTimeWordProblems.kif](../../development/DateTimeWordProblems.kif).
The latter contains scenario assumptions about process durations, holidays
and other topics. Use it only for Assisted and Full cases. Test file declarations
describe dependencies. Runners that use a preloaded KB must load them first.

From the SUMO checkout, run either group with its own database.

```bash
work=$(mktemp -d)
calendar=(-f Merge.kif -f Mid-level-ontology.kif -f DateTime.kif
          -f development/DateTimeReasoning.kif)
options=(--backend native --timeout 10 --want-proof false)

sumo --db "$work/calendar.lmdb" "${calendar[@]}" test "${options[@]}" \
  tests/DateTime/{Ground,Quantified,WordProblems/Core}/*.kif.tq

sumo --db "$work/scenarios.lmdb" "${calendar[@]}" \
  -f Media.kif -f FinancialOntology.kif -f TransportDetail.kif \
  -f development/DateTimeWordProblems.kif test "${options[@]}" \
  tests/DateTime/WordProblems/{Assisted,Full}/*.kif.tq
```

For standalone Vampire set `options=(--backend subprocess --vampire "$VAMPIRE" --timeout 10 --want-proof false)`
with VAMPIRE set to the executable path. The benchmark cases request at least TFF. The eight `datetime_*.kif.tq` tests use the default language.

## Vocabulary

| Source relation | SUMO relation |
| --- | --- |
| gregorianDayIndexDate | dateCalculation |
| daysInGregorianMonth | daysInMonth |
| daysInGregorianYear | daysInYear |
| validGregorianDate | validCalendarDate |
| nthWeekdayOfMonth | nthWeekdayInMonth |

The tests retain the original argument order. DateTime.kif relates numeric
date constructors to the nested DayFn, MonthFn and YearFn expressions.
Some quantified checks exercise explicit functionality axioms, including
month length uniqueness. Their success alone does not verify date arithmetic.

## Diagnosing a word problem

Each problem from WP001 through WP100 has three variants in the standard
inference suite. If the Full case fails, run Core to check the calendar
calculation and Assisted to check the scenario rules with that calculation
provided. If both pass, investigate how the prover combines the two steps.

For example, to run only the loan due date problem, replace the test paths
in the calendar command with `tests/DateTime/WordProblems/Core/WP001_*.kif.tq`
and those in the scenario command with
`tests/DateTime/WordProblems/{Assisted,Full}/WP001_*.kif.tq`.
