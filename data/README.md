# Concrete strength measurements

I-Cheng Yeh (1998), *Concrete Compressive Strength*, UCI Machine Learning Repository. UCI distributes this dataset under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). That license covers the source CSV and the two derived CSVs in this directory. [Dataset record and DOI](https://doi.org/10.24432/C5PK67) · [Official CSV](https://archive.ics.uci.edu/static/public/165/data.csv) · [Original research article](https://doi.org/10.1016/S0008-8846(98)00165-3)

The source snapshot retrieved on November 30, 2026 contains 1,030 laboratory observations. Seven fields give ingredient mass in kg/m³. Age is recorded in days and compressive strength in MPa. The computation uses the precision in the official CSV.

## How the two analytical files were made

1. Keep the 425 source records with an age of exactly 28 days. Number data records starting at 1, in original file order, excluding the header.
2. Group rows with the same seven recorded ingredient masses. Use the first matching 28-day source record number as the formulation ID. The resulting 416 formulations each contribute once. Five formulations have multiple 28-day records. Three have the same strength listed on every occurrence. The other two have different strengths. Average all listed 28-day strengths within each formulation.
3. In order of first appearance, reserve every fifth distinct formulation for the candidate pool. The other 333 formulations supply training labels. This reproducible, label-blind systematic split places 83 complete formulations in the pool.
4. In `formulations.csv`, replace candidate outcomes with `NA`. In `outcomes.csv`, retain only candidate IDs and their measured 28-day strengths. The prediction stage reads the formulations file. Retrospective scoring can then join the committed shortlist to the separate outcomes.

The seven ingredient columns in the analytical file are `cement`, `slag` (blast-furnace slag), `fly_ash`, `water`, `superplasticizer`, `coarse` (coarse aggregate), and `fine` (fine aggregate). The dataset does not identify sites, batches, curing conditions, specimen IDs or collection times. Closely related recipes can occur on both sides of the split. These data support a retrospective comparison within the archive.

## Reproduce with Aner 0.1.2

From the source directory containing `prepare.aner`, the following commands regenerate both derived CSVs in a separate directory. Aner performs all filtering, grouping, averaging and cohort selection. The two shell utilities separate its consecutive CSV outputs. The source hash identifies the exact input, including its original line endings.

```sh
mkdir -p reproduced
aner run prepare.aner > reproduced/tables.txt
head -n 417 reproduced/tables.txt > reproduced/formulations.csv
tail -n 84 reproduced/tables.txt > reproduced/outcomes.csv
cmp data/formulations.csv reproduced/formulations.csv
cmp data/outcomes.csv reproduced/outcomes.csv
```

| File | Data rows | SHA-256 |
| --- | ---: | --- |
| `concrete-uci.csv` | 1,030 | `8d4b15b6fc68cd932d745cbd663d5ceae66dd54422e99c1e4865f2936ab7e2af` |
| `formulations.csv` | 416 | `87dfad96051db7075344215360a36e3a567b32c3d482ef58133fbc766039c71a` |
| `outcomes.csv` | 83 | `ef96ff12d7dc46490c020903b820f6ef94bb61806e756f518d00a8fcc0980edd` |
