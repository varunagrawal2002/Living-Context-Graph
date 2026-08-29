# Transfer-aware splits and fact-family annotations for BIRD

Companion data release for the paper *Living Context Graphs: Self-Learning, Accurate Construction of an Enterprise Knowledge Base* (under review). It contains the per-question fact annotations, the fact-family tables, and the train/held-out splits for three databases of the BIRD development set: `card_games`, `toxicology` and `thrombosis_prediction`.

The pipeline itself is not part of this release. What is here is the derived artifact the paper introduces: a split in which every held-out question is a *transfer target*, so that a system can only score on it by learning a fact from a different training question and carrying it across phrasing.

## Files

| file | contents |
|---|---|
| `summary.json` | per-database totals: split sizes, role counts, family counts, families without a teacher or target, and the coverage check |
| `<db>_fact_families.json` | one entry per fact family: which questions teach it (train), which need it (held-out), which train questions merely carry it |
| `<db>_split.json` | the split itself: train and held-out question ids, and per-question side, role and facts |

Question ids are BIRD dev-set `question_id` values (`card_games` 340–530, `toxicology` 195–339, `thrombosis_prediction` 1149–1311). Question text and gold SQL are not reproduced here; join on `question_id` against `dev.json` from the BIRD release.

## How the split is built

1. **Annotation.** Every question in a database is annotated with the phrase-level facts its gold SQL depends on: a business convention, a stored-value form, a filter or projection rule (for example `powerful_foils` = `cardKingdomFoilId IS NOT NULL AND cardKingdomId IS NOT NULL`, or `triple_bond` = `bond_type = '#'`). Facts are normalised to keys so the same fact collides across questions; each key is a *fact family*. The annotation was done in a single pass by the authors and is the only manual step.
2. **Placement.** Questions whose facts no other question shares (or that carry no fact) go to train as *independents*: fact-inert questions that serve as regression probes. For every shared family, all members go to train except one, which becomes a held-out *transfer target*. A target is admitted only if every fact it needs has at least one *teacher* left in train and it carries no private fact.
3. **Verification.** After placement the coverage property is re-checked: every held-out fact has a train teacher. The check is reproduced below so it can be re-run against these files.

## Numbers

| | card_games | toxicology | thrombosis_prediction |
|---|---|---|---|
| questions | 191 | 145 | 163 |
| train / held-out | 134 / 57 | 101 / 44 | 118 / 45 |
| train: teachers / independents | 70 / 64 | 59 / 42 | 102 / 16 |
| fact families (total) | 60 | 33 | 142 |
| transfer families (a teacher and a target) | 39 | 18 | 71 |
| families private to train | 21 | 15 | 71 |
| facts per held-out question | 1–2 | 1–3 | 1–3 |

**One barred question.** In `toxicology`, question 252 was excluded from the target set because of a quirk in its gold answer and placed in train as a teacher.

## Schemas

`<db>_fact_families.json`

```json
{
  "database": "card_games",
  "n_families": 60,
  "families": {
    "powerful_foils": {
      "teachers": [394, 487, 511],          // train questions named as teachers of this fact
      "targets": [340, 341, 378, 393, 423, 450],   // held-out questions that need it
      "train_carriers": [394, 487, 511],    // every train question whose facts include it
      "carriers_never_named_as_teacher": [], // train carriers that teach nothing a target needs
      "n_teachers": 3, "n_targets": 6
    }
  }
}
```

`<db>_split.json`

```json
{
  "database": "card_games",
  "counts": {"train": 134, "test": 57, "train:teacher": 70, "train:independent_probe": 64, "test:transfer_target": 57},
  "train": [342, 348, ...],
  "test": [340, 341, ...],
  "questions": {
    "340": {"side": "test", "role": "transfer_target", "facts": ["powerful_foils"]}
  }
}
```

`role` is one of `teacher`, `independent_probe`, `transfer_target`. Every question record has the same three keys in all three databases.

## Checking the coverage property yourself

```python
import json
db = "card_games"
S = json.load(open(f"{db}_split.json"))
Q = S["questions"]
taught = {f for q, v in Q.items() if v["side"] == "train" for f in v["facts"]}
untaught = [(q, f) for q, v in Q.items() if v["side"] == "test" for f in v["facts"] if f not in taught]
assert not untaught, untaught          # every held-out fact has a train teacher
assert all(v["facts"] for v in Q.values() if v["side"] == "test")   # no fact-free target
```

## Selection

All 11 BIRD dev databases were annotated. Splits were built for seven of them; the four left unsplit have the fewest shared families at the lowest coverage (4-12 families, 5-35% of questions), a judgment at the margin, since european_football_2 (12 families, 35%) is comparable to formula_1 (13, 33%), which was split and then screened out. The three used in the paper are the only ones that also have at least 100 training questions, at least 40 held-out questions and a live teacher population (at least half of train teaching some held-out fact). The paper's Table 9 reports the screening of all 11 databases; only the three selected are released here.

| database | Q | families | shared | % Q in shared fact | train / h.o. | teachers | live families | outcome |
|---|---|---|---|---|---|---|---|---|
| card_games | 191 | 60 | 39 | 66.5 | 134 / 57 | 70 | 39 | selected |
| thrombosis_prediction | 163 | 142 | 78 | 90.2 | 118 / 45 | 102 | 71 | selected |
| toxicology | 145 | 33 | 18 | 71.0 | 101 / 44 | 59 | 18 | selected |
| formula_1 | 174 | 44 | 13 | 32.8 | 132 / 42 | 15 | 13 | too few teachers |
| financial | 106 | 36 | 24 | 76.4 | 74 / 32 | 49 | 24 | too small |
| california_schools | 89 | 64 | 24 | 64.0 | 64 / 25 | 32 | 22 | too small |
| debit_card_specializing | 64 | 18 | 12 | 82.8 | 45 / 19 | 34 | 12 | too small |
| european_football_2 | 129 | 29 | 12 | 34.9 | not split | | | |
| student_club | 158 | 15 | 9 | 19.0 | not split | | | |
| codebase_community | 186 | 20 | 11 | 17.7 | not split | | | |
| superhero | 129 | 17 | 4 | 5.4 | not split | | | |

*shared*: families carried by two or more questions. *live*: families with a teacher in train and a target in held-out. `formula_1` was also run at day 0 (64/174 correct), so it was not dropped for difficulty.

## Terms

Derived from the BIRD benchmark (Li et al., NeurIPS 2023 Datasets and Benchmarks) and released under the same terms; the question ids, and nothing else from BIRD, are reproduced here. Citation details will be added once the paper is public.
