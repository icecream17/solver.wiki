# Pair covers group

**Pair covers group** is a generalization of **W-Wing**.

Consider two cells and a group such that:

- These two cells only have candidates **A** and **B**
- The two cells see ALL cells in the group that have **A**
- The two cells are not in the group

Then, **B** can be eliminated from all cells that see those two cells
(if that cell is not in the group, nor one of the two cells).

## Examples

![Almost canonical two string kite](https://user-images.githubusercontent.com/58114641/198769531-2dd1367e-b607-4bdd-8215-750cd886742e.png)

For example, here the group is box 1, and the two cells are R4C1 and R1C4

As my solver currently highlights, all the orange cells don't have 5.

Therefore, if both of the two cells were 5, then box 1 wouldn't have a 5.

So therefore R4C4 can't be a 6.

This shows that Pair covers group is also a generalized version of grouped two string kite.

(And of course, the same strategy works to eliminate 5 as well as 6, but my solver doesn't detect that in one go yet.)

![Image](https://user-images.githubusercontent.com/58114641/198771976-b88b3c51-097b-49e4-9fd3-1aabd83d47ee.png)

There's definitely a name for this too. As you can see, the group is row 1 (or box 1),
and the "pair" sees all cells containing 4 or 5. It thus "covers" row 1.

So they can't both be the same number. As before my solver only detects this one number at a time.

The inspiration for an admittedly accidental implementation was http://sudopedia.enjoysudoku.com/W-Wing.html

I was trying to implement the bottom example. This strategy fails for that original purpose because e.g.
for this example, 5 and 6 are not eliminated in R2C5.
Really that "double W-Wing" is oddly similar to a grouped skyscraper.