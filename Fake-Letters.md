[[images/saboteur.jpg|alt=A green, furry figure slipping a forged letter into Santa's mailbox]]

# Fake letters

Not every letter in Santa's mailbag was written by a child. Some test letters are fakes, and a
fake letter must not reach the workshops. Nobody knows how many fakes there are.

## What the elves have

- **500 letters checked by hand and known to be genuine** (`train/`).
- **15 fakes they caught** (`known_fakes/`): the photos, the text on the page and the signed name.
  The 15 are *not* in the test set.

15 examples are too few to train a classifier on, but they are enough to test one. This is how
fraud detection usually works: lots of normal cases, a handful of confirmed frauds, and a lot of
unknowns.

## A way to think about it

1. **Learn what genuine looks like.** What do real children write about, how long are their
   letters, what do they ask for, how do they spell, how do they sign?
2. **Score how unusual each letter is**, compared with the genuine ones.
3. **Pick a threshold**, then check it on letters you didn't tune on: how many of the known fakes do
   you catch, and how many genuine letters do you flag by mistake?

## The trade-off

The [[Scoring|Christmas score]] punishes mistakes in both directions:

- a **genuine letter flagged as fake** costs every one of its wishes: a child gets nothing;
- a **fake that slips through** costs 2 points: the saboteurs get their way.

Flag everything and you lose every present; flag nothing and the fakes win. A `fake_score`
between 0 and 1 in your submission also gets you a ranking score (ROC AUC) that doesn't depend on
the threshold you choose.

## Look closely

Read the 15 known fakes. Not all fakes are the same. And handwriting alone won't tell you: some
real letters were written down by a parent, and some fakers write like children.
