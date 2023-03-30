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

(Examples are as if only Elimination A is detected)

#### Example 1

![Almost canonical two string kite](https://user-images.githubusercontent.com/58114641/198769531-2dd1367e-b607-4bdd-8215-750cd886742e.png)

For example, here the group is box 1, and the two cells are R4C1 and R1C4

As my solver currently highlights, all the orange cells don't have 5.

Therefore, if both of the two cells were 5, then box 1 wouldn't have a 5.

So therefore R4C4 can't be a 6.

This picture is outdated; by symmetry, R4C4 can't be a 5 either.

And by symmetry, R1C1 can't have 5 or 6 either!!!

This example also shows that Pair covers group is a generalized version of grouped two string kite.

#### Example 2

![image](https://user-images.githubusercontent.com/58114641/198835259-1206899c-7e3f-4d68-8bf2-75337d576896.png)

Elimination B actually eliminates all these candidates and more.

The two cells are like a "pair" in that they can't both be the same number.

In the subtle case below, sometimes only one candidate (5) can be eliminated, instead of both (4 and 5).

More on that later.

## Elimination B

There is one more condition:

> - These two cells only have candidates **A** and **B**
> - The two cells see ALL cells in the group that have **A**
> - _The two cells see ALL cells in the group that have **B**_
> - The two cells are not in the group

Call the two cells X and Y.

The group has cells seen by X ("GX") and cells seen by Y ("GY").

Within GX and GY, there are cells that have A ("GXA") and cells that have B ("GXB").

Now, let "Z" be another cell not in the group that sees X.

- Z sees all of GXA
    - If Z = A, then GXA does not have A; GY has A. (Condition 2)
    - If Z = A, then X would be B; GY would have B. (Condition 3)
    - This eliminates all cells from Y, a contradiction

So when Z sees all of GXA, A can be removed from Z.

And when Z sees all of GXB, B can be removed from Z.

### Elimination C:

The extra condition is replaced with **X sees Y**.

**X sees Y** and Z, Z sees GXA.

Z = A -> X = B -> Y = A, but also GY = A (Condition 2), contradiction.

No examples yet.

### Examples

(The next two images have both types of eliminations.)

![image](https://user-images.githubusercontent.com/58114641/198836163-25426ffd-4594-49fb-b468-e691b8f218cc.png)

This example is special because only 4 is eliminated.

![image](https://user-images.githubusercontent.com/58114641/198836118-4ef0f2a6-e396-4406-9702-1fb625a5d34b.png)

And this is because the two cells CAN be the same number. They can both be 4. But they *can't* both be 5.

This third example just shows that the concept of "group" applies to rows and columns as well.

![image](https://user-images.githubusercontent.com/58114641/198836060-e8b5e1c5-8d66-4461-941f-fbbe6fe201e8.png)

### Extra cells highlighted

Sometimes extra cells are highlighted when they don't need to be.
![image](https://user-images.githubusercontent.com/58114641/198841137-d49be2b3-8a0b-44c6-931b-68701dd97830.png)

For example, here my solver detects this pattern in both row 7 and box 7.

Now, the 3s don't have to be highlighted, but my solver currently counts all cells in G that
don't have either A or B.