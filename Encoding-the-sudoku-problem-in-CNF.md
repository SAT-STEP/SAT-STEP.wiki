# Overview
When using a SAT-solver like [CaDiCal,](https://github.com/SAT-STEP/SAT-STEP/wiki/Technical-documentation#cadical) the problem (in this case Sudoku) needs to be represented in formal logic in [conjunctive normal form (CNF).](https://en.wikipedia.org/wiki/Conjunctive_normal_form) There are several ways to do this, and they are not all equal from the perspective of the solving process. Highlighting and exploring these differences is one of the main uses of this program.

The encodings available are almost completely from [a document provided by Jeremias Berg.](https://docs.google.com/document/u/0/d/1VMQQ-wGp8Ji-V3uGQBcjKqTwO-OnSFk2WjuArnd57Fk/mobilebasic)

## Decimal
One simple way of doing the CNF conversion is based on having a boolean variable for each possible value of each cell in the Sudoku grid. For example, the cell in row 1, column 2 would have nine boolean variables associated with it (cell values 1, 2, 3,...9). In the solved state, exactly one of these is going to be true, the rest will be false.

### The rules of Sudoku for decimal encoded CNF
There are multiple ways of making sure the solving process follows the rules of Sudoku, and this program allows the user to choose between some of them by adding or removing a specific type of constraint from the initial setup by using checkboxes.

Setting the variables according to the clues, and adding
- [Cell at least one](https://github.com/SAT-STEP/SAT-STEP/wiki/Encoding-the-sudoku-problem-in-CNF#cell-at-least-one) and [Sudoku has unique values](https://github.com/SAT-STEP/SAT-STEP/wiki/Encoding-the-sudoku-problem-in-CNF#sudoku-has-unique-values)

OR

- [Cell at most one](https://github.com/SAT-STEP/SAT-STEP/wiki/Encoding-the-sudoku-problem-in-CNF#cell-at-most-one) and [Sudoku has all values](https://github.com/SAT-STEP/SAT-STEP/wiki/Encoding-the-sudoku-problem-in-CNF#sudoku-has-all-values)

is sufficient to make the solver always give a valid solution, if one is possible.

#### Cell at least one
Each cell in the Sudoku grid has AT LEAST one of the nine variables set to true. A cell CAN NOT be empty. A cell CAN have multiple values.

#### Cell at most one
Each cell in the Sudoku grid has AT MOST one of the nine variables set to true. A cell CAN NOT have multiple values. A cell CAN be empty.

#### Sudoku has all values
Each row, column, and 9 cell sub-grid of the full Sudoku grid must have all the values from 1 to 9 AT LEAST once. Each value MUST be present. A value CAN be duplicated.

#### Sudoku has unique values
No row, column, and 9 cell sub-grid of the full Sudoku grid can have two of the same value. A value CAN be present once, or not at all.

## Binary
The other major encoding type is based on having a variable for each BIT of the value of a cell. The details are not user-controllable, so will not be expanded on here. Read through the relevant sections from [Jeremias Berg,](https://docs.google.com/document/u/0/d/1VMQQ-wGp8Ji-V3uGQBcjKqTwO-OnSFk2WjuArnd57Fk/mobilebasic) if you are interested.