# How to add a study

[Study catalog](../README.md#research-studies) · [Methods](../methodology.md) · [Data guide](../results/README.md)

Organize studies by technical question. Extend an existing topic when a new experiment tests the same question. Assign each new experiment the next unused experiment ID in the [catalog](../results/README.md#experiment-catalog). Use that ID and a descriptive name for new data and figure files. Keep the protocol with its study and link to common methods. Give a new topic a descriptive directory under `studies/` with a `README.md` once there are results to report.

1. State the question and the decision the results can inform.
2. Identify the measured release or experimental build, date, topology, workload and controls. Record the exact public revision when available. Otherwise link to a stable build label in the data guide and retain the exact identifier privately.
3. Explain the observation points, units, thresholds and exclusions. Separate unavailable measurements from measured zeros.
4. Link to a worked example and the underlying rows. Keep new datasets in distinct files under `results/` and add their keys and units to the data guide. Reuse existing figures and data by link.
5. Report failures and limitations alongside the result. If the measurement window or configuration changes, explain what can still be compared.
6. Link the study from the [catalog](../README.md#research-studies). Keep earlier results and their links available. Record corrections in a Corrections section at the end of the affected study, with date, experiment ID, change and impact.

A feature release alone does not require a new study. Update the product documentation for usage changes and record new measurements here when they answer a research question.
