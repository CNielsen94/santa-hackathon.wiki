# Data

Download `letters.zip` (1.5 GB) from the
[release page](https://github.com/CNielsen94/santa-hackathon/releases/tag/v1.1) and unzip it into
a folder called `letters` inside the repository's folder ([[Getting Started]] shows how):

```
santa-hackathon/
  letters/images/          3,439 photos of letters, genuine and fake
  letters/letters.jsonl    their answers
  letters/letters.csv      the same answers as a spreadsheet
```

All of it is yours to build with. You are ranked on 150 other letters that only the organisers have.

Every photo is called `<id>_0.jpg`, for example `letter-00448b22a084_0.jpg`. The **id** is the file
name without `_0.jpg`.

## The answer files

`letters/letters.jsonl` has one letter per line, as a JSON object (shortened here):

```json
{"id": "letter-00448b22a084",
 "image": "letter-00448b22a084_0.jpg",
 "language": "en",
 "is_fake": 0,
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
| `is_fake` | `1` for a fake letter, `0` for a genuine one |
| `name` | the name the letter is signed with |
| `transcription` | the text you can see on the page, line by line, **with the writer's own spelling** ("yaer" stays "yaer"). Crossed-out words are left out |
| `wishes` | each wish as it is written in the letter, and its workshop. Empty for a fake letter |
| `workshops` | the workshops of all the wishes together |

`letters/letters.csv` has the same answers as columns: `id`, `image`, `language`, `is_fake`, `name`,
`workshops` (separated by `;`), `wishes` (written as `wish=>workshop`, separated by `;`, the same way
your code writes them, see [[Handing In]]) and `transcription`.

## Good to know

- About 14% of the letters are fake. The 150 letters you are ranked on may have a different share.
- Before you build anything, set some letters aside to measure on (see [[Scoring]]).
- The photos vary a lot: paper, pens, handwriting, lighting, angle, stains and folds.
- Some letters were written down for a young child by a parent, and some older children write like
  adults. The handwriting alone doesn't tell you who wrote a letter.
- Children misspell. The answers keep their spelling, so a reading tool that "corrects" it loses
  points.
