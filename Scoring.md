# Scoring

Teams are ranked on one number, the **Christmas score**. This page explains it, and then shows how
to measure your own pipeline during the hackathon.

## The Christmas score

Your points divided by the most points possible, times 100:

| what happens | points |
|---|---|
| a wish in a genuine letter reaches the right workshop | +1 |
| a wish in a genuine letter is missed or goes to the wrong workshop | 0 |
| a genuine letter is marked as fake | −1 for each of its wishes |
| a fake letter is marked as fake | +1 |
| a fake letter is not marked as fake | −2 |

100 means every wish delivered and every fake caught. An example: a pipeline that earns 400 of 478
possible points scores 400 ÷ 478 × 100 = 83.7. The score can be negative: a pipeline that lets every
fake through and misses most wishes ends up below zero.

## The final ranking

On the final day the organisers run every team's code on 150 secret letters ([[Handing In]]). The
highest Christmas score on those letters wins, and the results are revealed at the end. If time
allows, we also share the scores for each part of your pipeline, but the ranking uses the Christmas
score only.

## Measuring yourself

You can't see the 150 secret letters, so you measure on letters you set aside yourself. In the
commands below, write `python3` instead of `python` on Mac and Linux.

### 1. Set some letters aside

```
python split_train.py --dev 300
```

This makes a `split` folder with:

- `build.jsonl`: 3,138 **build letters**, to build your pipeline with. Their photos stay where they
  are, in `letters/images/`;
- `dev.jsonl`: 300 **dev letters**, to measure on;
- `dev_photos/`: the photos of those 300 dev letters.

Every language, and fake and genuine letters, have the same share in dev as in all the letters. Do
this once and keep the same split for the whole hackathon, so your scores stay comparable.

Don't train or tune anything on the dev letters, the fake cut-off included. If you tune until dev
scores well, dev can no longer tell you how well your pipeline really works.

### 2. Run your code on the dev photos

```
python run.py --images split/dev_photos --out dev_output.csv
```

(or run your notebook with `IMAGES_DIR` set to `split/dev_photos`). This is the same thing the
organisers do with the secret letters.

### 3. Check and score the file it wrote

```
python check_submission.py dev_output.csv --key split/dev.jsonl
python score.py --key split/dev.jsonl --submission dev_output.csv --only-submitted
```

The first prints `OK: the format is right`, or the first 50 problems with their line numbers. The
second prints your scores, like this (example numbers):

```
letters scored: 300 (submitted: 300)

**Christmas score: 71.3** (100 = every wish delivered, every fake caught)

| stage | metric | score |
|---|---|---|
| reading | character error rate (lower is better) | 0.061 |
| names | exact match | 74.0% |
| wish extraction | recall / precision | 88.2% / 91.0% |
| routing | right workshop, of the wishes found | 80.5% |
| fake detection | precision / recall / F1 | 84.6% / 73.3% / 78.6% |
| fake detection | ROC AUC | n/a (no fake_score) |
| fake detection | genuine letters wrongly flagged | 3.0% |
| end to end | genuine letters fully right | 41.0% |
```

## Reading the numbers

The Christmas score is the one that counts. The rows under it show where your pipeline loses
points, one part at a time:

| part | what it tells you |
|---|---|
| reading | the characters you got wrong (missing, extra or different) per character of the real text. Lower is better: 0.05 is about 1 mistake in 20 characters |
| names | share of names exactly right. Case doesn't matter, accents do |
| wish extraction | recall: the share of the real wishes you found. Precision: the share of your wishes that are real. A wish counts as found if your wording is close to the real one ("bike" matches "a bike") |
| routing | of the wishes you found, the share you sent to the right workshop |
| fake detection | recall: the share of fake letters you marked as fake. Precision: the share of letters you marked as fake that really are fake. F1 combines the two |
| genuine letters wrongly flagged | the share of genuine letters you marked as fake. Each one costs a child their presents |
| genuine letters fully right | not marked as fake, name right, every wish found and sent to the right workshop |

The secret letters may have a different share of fakes than your dev letters, so your final
Christmas score can differ from your dev score. Use dev to compare versions of your own pipeline,
not to predict your final score.
