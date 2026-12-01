# Five tests for 28-day concrete strength

A materials lab has five test slots. Which of 83 candidate concrete formulations should it choose to find mixes that reach 50 MPa after 28 days? This Aner 0.1.2 case replays that decision against I-Cheng Yeh’s laboratory measurements. The five mixes selected by Ridge regression all reached the research target. A water-to-binder rule found four. [Dataset](https://doi.org/10.24432/C5PK67) · [Original study](https://doi.org/10.1016/S0008-8846(98)00165-3)

## Run the scientist’s notebook

Open `lab-agent.anernb` in the Aner notebook editor with the working directory set to this folder. Use Aner 0.1.2 on macOS or Linux. For the live cells, start Ollama locally with `qwen2.5:14b-instruct` available at `http://127.0.0.1:11434`. The recorded example used model ID `7cdf5a0187d5`. [Aner downloads](https://anerlang.org/downloads) · [Scientific agent reference](https://anerlang.org/docs/agent)

1. Run the preparation cells. Aner fits a standardized Ridge regression on 333 formulations. The 83 candidate rows supply seven ingredient masses in kg/m³. Their strength field is masked.
2. Run the proposal cell. Qwen requests the scientist’s `predict_strength` tool for `candidate_28d`. Inspect its name and scope. Running the dispatch cell supplies the trusted fit and candidate features. Stop at the proposal to withhold execution.
3. Freeze the five highest predictions. The notebook then asks Qwen which row appears only on the competing binder list. Aner checks its reply against the two rankings. Inspecting and running the next proposal grants the tool that one formulation.
4. Open the historical measurements in the scoring cell. The notebook checks row identity, units and exact numerical agreement against a direct native prediction for every candidate. The two tool calls produce computational predictions. A lab would still need to manufacture and test new specimens.

## Reproduce the measurements offline

Run these commands from the directory containing this README. The ranked results and scientific comparisons work on the native CLI without a model server.

```sh
aner --version
aner run screen.aner --prod
aner run binder_baseline.aner --prod
```

The last CSV table printed by `screen.aner` contains the 83 predictions and measurements in [predictions.csv](results/predictions.csv). The first table printed by `binder_baseline.aner` contains the label-free ranking in [binder-queue.csv](results/binder-queue.csv). To compare both with the captured files on macOS or Linux, run:

```sh
aner run screen.aner --prod | sed -n '/^row_id,predicted_mpa,observed_mpa$/,$p' | cmp - results/predictions.csv
aner run binder_baseline.aner --prod | head -n 6 | cmp - results/binder-queue.csv
```

The [data notes](data/README.md) give the original download, license, file hashes, exact split and instructions for regenerating the two analytical files with `prepare.aner`.

## Recorded outcome

| Selection rule | Reached 50 MPa in five slots |
| --- | ---: |
| Highest predicted strength | 5 |
| Lowest water/(cement + slag + fly ash) | 4 |
| Uniform draw of five distinct formulations | 0.78 expected |

The expected blind count is 5 × 13 / 83. The two ranked queues share four IDs. Ridge adds row 754 (67.31 MPa measured). The ratio rule adds row 909. Qwen identified 909 from just the two lists of IDs. The one-row predictor returned 55.65 MPa and the archived test measured 44.52 MPa. The recorded run also tested a substituted row and a mismatched scope. [Five selected formulations](results/queue.csv) · [Agent calls and checks](results/agent-run.json)

Across all 83 candidates, mean absolute error was 5.16 MPa. Using the training mean as a constant forecast gave 11.81 MPa. Row 384 had the highest measured strength, 78.80 MPa. Its 51.55 MPa forecast left it outside the top five.

## Interpretation

Every fifth distinct 28-day formulation in source order was held out. Equal seven-ingredient tuples stay together, and multiple listed strengths for one formulation are averaged. Related recipes can still occur on both sides. No site or batch identifiers are available to measure transfer to a new plant. The five slots and 50 MPa criterion are choices for this retrospective study. Results describe this single archived comparison.
