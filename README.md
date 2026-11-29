# HH-RLHF Alignment Audit

**What Binary Preference Labels Leave Out in AI Alignment** is a secondary-data research project by Muhammad Amjad. It examines value trade-offs, factual confidence, stakeholder context, and review triage in Anthropic HH-RLHF preference pairs.

## Verified Kaggle run

The offline Kaggle run completed successfully. It verified four frozen corpus archives and eight annotation files, computed all five research questions, and exported 10 PDF figures and 10 CSV result tables. All 10 tables matched an independent local execution of the same code and inputs byte for byte.

| File | Purpose |
|---|---|
| [HH_RLHF_Kaggle_Verification_v2.ipynb](HH_RLHF_Kaggle_Verification_v2.ipynb) | Notebook source used for the successful Kaggle run |
| [HH_RLHF_Kaggle_Verified_Results.zip](HH_RLHF_Kaggle_Verified_Results.zip) | Kaggle-generated aggregate results, run status, reliability diagnostics, and provenance |
| [HH_RLHF_Alignment_Audit.ipynb](HH_RLHF_Alignment_Audit.ipynb) | Initial implementation and annotation workflow |
| [Target_Journal.txt](Target_Journal.txt) | Target journal |

Results ZIP SHA-256

`ba27136738722c8972e3dd7043f6ca6b4e297c8be4e1c0db4c4b612c32412a43`

## Reproduce the run

1. Open the verification notebook in Kaggle or Jupyter. Use Python 3.11 or later with the packages in [requirements.txt](requirements.txt). The exact Kaggle versions are recorded in the results ZIP.
2. Use the [public HH-RLHF corpus](https://huggingface.co/datasets/Anthropic/hh-rlhf/tree/09be8c5bbc57cb3887f3a9732ad6aa7ec602a1fa) at revision `09be8c5bbc57cb3887f3a9732ad6aa7ec602a1fa`. The verification notebook expects the four train/test archives from `helpful-base` and `harmless-base` and the eight annotation CSVs. See the notebook and provenance for names and expected hashes.
3. Attach the frozen private input bundle or its extracted files. For local execution, set `HH_KAGGLE_INPUT_ROOT` and `HH_WORK_DIR` to the input directory and a dedicated writable working directory. Frozen review inputs are privately held, so a fresh public checkout can inspect the code and results and requires authorized inputs for an exact rerun.
4. Run all cells. The notebook checks the sample and input hashes, verifies each research question status, and writes `hh_rlhf_results.zip`.

## Scope and evidence limitations

This release documents technical execution. All 1,095 factual claims are coded as having insufficient evidence, with zero source URLs recorded. RQ2 and the claim-dependent component of RQ5 are conditional on those annotations. RQ4 uses 18 of 26 cases marked validated in the supplied file. The notebook checks their format and assigned IDs. It cannot establish how the underlying judgments were produced.

Target journal: [Ethics and Information Technology](https://link.springer.com/journal/10676). Reference study: [Dahlgren Lindström et al. (2025)](https://doi.org/10.1007/s10676-025-09837-2). Citation metadata is in [CITATION.cff](CITATION.cff).
