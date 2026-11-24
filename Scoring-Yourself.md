# Scoring yourself

The test letters have no answers in the repository, so you measure your pipeline on training
letters it hasn't seen, plus the known fakes. Everything here needs only Python 3.9 or newer.
The full guide with examples is [SCORING.md](../blob/main/SCORING.md) in the repository.

## 1. Keep some letters aside

```
python split_train.py train/train.jsonl --dev 100
```

This writes `train/build.jsonl` (400 letters to build your pipeline with) and `train/dev.jsonl`
(100 letters to score on). Use the same split all week.

Do the same in your head with the known fakes: look at a few while building, and keep the rest for
checking. A detector tuned until it catches all 15 can't tell you how well it works.

## 2. Predict

Run your pipeline on the photos of the dev letters **and** the 15 known fakes, and write the
results in the [[Submission Format]].

## 3. Score

```
python score.py --key train/dev.jsonl known_fakes/known_fakes.jsonl --submission my_dev_predictions.csv --only-submitted
```

You get every [[Scoring|stage score]] and a Christmas score for your dev mix.

## Reading the numbers

- Your dev mix has 15 fakes in about 115 letters. The test set has its own, unknown mix, so fake
  precision and the Christmas score will differ there. Use them to compare versions of your own
  pipeline, not as a forecast.
- Reading, names, extraction, routing and wrongly flagged genuine letters carry over to the test
  set much better.
