[[images/banner.jpg|alt=Santa's post office at night, letters swirling into the sky]]

# Letters to Santa

Santa's mail room is drowning. Thousands of handwritten letters have arrived from all over the
world, in 18 languages, and every one has been photographed. Your job is to build the pipeline that
saves Christmas: read each letter, find out who signed it, catch the fake letters, and send every
wish to the workshop that makes it.

## Pages

| page | what you'll find |
|---|---|
| [[Getting Started]] | the first hour: download, open the data, look at a photo, write a CSV |
| [[The Task]] | what your pipeline has to do, step by step |
| [[Data]] | the downloads, the folders and the answer files |
| [[Workshops]] | the nine workshops wishes go to |
| [[Fake Letters]] | why not all mail is genuine, and the 15 fakes the elves caught |
| [[Submission Format]] | what you hand in: your code, and the CSV it writes |
| [[Scoring]] | how teams are ranked: one score per part, and the Christmas score |
| [[Scoring Yourself]] | measuring your own pipeline during the hackathon |
| [[FAQ]] | common questions |

## The short version

1. Download `train.zip`, `known_fakes.zip` and `test.zip` from the
   [release page](https://github.com/CNielsen94/santa-hackathon/releases/tag/v1.0).
2. Build a pipeline that turns a photo into a name, a fake/genuine decision and a list of wishes
   with their workshops.
3. Measure it on training letters you set aside, with `score.py` ([[Scoring Yourself]]).
4. On the final day, hand in your code. The organisers run it on 150 new letters nobody has seen
   ([[Submission Format]]).

The highest **Christmas score** on those 150 letters wins. Anything goes: any language, library, model, service or AI
assistant.
