[[images/saboteur.jpg|alt=A green, furry figure slipping a forged letter into Santa's mailbox]]

# Fake letters

Not every letter in Santa's mail was written by a child. Some of the letters your pipeline will see are fake, and a fake
letter must not reach the workshops. Nobody knows how many fakes there are.

To mark a letter as fake, set `is_fake` to `1` in the CSV your code writes (see [[Submission Format]]).

## What the elves have

- **500 letters they checked by hand and know to be genuine** (`train/`).
- **15 fake letters they caught** (`known_fakes/`): the photos, the text on the page and the name each
  one is signed with. These 15 are *not* in the test photos.

15 examples are too few to train a model on, but enough to check how well your detector works. This
is how fraud detection often works: many normal cases, a few confirmed frauds, and lots of unknown
cases.

## One way to approach it

1. **Learn what genuine letters look like.** What do children write about, how long are their
   letters, what do they ask for, how do they spell, how do they sign?
2. **Give every letter a score for how different it looks** from the genuine ones.
3. **Choose a cut-off**, and check it on letters you didn't tune on: how many of the known fakes do
   you catch, and how many genuine letters do you mark as fake by mistake?

## The trade-off

The [[Scoring|Christmas score]] punishes mistakes in both directions:

- a **genuine letter marked as fake** loses all its wishes: a child gets nothing;
- a **fake letter that is not marked as fake** costs 2 points.

Mark everything as fake and every child loses their presents; mark nothing and every fake gets
through. If you also give a `fake_score` from 0 (surely genuine) to 1 (surely fake), you get an
extra score (ROC AUC) that doesn't depend on the cut-off you choose.

## Read them

Read all 15 known fakes. They are not all alike. And handwriting alone won't tell you which letters
are fake: some genuine letters were written down by a parent, and some fakes are written in a
child-like hand.
