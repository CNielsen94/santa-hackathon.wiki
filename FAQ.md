# FAQ

**Can we use any tools, models or services?**
Yes, anything you can run or call: OCR engines, open models from Hugging Face, hosted APIs,
classical machine learning, rules, or a mix. Mind the cost and rate limits of hosted services:
2,924 photos is a lot of calls.

**Do we need a GPU?**
It helps for running or fine-tuning open models. Google Colab's free tier gives you one for a few
hours at a time.

**The letters are in 18 languages. Do we have to handle them all?**
Every test letter counts the same, whatever its language. About half are in English, so an
English-only pipeline can still score points, but it leaves a lot on the table.

**Should we fix the children's spelling?**
No. The transcription is scored against what is written on the page, misspellings included.

**What counts as the name?**
The name the letter is signed with, as written.

**What if a wish fits two workshops?**
Pick the one that makes the thing itself. The [[Workshops]] page has examples and tips.

**How many test letters are fake?**
Nobody knows. That's part of the challenge: see [[Fake Letters]].

**Can we train on the known fakes?**
You can, but then they no longer tell you how well your detector works. See [[Scoring Yourself]].

**Is everything in the photos relevant?**
Look closely at everything. The elves have been known to leave things lying around.
