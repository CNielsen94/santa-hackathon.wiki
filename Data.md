# Data

Download the three files from the repository's **Releases** page and unzip each into a folder of
the same name next to the repository files:

| file | size | contents |
|---|---|---|
| `train.zip` | about 210 MB | 500 photos of genuine letters, with every answer |
| `known_fakes.zip` | about 6 MB | 15 photos of confirmed fakes, with their text and signed name |
| `test.zip` | about 1.2 GB | 2,924 photos without answers. Your score comes from these |

```
santa-hackathon/
  train/images/                    500 photos
  train/train.jsonl                answers, one letter per line
  train/train.csv                  the same answers as a spreadsheet
  known_fakes/images/              15 photos
  known_fakes/known_fakes.jsonl    their text and signed name
  test/images/                     2,924 photos
  test_ids.txt                     every test letter's id
```

Every photo is called `<id>_0.jpg`, for example `letter-00448b22a084_0.jpg`. The id is the file name
without `_0.jpg`.

## The answer format

`train.jsonl` has one letter per line, as a JSON object (shortened here):

```json
{"id": "letter-00448b22a084",
 "image": "letter-00448b22a084_0.jpg",
 "language": "en",
 "name": "Maya",
 "transcription": "Dear Santa,\nI have been very good this yaer...",
 "wishes": [{"written": "scrapbook and glitter pens", "workshop": "arts_music"},
            {"written": "a scooter", "workshop": "outdoor"}],
 "workshops": ["arts_music", "outdoor"]}
```

| field | meaning |
|---|---|
| `id` | the photo's file name without `_0.jpg` |
| `language` | the letter's language (ISO code: `en`, `da`, `ar`, ...) |
| `name` | the name the letter is signed with |
| `transcription` | the text visible on the page, line by line, **with the writer's own spelling** ("yaer" stays "yaer"). Crossed-out words are left out |
| `wishes` | each wish as it is written in the letter, and its workshop |
| `workshops` | the workshops of all the wishes together |

`train.csv` has the same answers as columns, with the workshops separated by `;`.

`known_fakes.jsonl` uses the same format, with `"is_fake": 1` and no wishes.

## Things to know

- Every letter in `train/` is genuine. Some test letters are not, and nobody knows how many.
- The photos vary a lot: paper, pens, handwriting, lighting, angle, stains and folds.
- Some letters are written for a young child by a parent; some older children write like adults.
  Handwriting alone does not tell you who wrote a letter.
- Children misspell. The answers keep their spelling, so a reader that "corrects" it loses points.
