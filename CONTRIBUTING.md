# Contributing to the quantum-measurement research scaffold

This is a falsifiable research programme using standard quantum measurement and decoherence experiments. It does not claim to solve collapse or establish physics beyond standard quantum mechanics.

## Reproduce before extending

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest -q
```

Read the [research status](README.md#current-research-state), [methods note](methods_note.md) and [validation tracker](https://github.com/workingclassbuddha/cd-quantum-measurement/issues/1).

## Data and evidence

For each new dataset, document the original paper, figure or table, extraction method, digitization uncertainty, units, calibration, assumptions and data reuse rights. Link rather than redistribute restricted source material. Distinguish original measurements from reconstructed and synthetic data.

For a proposed model comparison, freeze the parameterization, endpoints, controls and holdout conditions before evaluating the target results. Compare against relevant standard-QM explanations. Preserve failed, inconclusive and non-identifiable outcomes alongside positive ones.

Submit the exact commands, commit, environment, test outcomes and paths to generated summaries. Use the repository citation metadata and cite the original papers. Never include personal correspondence or private author data without permission.
