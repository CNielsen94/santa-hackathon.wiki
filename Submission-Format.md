# Hand-in: your code

On the final day you hand in the **code** of your pipeline. The organisers run it on 150 new letters
and score the CSV it writes. The format of that CSV is below, and the hand-in itself is described
under [Hand-in](#hand-in) further down.

## The CSV your code writes

Your code writes **one CSV file** with a row for every photo in the folder it is given (for the
2,924 released test photos that is 2,924 rows plus the header line):

```
id,is_fake,name,workshops,transcription,wishes,fake_score
letter-0a1b2c3d4e5f,0,Emma,outdoor;toy_shop,"Dear Santa, I want a doll and a bike...",a doll=>toy_shop;a bike=>outdoor,0.04
letter-6a7b8c9d0e1f,1,Grinchy,,"Hand over the sleigh schedule...",,0.97
```

All seven columns must be in the header line. Only `fake_score` may be left out completely. A cell
may be empty when you have nothing to put in it; it then simply scores nothing.

| column | content |
|---|---|
| `id` | the photo's file name without `_0.jpg` (the ids of the released test photos are in `test_ids.txt`; the 150 new letters have new ids) |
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
- Your code gets the file name from the organisers (`--out` or `OUTPUT_CSV`, see below).

## Check the CSV

```
python check_submission.py my_team.csv
```

(On Mac and Linux, write `python3` instead of `python`.) Without `--key` it checks that the file has
a row for all 2,924 test photos. That is a good way to check that your pipeline runs on the full set
and writes a valid file, but it is no longer what you hand in. For dev photos, tell it which answer
files to expect:

```
python check_submission.py my_dev_predictions.csv --key train/dev.jsonl known_fakes/known_fakes.jsonl
```

It prints `OK: ready to submit`, or the first 50 problems with their line numbers. It only checks the
format: it knows nothing about the answers.

## Hand-in

On the final day, hand in the code of your pipeline. The organisers run it on 150 new letters nobody
has seen; they are not in the release. The Christmas score on those 150 letters decides the ranking,
and the results are revealed at the end. The deadline and how to send your code are given at the
start of the hackathon.

The 150 letters are like the released ones: the same languages, handwriting and photos. They also
contain fakes, in an unknown share.

Hand in **one** of:

1. **A folder** (a zip, or a link to a GitHub repository the organisers can read) with `run.py` at
   the top level, run as:

   ```
   python run.py --images path/to/photos --out predictions.csv
   ```

   and a `requirements.txt` listing the packages it needs.

2. **A Colab notebook** (`.ipynb`) whose first code cell sets two variables:

   ```python
   IMAGES_DIR = "/content/photos"
   OUTPUT_CSV = "/content/predictions.csv"
   ```

   The organisers set them and choose Run all.

Either way, your code must:

- read every photo (`*_0.jpg`) in the images folder and write one row per photo to the CSV, in the
  format above (the id is the file name without `_0.jpg`);
- not depend on `test_ids.txt` or any list of ids: the 150 photos have new ids;
- download any model weights itself (for example from Hugging Face) or include a link to them;
- read API keys from an environment variable (in Colab: Secrets, or `os.environ`) and never have a
  key written in the code. Tell the organisers which service and which variable name. The
  organisers run it with their own key;
- finish 150 photos within 2 hours on a Colab GPU (T4, L4 or A100) or a laptop. Say which one it
  needs;
- run on its own: no manual steps and no hand-corrected answers.

Anything goes otherwise: any language, library, model, service or AI assistant, as long as the code
runs as above.

### Practise the hand-in

Run your entry point on a folder of your dev photos (or the 15 known fakes), check the CSV with
`check_submission.py --key ...` and score it with `score.py --only-submitted` (see
[[Scoring Yourself]]). That is exactly what the organisers do with the secret letters.
