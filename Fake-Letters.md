[[images/saboteur.jpg|alt=A green, furry figure slipping a forged letter into Santa's mailbox]]

# Fake letters

Not every letter in Santa's mail was written by a child. Some of the letters your pipeline will see are fake, and a fake
letter must not reach the workshops.

To mark a letter as fake, set `is_fake` to `1` in the CSV your code writes (see [[Submission Format]]).

## What the elves have

- **500 letters they checked by hand and know to be genuine** (`train/`).
- **2,924 test letters**, each marked genuine or fake (`test/`). About 15% of them are fake.
- **15 more fake letters they caught** (`known_fakes/`). These 15 are *not* in the test photos.

So you have a few hundred labelled fakes and a few thousand labelled genuine letters. The final
letters may have a different share of fakes.

## One way to approach it

1. **Split first.** Keep a dev split aside, with fakes in it (see [[Scoring Yourself]]).
2. **Learn what tells fakes apart.** What do children write about, how long are their letters, what
   do they ask for, how do they spell, how do they sign? Then train a classifier on your build letters
   that gives every letter a score for how likely it is to be fake.
3. **Choose a cut-off**, and check it on your dev letters: how many fakes do you catch, and how many
   genuine letters do you mark as fake by mistake?

## The trade-off

The [[Scoring|Christmas score]] punishes mistakes in both directions:

- a **genuine letter marked as fake** loses all its wishes: a child gets nothing;
- a **fake letter that is not marked as fake** costs 2 points.

Mark everything as fake and every child loses their presents; mark nothing and every fake gets
through. If you also give a `fake_score` from 0 (surely genuine) to 1 (surely fake), you get an
extra score (ROC AUC) that doesn't depend on the cut-off you choose.

## Read them

Read a few dozen fakes before you build anything. They are not all alike. And handwriting alone won't tell you which letters
are fake: some genuine letters were written down by a parent, and some fakes are written in a
child-like hand.
