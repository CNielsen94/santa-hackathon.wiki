[[images/mail_room.jpg|alt=Elves sorting letters in Santa's mail room]]

# The task

Each test photo shows one handwritten letter on a table, taken with a phone. For every photo your
pipeline must:

1. **Read the letter.** Letters come in 18 languages and many scripts: English, Danish, German,
   French, Spanish, Swedish, Dutch, Polish, Russian, Greek, Chinese, Japanese, Korean, Arabic,
   Hebrew, Hindi, Thai and Vietnamese. About half are in English. Expect messy handwriting, crossed-out
   words, misspellings, stains, folds, doodles and bad lighting.
2. **Find the name** the letter is signed with.
3. **Decide whether the letter is fake.** Not everything in Santa's mailbag comes from a child.
   See [[Fake Letters]].
4. **Send every wish to a workshop.** List each thing the writer asks for, as written, and pick
   the [[Workshops|workshops]] that makes it. A fake letter's wishes go nowhere.

## A pipeline, not a single model

You can build this any way you like, but most teams end up with stages like these:

| stage | input | output | ideas |
|---|---|---|---|
| reading (OCR) | photo | text | OCR engines, vision-language models, fine-tuning on the training photos |
| extraction | text | name, wish phrases | rules, language models |
| routing | wish phrase | workshop | classifiers, language models, embeddings |
| fake detection | text (and photo) | fake or genuine, with a score | anomaly detection, comparing with genuine letters |

Each stage gets its own score (see [[Scoring]]), so you can see where your pipeline loses points
and improve one part at a time.

## What you get

- **500 genuine letters** with every answer, to build and test with.
- **15 confirmed fakes**, to test your fake detection on.
- **2,924 test photos** without answers. Your ranking comes from these.

Details on the [[Data]] page.
