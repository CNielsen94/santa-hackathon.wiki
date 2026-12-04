# Getting started

Everything on this page takes about an hour. After it, you can open the data, look at the letters
and you are ready to measure your pipeline.

## 1. Get the repository and the data

1. Download this repository: the green **Code** button, then **Download ZIP**, or with git:
   `git clone https://github.com/CNielsen94/santa-hackathon.git`.
2. Download `letters.zip` from the
   [release page](https://github.com/CNielsen94/santa-hackathon/releases/tag/v1.1). It is 1.5 GB, so
   start it early.
3. Unzip it into a folder called `letters` inside the repository's folder. On a Mac, double-clicking
   the zip does this. On Windows, right-click the zip, choose **Extract All** and keep the suggested
   folder name.

The folder should look like the tree on the [[Data]] page.

## 2. Python

You need Python 3.9 or newer. In the commands on these pages, write `python3` instead of `python` on
Mac and Linux; on Windows, `python` or `py` both work. The organisers' scripts need no extra
packages. For your own pipeline you will probably want `pandas` and `pillow`:

```
pip install pandas pillow
```

Google Colab is a free alternative with Python ready to use, and a GPU for a few hours at a time.

## 3. Open the answers

The answer files end in `.jsonl` ("JSON lines"): one JSON object per line, one line per letter.

```python
import pandas as pd

letters = pd.read_json("letters/letters.jsonl", lines=True)

print(len(letters), "letters")
print(letters["is_fake"].value_counts())
print(letters.loc[0, "transcription"])
print(letters.loc[0, "wishes"])
print(letters["language"].value_counts())
```

The same answers are in `letters/letters.csv` if you prefer a spreadsheet.

## 4. Look at a photo

```python
from PIL import Image

Image.open("letters/images/" + letters.loc[0, "image"]).show()
```

Compare the photo with its `transcription`. Look at a few letters in different languages, and at
some fakes.

## 5. Set some letters aside

Before you build anything, put 300 letters aside to measure your pipeline on later:

```
python split_train.py --dev 300
```

This makes a `split` folder with the letters to build with (`build.jsonl`), the letters to measure
on (`dev.jsonl`) and the photos of those 300 (`dev_photos/`). [[Scoring]] explains how to use them.

## 6. Plan your pipeline

Most teams build it in parts: reading (turning the photo into text), finding the name and the wishes,
choosing a workshop for each wish, and deciding which letters are fake. See [[The Task]].

If you want something that already works to start from, open
[`baseline.ipynb`](https://github.com/CNielsen94/santa-hackathon/blob/main/baseline.ipynb) in Colab:
a small pipeline by the organisers that scores 63.2 on the secret letters.

What you hand in at the end is the code itself, so build it as something that can be run on a
folder of photos it has never seen. [[Handing In]] says what that means.

Running a pipeline over many photos can take hours. Save results as you go (for example one line
per photo to a file), so a crash or a disconnected session doesn't cost you everything.
