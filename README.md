# Five tests for 28-day concrete strength

A materials lab has five test slots. Which of 83 candidate concrete formulations should it choose to find mixes that reach 50 MPa after 28 days? This Aner 0.1.2 case replays that decision against I-Cheng Yeh’s laboratory measurements. The five mixes selected by Ridge regression all reached the research target. A water-to-binder rule found four. [Dataset](https://doi.org/10.24432/C5PK67) · [Original study](https://doi.org/10.1016/S0008-8846(98)00165-3)

## Where the agent earns its place

For a recurring five-slot screen, run `screen.aner`. A fitted model and a ranking rule already solve that problem. Adding a language model does not improve the strength estimates.

The notebook addresses a different moment in the lab meeting. The scientist has the shortlist and wants to change the question. One colleague wants to challenge a choice. Another wants to use less cement. A third asks about cost, a quantity the archive never measured. They can change one question in the notebook, inspect how Qwen interpreted it, and reuse the same fit. Aner owns the permitted calculations, eligible rows, numbers and units.

The case defines a `LabDesk` with two methods. In the question cell, `ask` interprets the request and prepares a checked plan. The notebook displays the operation, row and scope for the scientist to inspect.

```aner
let question = "Which mix does the ratio rule add that the fitted model leaves out?"
let plan = lab.ask(question)
if plan.is_ok() { print(plan.unwrap().describe()) } else { print(plan.unwrap_err()) }
```

The separate dispatch cell calls `lab.run(plan.unwrap())` only for an accepted plan. It supplies the predictor with one selected formulation. Neither the LLM nor the user needs to calculate a strength or look up a row number by hand.

| What the scientist wants to know | Evidence the program needs | Result on this archive |
| --- | --- | --- |
| Which mix did the water-to-binder rule add? | Compare the two frozen rankings | Row 909. Ridge predicts 55.65 MPa. |
| Which mix did Ridge add? | Read the same rankings in the opposite direction | Row 754. Ridge predicts 61.88 MPa. |
| Which of the five Ridge selections uses the least cement? | Compare the recorded cement mass of those five recipes | Row 130 uses 362.6 kg/m³. Ridge predicts 60.50 MPa. |
| Which mix costs least? | Ingredient prices, absent from the archive | The agent reports that the operation is unsupported. It makes zero follow-up predictions. |

This is a bounded research assistant. A programmer defines and tests the supported operations once. A scientist can ask for those operations in their own words. A new analytical method still needs a native implementation. Both the agent and the direct program use the same predictor, so the five-of-five result measures the screening rule. The follow-up examples demonstrate flexibility and control. The study did not measure staff time saved.

In development, an earlier prompt declined the valid cement question. The revised prompt tells Qwen to choose an operation and leaves its calculation to Aner. Inspecting the interpreted operation matters even when a tool call is technically valid.

## Run the scientist’s notebook

Open `lab-agent.anernb` in the Aner notebook editor with the working directory set to this folder. Use Aner 0.1.2 on macOS or Linux. For the live cells, start Ollama locally with `qwen2.5:14b-instruct` available at `http://127.0.0.1:11434`. The recorded example used model ID `7cdf5a0187d5`. [Aner downloads](https://anerlang.org/downloads) · [Scientific agent reference](https://anerlang.org/docs/agent)

1. Run the preparation cells. Aner fits a standardized Ridge regression on 333 formulations. The 83 candidate rows supply seven ingredient masses in kg/m³. Their strength field is masked.
2. Run the proposal cell. Qwen requests the scientist’s `predict_strength` tool for `candidate_28d`. Inspect its name and scope. Running the dispatch cell supplies the trusted fit and candidate features. Stop at the proposal to withhold execution.
3. Freeze the five highest predictions. Change the follow-up question and inspect the proposed operation. Aner resolves it against the frozen queues or ingredient data. Inspecting and running an eligible proposal grants the predictor one formulation.
4. Open the historical measurements in the scoring cell. The notebook checks row identity, units and exact numerical agreement against a direct native prediction for every candidate. A lab would still need to manufacture and test new specimens.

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

The expected blind count is 5 × 13 / 83. The two ranked queues share four IDs. Ridge adds row 754 (67.31 MPa measured). The ratio rule adds row 909. A scientist asked to review that disagreement. The one-row predictor returned 55.65 MPa and the archived test measured 44.52 MPa. [Five selected formulations](results/queue.csv) · [Agent calls and checks](results/agent-run.json)

Across all 83 candidates, mean absolute error was 5.16 MPa. Using the training mean as a constant forecast gave 11.81 MPa. Row 384 had the highest measured strength, 78.80 MPa. Its 51.55 MPa forecast left it outside the top five.

## Interpretation

Every fifth distinct 28-day formulation in source order was held out. Equal seven-ingredient tuples stay together, and multiple listed strengths for one formulation are averaged. Related recipes can still occur on both sides. No site or batch identifiers are available to measure transfer to a new plant. The five slots and 50 MPa criterion are choices for this retrospective study. Results describe this single archived comparison.
