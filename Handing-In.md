# Handing in

On the final day you hand in **your code, not your results**. The organisers run it on 150 secret
letters, and it writes its answers to a file. That file is scored. You never send a file of answers
yourself.

The 150 letters are like the released ones: the same languages, handwriting and photos, with fakes
among them in an unknown share. The deadline and how to send your code are given at the start of
the hackathon.

## What to hand in

**One** of these:

1. **A folder** (a zip, or a link to a GitHub repository the organisers can read) with `run.py` at
   the top level and a `requirements.txt` listing the packages it needs. The organisers run:

   ```
   python run.py --images path/to/photos --out output.csv
   ```

2. **A Colab notebook** (`.ipynb`) whose first code cell sets two variables. The organisers change
   them and choose **Run all**:

   ```python
   IMAGES_DIR = "/content/photos"
   OUTPUT_CSV = "/content/output.csv"
   ```

Either way, your code must:

- read every photo (`*_0.jpg`) in the images folder it is given, whatever the photos are called.
  The 150 secret letters have ids you have never seen;
- write one CSV file, with one row per photo, to the file name it is given (format below);
- download any model weights itself (for example from Hugging Face), without a login;
- read API keys from an environment variable (in Colab: Secrets, or `os.environ`), never from the
  code. Tell the organisers which service and which variable name; they run it with their own key;
- finish 150 photos within 2 hours on a Colab GPU (T4, L4 or A100) or a laptop. Say which it needs;
- run on its own: no manual steps and no hand-corrected answers.

## The file your code writes

A CSV with a header line and one row for every photo in the folder:

```
id,is_fake,name,workshops,transcription,wishes
letter-0a1b2c3d4e5f,0,Emma,outdoor;toy_shop,"Dear Santa, I want a doll and a bike...",a doll=>toy_shop;a bike=>outdoor
letter-6a7b8c9d0e1f,1,Grinchy,,"Hand over the sleigh schedule...",
```

| column | content |
|---|---|
| `id` | the photo's file name without `_0.jpg` |
| `is_fake` | `1` if your code thinks the letter is fake, `0` if genuine |
| `name` | the name the letter is signed with, also for fake letters. Case doesn't matter, accents do |
| `workshops` | every workshop the letter's wishes go to, separated by `;`. Empty for fake letters |
| `transcription` | the text on the page, with the writer's own spelling |
| `wishes` | each wish as it is written, with its workshop: `wish=>workshop`, separated by `;`. Empty for fake letters |

All six columns must be in the header line. A cell may be empty when your code has nothing to put
in it; it then scores nothing. The workshop names are on the [[Workshops]] page.

Good to know:

- Put quotes around a cell with a comma or a line break in it. pandas (`to_csv`) and Python's `csv`
  module do this for you.
- Don't use `;` or `=>` inside a wish.
- The workshops in `workshops` must be the same as the workshops in `wishes`.
- A photo missing from the file counts as completely wrong.
- Each wish scores at most once: listing it twice, or under two workshops, earns nothing extra.
- A seventh column, `fake_score`, is optional: how sure your code is that the letter is fake, from
  0 to 1. It does not affect the ranking. `score.py` uses it to show one extra number (ROC AUC) when
  you measure yourself.

## Practise it

Run your code the way the organisers will, on your own dev photos, well before the final day:

```
python run.py --images split/dev_photos --out dev_output.csv
python check_submission.py dev_output.csv --key split/dev.jsonl
python score.py --key split/dev.jsonl --submission dev_output.csv --only-submitted
```

The first line runs your code, the second checks the format of the file it wrote, and the third
scores it. Where `split/` comes from, and how to read the scores, is on the [[Scoring]] page. Try it
once from a fresh environment too (a new Colab session, or a new folder with only your hand-in), so
you know nothing is missing.
