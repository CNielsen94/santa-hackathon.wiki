[[images/banner.jpg|alt=Santa's post office at night, letters swirling into the sky]]

# Letters to Santa

Santa's mail room is drowning. Thousands of handwritten letters have arrived from all over the
world, in 18 languages, and every one has been photographed. Your job this week is to build the
pipeline that saves Christmas: read each letter, find out who wrote it, catch the fakes, and send
every wish to the workshop that makes it.

## Start here

| page | what you'll find |
|---|---|
| [[The Task]] | what your pipeline has to do, step by step |
| [[Data]] | the downloads, what's in them, and the answer format |
| [[Workshops]] | the nine workshops wishes are sent to |
| [[Fake Letters]] | why not all mail is genuine, and the 15 fakes the elves caught |
| [[Submission Format]] | the file you hand in |
| [[Scoring]] | how pipelines are ranked: stage scores and the Christmas score |
| [[Scoring Yourself]] | measuring your own pipeline during the week |
| [[FAQ]] | the questions everybody asks |

## In one minute

1. Download `train.zip`, `known_fakes.zip` and `test.zip` from the repository's **Releases** page.
2. Build a pipeline that turns a photo into a name, a fake/genuine decision and a list of wishes
   with workshops.
3. Measure it on training letters you set aside, with `score.py` ([[Scoring Yourself]]).
4. Run it on the 2,924 test photos, check the file with `check_submission.py`, and hand it in.

The highest **Christmas score** wins. Ho ho ho.
