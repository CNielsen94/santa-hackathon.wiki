[[images/mail_room.jpg|alt=Elves sorting letters in Santa's mail room]]

# The task

Each photo shows one handwritten letter on a table, taken with a phone. For every photo your
pipeline must:

1. **Read the letter.** Letters come in 18 languages: English, Danish, German, French, Spanish,
   Swedish, Dutch, Polish, Russian, Greek, Chinese, Japanese, Korean, Arabic, Hebrew, Hindi, Thai and
   Vietnamese. About half are in English. Expect messy handwriting, crossed-out words, misspellings,
   stains, folds, doodles and bad lighting.
2. **Find the name** the letter is signed with.
3. **Decide whether the letter is fake.** Not every letter in Santa's mail comes from a child. See
   [[Fake Letters]].
4. **Send every wish to a workshop.** List each thing the writer asks for, as it is written, and
   choose the [[Workshops|workshop]] that makes it. A fake letter gets no wishes and no workshops.

## A pipeline in parts

You can build this any way you like, but most teams end up with parts like these:

| part | from | to | ideas |
|---|---|---|---|
| reading | photo | text | OCR (optical character recognition) tools, vision-language models, fine-tuning a model on the training photos |
| extraction | text | name and wishes | rules, language models |
| routing | wish | workshop | classifiers, language models, text similarity |
| fake detection | text (and photo) | fake or genuine, with a score from 0 to 1 | comparing each letter with genuine letters and flagging the ones that look different |

Each part gets its own score (see [[Scoring]]), so you can see where your pipeline loses points and
improve one part at a time.

## What you get

- **500 genuine letters** with their answers, to build and test with.
- **15 fake letters** the elves caught, to test your fake detection with.
- **2,924 test photos** without answers, to build and test with. You are not ranked on these.

On the final day the organisers run your code on 150 new letters nobody has seen ([[Submission Format]]).

Details on the [[Data]] page.
