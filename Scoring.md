# Scoring

Every part of your pipeline gets its own score, so you can see where it loses points. Your rank
comes from one number, the Christmas score.

## Stage scores

| stage | metric | what it tells you |
|---|---|---|
| reading | character error rate of `transcription` | wrong characters per character of the real text. Lower is better: 0.05 is about 1 mistake in 20 characters |
| names | exact match | case doesn't matter, accents do |
| wish extraction | recall and precision | recall: share of the real wishes you found. Precision: share of your wishes that are real. Close spellings count ("bike" matches "a bike") |
| routing | right workshop, of the wishes found | measured only on wishes you found, so it scores routing on its own |
| fake detection | precision, recall, F1, ROC AUC | precision: share of your flags that are fakes. Recall: share of the fakes you caught. AUC needs `fake_score` |
| fake detection | genuine letters wrongly flagged | every one of these costs a child their presents |
| end to end | genuine letters fully right | not flagged, every wish found and routed right, name right |

## The Christmas score

Points as a percentage of the best possible total:

| what happens | points |
|---|---|
| a real wish reaches the right workshop | +1 |
| a real wish is lost or goes to the wrong workshop | 0 |
| a real letter is flagged as fake | −1 for each of its wishes |
| a fake letter is caught | +1 |
| a fake letter slips through | −2 |

100 means every wish delivered and every fake caught. Scores can be negative: a pipeline that lets
every fake through and loses most wishes ends up below zero.

## How the final ranking works

The organisers score the test submissions with exactly the same `score.py` that is in this
repository, against the answers for the test letters. See [[Scoring Yourself]] to measure your
pipeline during the week.
