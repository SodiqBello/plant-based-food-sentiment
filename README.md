# What do shoppers really think of plant-based food?

**Aim:** To build and test a model that picks out how shoppers feel about each aspect of plant-based food from their online reviews, and to understand what shapes their opinions.

## Introduction

Star ratings say whether people like a product, but not why. A middling rating can hide strong approval of a product's nutrition and disappointment with its texture. Online reviews hold that detail, in the words of people who bought the product, but there are far too many to read by hand.

This project reads Amazon reviews of plant-based food and works out how people feel about six things separately: **taste, texture, price, packaging, nutrition and ethics**.

It was my MSc Data Science dissertation. I also have a BSc in Food Science.

## What I found

- **Price drew the most criticism in the original analysis.** 24% of the price reviews I labelled were negative, against 14% for taste. A later check suggests packaging is criticised about as often, once wrongly tagged reviews are removed.
- **Taste, ethics and nutrition were strengths.** Between 69% and 79% of those reviews were positive.
- **Texture divided people.** 55% were positive, and it was the hardest aspect for the model to judge.

| Aspect | Reviews labelled | Positive | Neutral | Negative |
|---|---|---|---|---|
| Taste | 197 | 79% | 8% | 14% |
| Ethics | 149 | 77% | 16% | 7% |
| Nutrition | 176 | 69% | 24% | 7% |
| Texture | 148 | 55% | 30% | 15% |
| Price | 99 | 49% | 26% | 24% |
| Packaging | 177 | 11% | 69% | 20% |

*Rows may not add to 100% because of rounding. The packaging and texture rows are less reliable: see [Limitations](#limitations).*

## Why this matters

Interest in plant-based food is growing, driven by concerns about health, the environment and animal welfare [1, 2]. Keeping customers is harder. Taste and price are among the main barriers to buying again [1]. Consumers often compare plant-based products with conventional animal-derived foods and may reject them if they are perceived as bland, unnatural, or overly processed [1].

For a producer, or anyone encouraging people to eat more plant-based food, my results suggest looking at price, packaging and texture before taste.

## How well does the model work?

I labelled 946 reviews by hand and fine-tuned RoBERTa, a language model, to predict the label. On 190 reviews it had not trained on, it was right **77%** of the time.

| Method | Accuracy | Macro F1 |
|---|---|---|
| Always guess "positive" | 57% | 0.24 |
| Use the star rating | 66% | 0.51 |
| Guess the usual label for each aspect | 70% | 0.47 |
| Word counts (TF-IDF + logistic regression) | 66% | 0.59 |
| **RoBERTa** | **77%** | **0.72** |

Macro F1 counts positive, neutral and negative equally, so a method cannot score well by ignoring the rarer ones. The 95% range for RoBERTa's accuracy is 72% to 83%.

![Accuracy by aspect, and precision, recall and F1 by sentiment](figures/results_visualisation.png)

## How it works

1. **Collect.** Filter Amazon Reviews 2023 for plant-based terms, then clean it: 190,605 verified-purchase reviews.
2. **Tag.** Use keyword lists to find which aspects each review mentions.
3. **Label.** Hand-label a sample drawn evenly enough to cover all six aspects.
4. **Train.** Fine-tune RoBERTa on 756 reviews and test it on 190.
5. **Check.** Compare it with simpler methods and test the keyword tags.

| Notebook | Step |
|---|---|
| [01_data_preparation](notebooks/01_data_preparation.ipynb) | Collect and clean |
| [02_aspect_extraction](notebooks/02_aspect_extraction.ipynb) | Tag aspects |
| [03_annotation](notebooks/03_annotation.ipynb) | Sample and label |
| [04_roberta_model](notebooks/04_roberta_model.ipynb) | Train and test |
| [05_baselines_and_checks](notebooks/05_baselines_and_checks.ipynb) | Compare and check (added after the dissertation) |

## Limitations

- **Some aspect tags are wrong.** The keyword search matches parts of words, so "thin" (texture) also finds "thing", and "can" (packaging) also finds the verb. About four in ten texture reviews and 45% of packaging reviews in my sample seem to have been tagged only this way. With a stricter search, negative packaging reviews rise from 20% to about 30%.
- **One person labelled everything,** so I cannot measure how often another reader would agree.
- **The test set is small.** Only 26 of its 190 reviews are negative.
- **The reviewers are not typical shoppers.** They chose to buy the product, so they probably like it more than the general public would.
- **Some reviews are about other products,** such as cereal eaten with almond milk, because the filter looks for any mention of a plant-based term.

**Next steps:** rebuild the tags with whole-word matching, have a second person label a sample, and test whether naming the aspect helps RoBERTa.

## Run it yourself

```bash
pip install -r requirements.txt
```

Download the source data as described in [data/README.md](data/README.md), then run the notebooks in order from the `notebooks` folder. Notebook 4 needs a GPU, and a free Google Colab one is enough. The review text and my labels are not included, for the reasons given there.

## References

1. Kershaw, J., Nolden, A., Ellinger, L. and Dlamini, N. N. (2025). Consumers' perceptions of plant-based alternatives relative to the foods they directly imitate. *Food Quality and Preference*, 129, 105519. https://doi.org/10.1016/j.foodqual.2025.105519
2. Pointke, M., Ohlau, M., Risius, A. and Pawelzik, E. (2022). Plant-based only: Investigating consumers' sensory perception, motivation, and knowledge of different plant-based alternative products on the market. *Foods*, 11(15), 2339. https://doi.org/10.3390/foods11152339
