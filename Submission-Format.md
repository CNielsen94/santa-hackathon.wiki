# Submission format

Hand in **one CSV file** with a row for every test letter (2,924 rows plus the header):

```
id,is_fake,name,workshops,transcription,wishes,fake_score
letter-0a1b2c3d4e5f,0,Emma,toy_shop;outdoor,"Dear Santa, I want a doll and a bike...",a doll=>toy_shop;a bike=>outdoor,0.04
letter-6a7b8c9d0e1f,1,,,"Hand over the sleigh schedule...",,0.97
```

| column | required | content |
|---|---|---|
| `id` | yes | the photo's file name without `_0.jpg` (see `test_ids.txt`) |
| `is_fake` | yes | `1` for a fake letter, `0` for a genuine one |
| `name` | yes | the name as signed. Case doesn't matter, accents do |
| `workshops` | yes | every workshop the letter's wishes go to, separated by `;`. Empty for fakes |
| `transcription` | yes | the text you read on the page, with the writer's own spelling |
| `wishes` | yes | each wish as written, with its workshop: `wish=>workshop`, separated by `;`. Empty for fakes |
| `fake_score` | no | how likely you think the letter is fake, from 0 to 1 |

## Rules of thumb

- Put quotes around a field that contains a comma or a line break. Python's `csv` module, pandas
  `to_csv` and spreadsheet programs do this for you.
- Don't use `;` or `=>` inside a wish phrase.
- The `workshops` column must match the workshops in `wishes`.
- A letter missing from the file counts as completely wrong.
- Listing a wish more than once, or under several workshops, earns nothing extra.

## Check before you hand in

```
python check_submission.py my_team.csv
```

It prints `OK: ready to submit`, or every problem with its line number. It only checks the format:
it knows nothing about the answers.
