[[images/saboteur.jpg|alt=A green, furry figure slipping a forged letter into Santa's mailbox]]

# Fake letters

Not every letter in Santa's mail was written by a child. Some of the letters your pipeline will see are fake, and a fake
letter must not reach the workshops.

To mark a letter as fake, your code writes `1` in the `is_fake` column of its output (see [[Handing In]]).

## What the elves have

The elves have checked 3,438 letters by hand and marked each one genuine or fake (`is_fake` in the
answer files, see [[Data]]). About 14% of them are fake.

So you have a few hundred labelled fakes and a few thousand labelled genuine letters. The final
letters may have a different share of fakes.

## One way to approach it

1. **Split first.** Keep a dev split aside, with fakes in it (see [[Scoring]]).
2. **Learn what tells fakes apart.** What do children write about, how long are their letters, what
   do they ask for, how do they spell, how do they sign? Then train a classifier on your build letters
   that gives every letter a score for how likely it is to be fake.
3. **Choose a cut-off**, and check it on your dev letters: how many fakes do you catch, and how many
   genuine letters do you mark as fake by mistake?

## The trade-off

The [[Christmas score|Scoring]] punishes mistakes in both directions:

- a **genuine letter marked as fake** costs 1 point for each of its wishes: a child gets nothing;
- a **fake letter that is not marked as fake** costs 2 points.

Mark everything as fake and every child loses their presents; mark nothing and every fake gets
through.

## Read them

Read a few dozen fakes before you build anything. They are not all alike. And handwriting alone won't tell you which letters
are fake: some genuine letters were written down by a parent, and some fakes are written in a
child-like hand.
