# uphenotizer run summary

## Coverage by source

| source | status | units | annotations | share of annotations |
|---|---|---:|---:|---:|
| FB | routed | 7738 | 124339 | 41.0% |
| FB | covered_upstream | 2843 | 165130 | 54.5% |
| FB | skipped | 1 | 7070 | 2.3% |
| FB | unrouted | 1119 | 6648 | 2.2% |
| SGD | routed | 2423 | 182611 | 46.3% |
| SGD | skipped | 296 | 16566 | 4.2% |
| SGD | unrouted | 3084 | 195511 | 49.5% |

**Fallback bindings:** 81620 annotations (6 units) are bound to a generic chemical class because the Alliance export has no ChEBI condition for them. They re-bind to the specific class as soon as the export carries the chemical.

## Pattern tables

| pattern | rows | existing uPheno ID | needs minting | pending |
|---|---:|---:|---:|---:|
| abnormalAbsenceOfBiologicalProcess | 48 | 8 | 40 | 0 |
| abnormalAnatomicalEntity | 2706 | 0 | 2706 | 0 |
| abnormalBiologicalProcess | 70 | 30 | 40 | 0 |
| abnormalCellularComponent | 276 | 5 | 271 | 0 |
| abnormallyArrestedBiologicalProcess | 15 | 7 | 8 | 0 |
| abnormallyDecreasedLevelOfChemicalEntity | 293 | 34 | 259 | 0 |
| abnormallyDecreasedNumberOfAnatomicalEntity | 83 | 0 | 83 | 0 |
| abnormallyDecreasedNumberOfCellularComponent | 33 | 3 | 30 | 0 |
| abnormallyDecreasedRateOfBiologicalProcess | 21 | 5 | 16 | 0 |
| abnormallyDecreasedResistanceOfWholeOrganismToChemicalEntity | 759 | 94 | 665 | 0 |
| abnormallyDelayedBiologicalProcess | 35 | 5 | 30 | 0 |
| abnormallyIncreasedLevelOfChemicalEntity | 372 | 35 | 337 | 0 |
| abnormallyIncreasedNumberOfAnatomicalEntity | 220 | 0 | 220 | 0 |
| abnormallyIncreasedNumberOfCellularComponent | 33 | 5 | 28 | 0 |
| abnormallyIncreasedRateOfBiologicalProcess | 19 | 5 | 14 | 0 |
| abnormallyIncreasedResistanceOfWholeOrganismToChemicalEntity | 457 | 55 | 402 | 0 |
| abnormallyPrematureBiologicalProcess | 11 | 1 | 10 | 0 |

## Top 15 unrouted (by annotation count)

| source | terms | annotations | example | reason |
|---|---|---:|---|---|
| SGD | `APO:0000003|APO:0000110` | 27507 | decreased competitive fitness | no rule for qualifier/observable |
| SGD | `APO:0000004|APO:0000110` | 7775 | increased competitive fitness | no rule for qualifier/observable |
| SGD | `APO:0000003|APO:0000106` | 7026 | decreased vegetative growth | no rule for qualifier/observable |
| SGD | `APO:0000004|APO:0000147` | 6998 | increased heat sensitivity | no rule for qualifier/observable |
| SGD | `APO:0000245|APO:0000106` | 6287 | decreased rate vegetative growth | no rule for qualifier/observable |
| SGD | `APO:0000152` | 6061 | haploinsufficient | expected qualifier + observable, got 1 term(s) |
| SGD | `APO:0000002|APO:0000059` | 5740 | abnormal vacuolar morphology | no rule for qualifier/observable |
| SGD | `APO:0000002|APO:0000209` | 4925 | abnormal protein/peptide distribution | no rule for qualifier/observable |
| SGD | `APO:0000112` | 4554 | inviable | expected qualifier + observable, got 1 term(s) |
| SGD | `APO:0000005|APO:0000309` | 3973 | absent respiratory growth | no rule for qualifier/observable |
| SGD | `APO:0000003|APO:0000083` | 3864 | decreased oxidative stress resistance | no rule for qualifier/observable |
| SGD | `APO:0000002|APO:0000095` | 3589 | abnormal chemical compound accumulation | no rule for qualifier/observable |
| SGD | `APO:0000003|APO:0000215` | 3359 | decreased toxin resistance | rule needs a chemical condition and has no fallback |
| SGD | `APO:0000003|APO:0000316` | 2952 | decreased chronological lifespan | no rule for qualifier/observable |
| SGD | `APO:0000004|APO:0000149` | 2906 | increased protein/peptide accumulation | no rule for qualifier/observable |

## Component IDs

| component | classes | minted this run | not used by current annotations |
|---|---:|---:|---:|
| dpo-ext | 3382 | 21 | 5 |
| apo-ext | 2080 | 4 | 0 |

## Components and uPheno bridges

| component | classes | equivalent to UPHENO | grouped under UPHENO | no UPHENO grouping | with in-component parent |
|---|---:|---:|---:|---:|---:|
| dpo-ext | 3382 | 23 | 3359 | 0 | 3315 |
| apo-ext | 2080 | 273 | 1807 | 0 | 1985 |

Most frequent uPheno groupings, dpo-ext:

- 1376 × `UPHENO:0086172` cell phenotype
- 1057 × `UPHENO:0003025` subdivision of organism along main body axis phenotype
- 675 × `UPHENO:0002548` ectoderm-derived structure phenotype
- 598 × `UPHENO:0002976` organ system subdivision phenotype
- 584 × `UPHENO:0004064` integumental system phenotype
- 551 × `UPHENO:0002844` head phenotype
- 438 × `UPHENO:0004523` nervous system phenotype
- 369 × `UPHENO:0002902` multi-tissue structure phenotype
- 356 × `UPHENO:0002963` anatomical system phenotype
- 345 × `UPHENO:0075949` late embryo phenotype

Most frequent uPheno groupings, apo-ext:

- 658 × `UPHENO:0076332` decreased resistance of organism to chemical entity
- 401 × `UPHENO:0076993` increased resistance of organism to chemical entity
- 228 × `UPHENO:0048707` increased level of chemical entity
- 165 × `UPHENO:0066739` decreased level of chemical entity
- 102 × `UPHENO:0046348` phosphate level phenotype
- 84 × `UPHENO:0046383` nitrogen molecular entity level phenotype
- 42 × `UPHENO:0066793` decreased level of lipid
- 36 × `UPHENO:0046286` amino acid level phenotype
- 29 × `UPHENO:0048756` increased level of phospholipid
- 27 × `UPHENO:0048763` increased level of lipid

### Duplicate labels within a component

- dpo-ext: "abnormal chiasma" on https://w3id.org/monarch-initiative/entity/PHENOTYPE_1002279, https://w3id.org/monarch-initiative/entity/PHENOTYPE_1003384. Usually an FBbt term duplicating a GO term without an axiom; see `fbbt_as_go` in config/flybase.yaml
- dpo-ext: "abnormal dense body" on https://w3id.org/monarch-initiative/entity/PHENOTYPE_1002280, https://w3id.org/monarch-initiative/entity/PHENOTYPE_1003386. Usually an FBbt term duplicating a GO term without an axiom; see `fbbt_as_go` in config/flybase.yaml
