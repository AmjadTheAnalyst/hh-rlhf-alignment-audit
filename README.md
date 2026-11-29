# What Binary Preference Labels Leave Out in AI Alignment

Final four-question technical audit of observable response cues in Anthropic HH-RLHF, by Muhammad Amjad. The study compares reply length, explicit non-compliance wording, explicit uncertainty wording, and web-link strings within chosen–rejected pairs.

## Final Kaggle artifacts

- [Source notebook](HH_RLHF_Final.ipynb)
- [Executed Kaggle notebook](HH_RLHF_Final_Kaggle_Executed.ipynb)
- [Aggregate results ZIP](HH_RLHF_Final_Kaggle_Results.zip)

The saved Kaggle execution completed all seven cells on 4,642 eligible pairs from the two pinned public test files. The eight research tables match the independent local Jupyter execution byte for byte. The ZIP carries eight PDF figures, eight research tables, corpus flow, run status, and provenance.

## Reproduce the analysis

Import the source notebook on Kaggle, enable internet, and run all cells. The notebook downloads and verifies the pinned public inputs and produces `/kaggle/working/hh_rlhf_results.zip`. It can also use verified offline copies of the same public archives. No private annotations are required.

This is a descriptive technical audit of measured text features. Its inferences are limited to the selected HH-RLHF test releases and the documented rules. The [earlier annotation-based analysis](https://github.com/AmjadTheAnalyst/hh-rlhf-alignment-audit/releases/tag/v0.2.0) is retained for provenance.
