# What Binary Preference Labels Leave Out in AI Alignment

Muhammad Amjad · Team Solo · University of Europe for Applied Sciences

This four-question audit compares observable features of chosen and rejected assistant replies in the helpful-base and harmless-base test subsets of Anthropic HH-RLHF.

## Final technical submission

[Browse submissions](submissions/) for the public review materials.

| Item | Where to find it |
| --- | --- |
| Runnable notebook | [Source notebook](HH_RLHF_Final.ipynb) |
| Saved run | [Executed Kaggle notebook](HH_RLHF_Final_Kaggle_Executed.ipynb) |
| Verified outputs | [Browse all figures and tables](results/) · [Download the aggregate results ZIP](https://github.com/AmjadTheAnalyst/hh-rlhf-alignment-audit/releases/download/v1.0.0/HH_RLHF_Final_Kaggle_Results.zip) |
| Versioned copies | [GitHub v1.0.0](https://github.com/AmjadTheAnalyst/hh-rlhf-alignment-audit/releases/tag/v1.0.0) · [Zenodo v1.0.0](https://doi.org/10.5281/zenodo.24664036) |
| Selected journal | [Ethics and Information Technology](Target_Journal.txt) |
| Final revised proposal and ChatGPT assessment | Course submission materials |

**Technical status:** Complete for the revised four-question audit. The saved Kaggle run executed all seven code cells on 4,642 eligible pairs (2,339 helpful-base and 2,303 harmless-base). All eight research tables matched an independent local run byte for byte. The ZIP also includes eight PDF figures, corpus flow, run status, and provenance.

**Journal status:** The manuscript write-up and journal submission requirements are pending.

## Research questions

1. How does reply length differ within chosen–rejected pairs?
2. How often do the replies use explicit non-compliance wording?
3. How often do the replies use explicit uncertainty wording?
4. How often do the replies contain web-link strings?

The results describe these text features in the two test subsets. Factual accuracy, safety, and annotators’ reasons for choosing a reply would require separate evidence.

## Reproduce the analysis

- **Kaggle:** Import the source notebook, enable internet access, and run all cells. The notebook verifies the public input files and writes the archive to `/kaggle/working/hh_rlhf_results.zip`.
- **Local Jupyter:** Install the packages in [requirements.txt](requirements.txt), set `HH_WORK_DIR` to a writable directory before starting the kernel, and run the source notebook. For offline execution, set `HH_RAW_DIR` to a directory containing the two official test archives. The run provenance records package versions and input fingerprints.
- **Data:** [Pinned Anthropic HH-RLHF revision](https://huggingface.co/datasets/Anthropic/hh-rlhf/tree/09be8c5bbc57cb3887f3a9732ad6aa7ec602a1fa). The analysis uses the released preference labels and deterministic text measurements.

## Earlier work

The earlier annotation-based audit is available through the [v0.2.0 release](https://github.com/AmjadTheAnalyst/hh-rlhf-alignment-audit/releases/tag/v0.2.0). Cite the final audit using the [v1.0.0 Zenodo DOI](https://doi.org/10.5281/zenodo.24664036).
