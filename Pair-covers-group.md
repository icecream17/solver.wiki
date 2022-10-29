# Pair covers group

**Pair covers group** is a generalization of **W-Wing**.

There are two different eliminations possible, but I combine them in my solver since it's easy,
it makes the strategies go by faster for people who just want to see the fireworks, and it fixes a
[`sonar-js/no-collapsible-if`](https://github.com/SonarSource/eslint-plugin-sonarjs/blob/master/docs/rules/no-collapsible-if.md)
lint.

## Elimination A

Consider two cells and a group such that:

- These two cells only have candidates **A** and **B**
- The two cells see ALL cells in the group that have **A**
- The two cells are not in the group

Then, **B** can be eliminated from all cells that see those two cells
(if that cell is not in the group, nor one of the two cells).

### Examples

(Pictures are as if only this type of elimination was detected)

![Almost canonical two string kite](https://user-images.githubusercontent.com/58114641/198769531-2dd1367e-b607-4bdd-8215-750cd886742e.png)

For example, here the group is box 1, and the two cells are R4C1 and R1C4

As my solver currently highlights, all the orange cells don't have 5.

Therefore, if both of the two cells were 5, then box 1 wouldn't have a 5.

So therefore R4C4 can't be a 6.

And by symmetry, R4C4 can't be a 5 either.

And by symmetry, R1C1 can't have 5 or 6 either!!!

This also shows that Pair covers group is also a generalized version of grouped two string kite.

![image](https://user-images.githubusercontent.com/58114641/198835259-1206899c-7e3f-4d68-8bf2-75337d576896.png)

There's definitely a name for this too. As you can see, the group is row 1 (or box 1),
and the "pair" sees all cells containing 4 or 5. It thus "covers" row 1.

So they can't both be the same number. As before my solver only detects this one number at a time.

## Elimination B

Again, a pair covers a group. Call the cells of the pair X and Y and the group G

Now, the group has cells seen by X ("GX"), and cells seen by Y ("GY").

If a cell in the group is not covered by X (a GX) then it must be covered by Y (a GY)

Let "Z" be another cell that sees X and all GX (and is not X or Y or in G)

Then A and B can be eliminated from Z.

**Note that this case only applies when both A and B are covered in the group.**

---

Say Z was A or B. Then X and Z form a pair that forces GY to contain both A and B,
which eliminates all cells from Y, a contradiction.

### Examples

These images have both types of eliminations

![image](https://user-images.githubusercontent.com/58114641/198836163-25426ffd-4594-49fb-b468-e691b8f218cc.png)

![image](https://user-images.githubusercontent.com/58114641/198836118-4ef0f2a6-e396-4406-9702-1fb625a5d34b.png)

This last one has only Type B Eliminations

![image](https://user-images.githubusercontent.com/58114641/198836060-e8b5e1c5-8d66-4461-941f-fbbe6fe201e8.png)

### Extra cells highlighted

Sometimes extra cells are highlighted when they don't need to be.
![image](https://user-images.githubusercontent.com/58114641/198841137-d49be2b3-8a0b-44c6-931b-68701dd97830.png)

For example, here my solver detects this pattern in both row 7 and box 7.

So both of the 3s become highlighted even though they don't need to be.