# Spatial inference tests

The spatial benchmark at commit `378c728` contributes 111 cases. The
original filenames distinguish them from the other SUMO cases.

| Filename | Cases | Coverage |
| --- | ---: | --- |
| `SP001` to `SP100` | 100 | Direction, contact, containment, relative size and location |
| `H1` to `H6` | 6 | Hollows, perforations, internal cavities and openings |
| `L1` to `L5` | 5 | Relative position and contact of fluids in containers |
| `GEG*` | 13 | Geographic containment, boundaries and routes |
| `CSR019`, `CSR025`, `CSR048`, `CSR049` | 4 | Locations and orientation in transportation and weather scenarios |
| Two-digit SP identifiers | 6 | Direction, relative position, routes and movement |
| `TQG16`, `Astronomy_1`, `Astronomy_5` | 3 | Location, boundaries and spatial contact |

The tests use the spatial axioms in SUMO. Loading the benchmark's separate
background and proposed additions would duplicate or change those axioms.
SP031 supplies endpoint coordinates because the westward chain in
`Geography.kif` requires a longitude condition.

The Astronomy cases use `Astronomy.kif`. The GEG cases reference
[`full.sources`](../axiom-sets/full.sources). With the required ontology files
loaded, run all 137 spatial cases with `sumo test tests/Spatial/*.kif.tq`.

Run the original spatial benchmark from the SUMO checkout in Bash with a
separate database. The explicit file list makes the run independent of
the currently loaded desktop knowledge base.

```bash
db=$(mktemp -d)/spatial.lmdb
sumo --db "$db" -f Merge.kif -f Mid-level-ontology.kif \
  -f Food.kif -f Geography.kif -f Objects.kif -f Transportation.kif \
  -f Economy.kif test --backend native --timeout 10 --want-proof false \
  tests/Spatial/{SP???,H?,L?}_*.kif.tq
```

For standalone Vampire use `--backend subprocess --vampire "$VAMPIRE"` in
place of `--backend native`, with VAMPIRE set to the executable path.

H1 and L5 expect no proof. A timeout on either is inconclusive even if a
runner displays a pass. Other negative questions can ask for a proof of an
explicitly negated query and therefore have `(answer yes)`.
