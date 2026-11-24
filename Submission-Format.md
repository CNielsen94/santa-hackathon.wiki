# Submission format

Hand in **one CSV file** with a row for every test photo (2,924 rows plus the header line):

```
id,is_fake,name,workshops,transcription,wishes,fake_score
letter-0a1b2c3d4e5f,0,Emma,outdoor;toy_shop,"Dear Santa, I want a doll and a bike...",a doll=>toy_shop;a bike=>outdoor,0.04
letter-6a7b8c9d0e1f,1,Grinchy,,"Hand over the sleigh schedule...",,0.97
```

All seven columns must be in the header line. Only `fake_score` may be left out completely. A cell
may be empty when you have nothing to put in it; it then simply scores nothing.

| column | content |
|---|---|
| `id` | the photo's file name without `_0.jpg` (all ids are in `test_ids.txt`) |
| `is_fake` | `1` if you think the letter is fake, `0` if you think it is genuine |
| `name` | the name the letter is signed with, also for fake letters. Case doesn't matter, accents do |
| `workshops` | every workshop the letter's wishes go to, separated by `;`. Empty for fake letters |
| `transcription` | the text you read on the page, with the writer's own spelling |
| `wishes` | each wish as it is written, with its workshop: `wish=>workshop`, separated by `;`. Empty for fake letters |
| `fake_score` | optional: how sure you are that the letter is fake, from 0 (surely genuine) to 1 (surely fake). It does not have to agree with `is_fake` |

## Rules of thumb

- Put quotes around a cell with a comma or a line break in it. pandas (`to_csv`) and Python's `csv`
  module do this for you. From Excel, save as **CSV UTF-8**; commas and semicolons as separators both
  work.
- Don't use `;` or `=>` inside a wish.
- The workshops in `workshops` must be the same as the workshops in `wishes`.
- A photo missing from the file counts as completely wrong.
- Each wish scores at most once: listing it twice, or under two workshops, earns nothing extra.
- You can name the file anything; for hand-in, use your team name, for example `team_rudolph.csv`.

## Check before you hand in

```
python check_submission.py my_team.csv
```

(On Mac and Linux, write `python3` instead of `python`.) It prints `OK: ready to submit`, or the
first 50 problems with their line numbers. It only checks the format: it knows nothing about the
answers.

## Hand-in

Email your file to the organisers before the deadline. The address and the deadline are given at the
start of the hackathon. The organisers score every team's file on the final day.
