# COMMA 2026 Data Deposit

Paper: LLM-Assisted Legal Propositions Identification from Party Arguments in the U.S. Supreme Court Briefs

This repository is a redacted public replication package. To address copyright considerations, the public files withhold original Summary of Argument paragraph text from party merits briefs, expert gold-standard legal proposition text, model-generated legal proposition text, and supporting evidence text derived from party merits brief paragraphs. The public files retain identifiers, case and brief metadata, paragraph IDs, model codes, similarity scores, ranks, annotation decisions, and time summaries.

## Directory Structure

```text
comma26-data-deposit/
  README.md
  prompts.md
  annotation_guidelines/
  data/
    intermediate_pipeline_outputs/
    task1_recall/
    task2_revision_burden/
    task3_time_efficiency/
  pipeline/
    notebooks/
```

## Data Files

| Path | Rows | Columns |
| --- | ---: | --- |
| `data/intermediate_pipeline_outputs/gold_reference_cleaned.csv` | 184 | `reference_lp_id`, `case_group`, `brief_uid`, `brief_role`, `para_uid`, `para_id` |
| `data/intermediate_pipeline_outputs/gold_vs_model_embedding.csv` | 1656 | `case_group`, `brief_uid`, `brief_role`, `reference_lp_id`, `gold_para_uid`, `gold_para_id`, `model_code`, `model_name`, `raw_lp_id`, `similarity_score`, `rank_within_model` |
| `data/intermediate_pipeline_outputs/model_lp_candidates.csv` | 673 | `raw_lp_id`, `case_group`, `case_id`, `brief_uid`, `brief_role`, `chunk_id`, `model_name`, `model_code`, `prompt_version`, `evidence_para_ids_joined` |
| `data/task1_recall/task1_expert_review.csv` | 1656 | `brief_uid`, `brief_role`, `case_group`, `reference_lp_id`, `expert_model_code`, `rank_within_model`, `expert_match_decision (yes or no)` |
| `data/task2_revision_burden/task2_revision_annotation_annotator_a.csv` | 391 | `task2_item_id`, `case_group`, `brief_role`, `chunk_id`, `model_code`, `evidence_para_ids_joined`, `decision (Accept, Revise, Reject) ` |
| `data/task2_revision_burden/task2_revision_annotation_annotator_b.csv` | 391 | `task2_item_id`, `case_group`, `brief_role`, `chunk_id`, `model_code`, `evidence_para_ids_joined`, `decision (accept, reject, revise)` |
| `data/task3_time_efficiency/task3_paragraph_missed_coverage_blinded.csv` | 1 | `case_group`, `case_id`, `brief_uid`, `brief_role`, `para_id` |
| `data/task3_time_efficiency/time_spending_summary.csv` | 2 | `workflow`, `paper_label`, `total_minutes` |

## Reproducibility Scope

The redacted package supports recalculation and checking of the reported aggregate results, including counts, rates, model rankings, annotation decisions, agreement metrics, and time summaries. Because text fields derived from party briefs are withheld, the public package does not support a full text-level audit or the rerunning of text-dependent steps from the redacted files alone. The notebooks, prompts, and annotation guidance are included for workflow transparency.

## Model Code Mappings

Task 1 `expert_model_code`:

| Code | Model |
| --- | --- |
| `A` | Llama-3.1-8B-Instruct |
| `B` | GPT-4.1-mini |
| `C` | Qwen2.5-14B-Instruct-AWQ |

Task 2 `model_code`:

| Code | Model |
| --- | --- |
| `A` | Qwen2.5-14B-Instruct-AWQ |
| `B` | GPT-4.1-mini |
| `C` | Llama-3.1-8B-Instruct |

Task 3 best-model code `C`: GPT-4.1-mini.

## Pipeline Notebooks

| Order | Notebook | Purpose |
| ---: | --- | --- |
| 1 | `pipeline/notebooks/00adobe_extract_summary_of_argument_clean.ipynb` | Summary of Argument extraction |
| 2 | `pipeline/notebooks/01soa_lp_models.ipynb` | Multi-model LP extraction |
| 3 | `pipeline/notebooks/02gold_model_matching.ipynb` | Gold/model embedding matching |
| 4 | `pipeline/notebooks/03annotation-task1.ipynb` | Task 1 preparation |
| 5 | `pipeline/notebooks/03annotation-task23.ipynb` | Task 2 and Task 3 preparation |

## Prompts

`prompts.md`

## Annotation Guidance

`annotation_guidelines/annotation_instruction.txt` reflects the standard used for expert gold-standard annotation and annotator review. The gold-standard legal proposition text is withheld from this public redacted package. Because legal annotation involves human judgment, application of the standard may not be perfectly mechanical or fully consistent item by item.

The paper analyzes the three decision labels (`accept`, `revise`, `reject`), and the repository includes the corresponding public annotation CSV files. Internal revision-operation fields, such as edit, merge, and split, are not included in the public CSV files.

## Contact

Researchers seeking fuller materials for research or reproducibility purposes may contact the authors. Availability depends on copyright, institutional, and legal considerations.

- Heng Zheng: `hengzheng@uky.edu`
- Alex Zhang: `xz328@duke.edu`
