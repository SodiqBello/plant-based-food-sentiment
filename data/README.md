# Data

The datasets are not in this repository. The reviews were written by Amazon customers, and the dataset's publishers [say they cannot assign it a licence](https://huggingface.co/datasets/McAuley-Lab/Amazon-Reviews-2023/discussions/1), so the text is not redistributed here.

## Get the source files

From [Amazon Reviews 2023](https://huggingface.co/datasets/McAuley-Lab/Amazon-Reviews-2023) (McAuley Lab), download the review and metadata files for two categories, unzip them and put them in this folder:

- `Grocery_and_Gourmet_Food.jsonl`
- `Health_and_Household.jsonl`
- `meta_Grocery_and_Gourmet_Food.jsonl`
- `meta_Health_and_Household.jsonl`

## Files the notebooks create

| File | Made by | Contents |
|---|---|---|
| `plant_based_reviews_final.csv` | Notebooks 1 and 2 | 190,605 cleaned reviews with aspect tags |
| `annotation_sample_blank.csv`, `annotation_topup_blank.csv` | Notebook 3 | Reviews to label |
| `annotation_sample.csv`, `annotation_topup.csv` | By hand | The same reviews with a `sentiment` column filled in |
| `annotation_final.csv` | Notebook 3 | 946 labelled reviews |
| `test_results_full.csv` | Notebook 4 | RoBERTa's prediction for each test review |

The hand-made labels are not published, because they are stored with the review text. To run notebooks 3 to 5 you would need to label the samples yourself.

## Citation

Hou, Y., Li, J., He, Z., Yan, A., Chen, X. and McAuley, J. (2024). *Bridging Language and Items for Retrieval and Recommendation*. arXiv:2403.03952.
