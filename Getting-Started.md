# Getting started

Everything on this page takes about an hour. After it, you can open the data, look at the letters
and write a CSV in the right format.

## 1. Get the repository and the data

1. Download this repository: the green **Code** button, then **Download ZIP**, or with git:
   `git clone https://github.com/CNielsen94/santa-hackathon.git`.
2. Download `train.zip`, `known_fakes.zip` and `test.zip` from the
   [release page](https://github.com/CNielsen94/santa-hackathon/releases/tag/v1.0). `test.zip` is
   1.2 GB, so start it early.
3. Unzip each file into a folder with the same name inside the repository's folder: `train/`,
   `known_fakes/`, `test/`. On a Mac, double-clicking the zip does this. On Windows, right-click the
   zip, choose **Extract All** and keep the suggested folder name.

The folders should look like the tree on the [[Data]] page.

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

train = pd.read_json("train/train.jsonl", lines=True)
test = pd.read_json("test/test.jsonl", lines=True)
fakes = pd.read_json("known_fakes/known_fakes.jsonl", lines=True)

print(len(train), "training letters,", len(test), "test letters,", len(fakes), "known fakes")
print(test["is_fake"].value_counts())
print(train.loc[0, "transcription"])
print(train.loc[0, "wishes"])
print(train["language"].value_counts())
```

The same answers are in `train/train.csv`, `test/test.csv` and `known_fakes/known_fakes.csv` if you
prefer a spreadsheet.

## 4. Look at a photo

```python
from PIL import Image

Image.open("train/images/" + train.loc[0, "image"]).show()
```

Compare the photo with its `transcription`. Look at a few letters in different languages, and at
some fakes.

## 5. Write a file in the right format

A first pipeline does not need to be good. Make a CSV with empty predictions for the test photos, to
see the format and the scripts working:

```python
import pandas as pd

ids = open("test_ids.txt").read().split()
empty = pd.DataFrame({"id": ids, "is_fake": 0, "name": "", "workshops": "",
                      "transcription": "", "wishes": "", "fake_score": ""})
empty.to_csv("my_team.csv", index=False, encoding="utf-8")
```

```
python check_submission.py my_team.csv
```

It should print `OK: ready to submit`. The columns are explained on [[Submission Format]]. That page
also says how you hand in your code on the final day: the CSV is what your code writes, not what you
send.

## 6. Plan your pipeline

Most teams build it in parts: reading (turning the photo into text), finding the name and the wishes,
choosing a workshop for each wish, and deciding which letters are fake. See [[The Task]], then set
some training letters aside to measure each part as you go ([[Scoring Yourself]]).

Running a pipeline over all 2,924 photos can take hours. Save results as you go (for example one line
per photo to a file), so a crash or a disconnected session doesn't cost you everything.
