# 2-cell correspondence

## Elimination 1

Consider the following sudoku

![image](https://github.com/icecream17/solver/assets/58114641/f817652b-e62c-44d0-9af9-799456047889)

Whatever Row 4 Column 1 is, it will eliminate that candidate from all of Box 1 except for Row 2 Column 3.

Therefore, R2C3 is the same as R4C1, so you can eliminate 3, 4, 8 from R2C3

## Elimination 2

Box 1 forms a _pair_ with R4C1.

Observe: R4C1 = R2C3 =/= Rest of box 1

So 1 and 2 can be eliminated from R5C1, R6C1, R7C1, R8C1, and R9C1 !!!!!!!!!!