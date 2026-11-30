# Data

Download the three files from the
[release page](https://github.com/CNielsen94/santa-hackathon/releases/tag/v1.0) and unzip each into
a folder with the same name inside the repository's folder ([[Getting Started]] shows how):

| file | size | contents |
|---|---|---|
| `train.zip` | 210 MB | 500 photos of genuine letters, and their answers |
| `known_fakes.zip` | 6 MB | 15 photos of fake letters, and their answers |
| `test.zip` | 1.2 GB | 2,924 photos of genuine and fake letters, and their answers. You are not ranked on these |

```
santa-hackathon/
  train/images/                    500 photos of genuine letters
  train/train.jsonl                their answers
  train/train.csv                  the same answers as a spreadsheet
  known_fakes/images/              15 photos of fake letters
  known_fakes/known_fakes.jsonl    their answers
  known_fakes/known_fakes.csv      the same answers as a spreadsheet
  test/images/                     2,924 photos of genuine and fake letters
  test/test.jsonl                  their answers
  test/test.csv                    the same answers as a spreadsheet
  test_ids.txt                     the id of every test photo
```

Every photo is called `<id>_0.jpg`, for example `letter-00448b22a084_0.jpg`. The **id** is the file
name without `_0.jpg`.

## The answer files

`train/train.jsonl` has one letter per line, as a JSON object (shortened here):

```json
{"id": "letter-00448b22a084",
 "image": "letter-00448b22a084_0.jpg",
 "language": "en",
 "name": "Jodie",
 "transcription": "Dear Santa,\nI have been very good this yaer...",
 "wishes": [{"written": "scrapbook and glitter pens", "workshop": "arts_music"},
            {"written": "Nintendo Switch", "workshop": "electronics"}],
 "workshops": ["arts_music", "electronics"]}
```

| field | meaning |
|---|---|
| `id` | the photo's file name without `_0.jpg` |
| `image` | the photo's file name |
| `language` | the letter's language as a two-letter code: `en`, `da`, `ar`, ... |
| `name` | the name the letter is signed with |
| `transcription` | the text you can see on the page, line by line, **with the writer's own spelling** ("yaer" stays "yaer"). Crossed-out words are left out |
| `wishes` | each wish as it is written in the letter, and its workshop |
| `workshops` | the workshops of all the wishes together |
| `is_fake` | in `test.jsonl`: `1` for a fake letter, `0` for a genuine one. In `known_fakes.jsonl`: always `1`. Not in `train.jsonl`: those are all genuine |

`train/train.csv` has the same answers as columns: `id`, `image`, `language`, `name`, `workshops`
(separated by `;`), `wishes` (written as `wish=>workshop`, separated by `;`, the same way as in the
[[Submission Format]]) and `transcription`.

`test/test.jsonl` and `.csv` have the same fields for the test letters, plus `is_fake` (in the CSV,
the column after `language`). `known_fakes/known_fakes.jsonl` and `.csv` have them for the 15 fake
letters. A fake letter has no wishes or workshops.

## Good to know

- All 500 training letters are genuine. About 15% of the test letters are fake. The 150 letters
  you are ranked on may have a different share.
- Before you build anything, split all the letters with answers into build and dev letters (see
  [[Scoring Yourself]]).
- The photos vary a lot: paper, pens, handwriting, lighting, angle, stains and folds.
- Some letters were written down for a young child by a parent, and some older children write like
  adults. The handwriting alone doesn't tell you who wrote a letter.
- Children misspell. The answers keep their spelling, so a reading tool that "corrects" it loses
  points.
