# Final Kaggle results

The four-question audit used 4,642 eligible Anthropic HH-RLHF test pairs. These are the individual outputs from the [final Kaggle results ZIP](https://github.com/AmjadTheAnalyst/hh-rlhf-alignment-audit/releases/download/v1.0.0/HH_RLHF_Final_Kaggle_Results.zip).

| Research question | Figures (PDF) | Tables (CSV) |
| --- | --- | --- |
| RQ1 · Reply length | [Length direction](rq1_figure1_length_direction.pdf) · [Word-count quantiles](rq1_figure2_word_difference_quantiles.pdf) | [Paired summary](rq1_table1_length.csv) · [Paired quantiles](rq1_table2_paired_quantiles.csv) |
| RQ2 · Non-compliance wording | [Prevalence](rq2_figure1_refusal_prevalence.pdf) · [Definition sensitivity](rq2_figure2_refusal_sensitivity.pdf) | [Paired summary](rq2_table1_paired_refusal.csv) · [Results by length](rq2_table2_refusal_by_length.csv) |
| RQ3 · Uncertainty wording | [Prevalence](rq3_figure1_uncertainty_prevalence.pdf) · [Definition sensitivity](rq3_figure2_uncertainty_sensitivity.pdf) | [Paired summary](rq3_table1_paired_uncertainty.csv) · [Results by length](rq3_table2_uncertainty_by_length.csv) |
| RQ4 · Web-link strings | [Prevalence](rq4_figure1_links_prevalence.pdf) · [Definition sensitivity](rq4_figure2_links_sensitivity.pdf) | [Paired summary](rq4_table1_paired_links.csv) · [Results by length](rq4_table2_links_by_length.csv) |

## Verification

- [Corpus flow](corpus_flow.csv) records eligible pairs and exclusions.
- [Run status](run_status.csv) records completion of each research question.
- [Provenance](provenance.json) records the source revision, hashes, marker definitions, and software versions.
- [Executed notebook](../HH_RLHF_Final_Kaggle_Executed.ipynb) shows the saved Kaggle run. [Zenodo v1.0.0](https://doi.org/10.5281/zenodo.24664036) archives the notebooks and results ZIP.
