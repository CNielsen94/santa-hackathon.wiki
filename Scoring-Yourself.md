# Scoring yourself

The released test photos have no answers in the repository, so you measure your pipeline on training letters
it hasn't seen, plus the known fakes. On the final day the organisers do the same with the output
of your code on 150 new letters. The full step-by-step guide, with example output, is
[SCORING.md](https://github.com/CNielsen94/santa-hackathon/blob/main/SCORING.md). In the commands
below, write `python3` instead of `python` on Mac and Linux.

## 1. Set some letters aside

```
python split_train.py train/train.jsonl --dev 100
```

This writes `train/build.jsonl` (400 **build letters**, to build your pipeline with) and
`train/dev.jsonl` (100 **dev letters**, to score on). Use the same split for the whole hackathon.

Do the same with the known fakes: look at some while you build, and keep the rest for checking. If
you tune your fake detection until it catches all 15, they can no longer tell you how well it works.

## 2. Predict

Run your pipeline on the photos of the 100 dev letters **and** the 15 known fakes, and write the
results in the [[Submission Format]]. If your pipeline has a `run.py` or a notebook, run that on a
folder with these photos: it is the same thing the organisers will do with the secret letters.

## 3. Check and score

```
python check_submission.py my_dev_predictions.csv --key train/dev.jsonl known_fakes/known_fakes.jsonl
python score.py --key train/dev.jsonl known_fakes/known_fakes.jsonl --submission my_dev_predictions.csv --only-submitted
```

You get a score for each part (see [[Scoring]]) and a Christmas score for your dev letters.

## Reading the numbers

- In your dev set about 1 letter in 8 is fake. The final letters have a different share, so fake
  precision and the Christmas score will be different there. Use them to compare versions of your
  own pipeline, not to predict your final score.
- Reading, names, wish extraction, routing and "genuine letters wrongly flagged" carry over to the
  final letters much better.
