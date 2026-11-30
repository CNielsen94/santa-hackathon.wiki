# Scoring yourself

You measure your pipeline on letters with answers that it hasn't seen: a dev split of the train,
test and known-fake letters. On the final day the organisers do the same with the output
of your code on 150 new letters. The full step-by-step guide, with example output, is
[SCORING.md](https://github.com/CNielsen94/santa-hackathon/blob/main/SCORING.md). In the commands
below, write `python3` instead of `python` on Mac and Linux.

## 1. Set some letters aside

```
python split_train.py train/train.jsonl test/test.jsonl known_fakes/known_fakes.jsonl --dev 300
```

This writes `split/build.jsonl` (3,138 **build letters**, to build your pipeline with) and
`split/dev.jsonl` (300 **dev letters**, to score on). The split is stratified: every language, and
fake and genuine letters, have the same share in dev as in all the letters. Use the same split for
the whole hackathon.

Don't train or tune anything on the dev letters, the fake cut-off included. If you tune until dev
scores well, dev can no longer tell you how well your pipeline works.

## 2. Predict

Run your pipeline on the photos of the 300 dev letters (each letter's `image` is in `train/images/`,
`test/images/` or `known_fakes/images/`), and write the results in the [[Submission Format]]. If your pipeline has a `run.py` or a notebook, run that on a
folder with these photos: it is the same thing the organisers will do with the secret letters.

## 3. Check and score

```
python check_submission.py my_dev_predictions.csv --key split/dev.jsonl
python score.py --key split/dev.jsonl --submission my_dev_predictions.csv --only-submitted
```

You get a score for each part (see [[Scoring]]) and a Christmas score for your dev letters.

## Reading the numbers

- The final letters may have a different share of fakes than your dev set, so fake precision and
  the Christmas score can be different there. Use them to compare versions of your
  own pipeline, not to predict your final score.
- Reading, names, wish extraction, routing and "genuine letters wrongly flagged" carry over to the
  final letters much better.
