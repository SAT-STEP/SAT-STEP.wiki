# Installation and updating
1. Install Rust. Please follow the official [instructions](https://www.rust-lang.org/tools/install). Any version `>=1.72` should work according to Rust's promises of backwards compatibility, but version `1.72` is what was used during development.
2. There are two options for downloading the program. Downloading with `git clone` makes updating easy, but requires having `git` installed (On Linux `git` is usually already installed. You can check by running `git --version` in a terminal). Downloading directly from GitHub does not require `git`.

    a) With `git`:

    - If you do not have `git` installed, [download](https://git-scm.com/downloads) and install it
    - Run the command `git clone https://github.com/SAT-STEP/SAT-STEP.git` in the directory you would like to have the program directory in

    b) Without `git`

    - Download the GitHub [repository](https://github.com/SAT-STEP/SAT-STEP/archive/refs/heads/main.zip)
    - Extract the `.zip` archive

3. In the program directory you downloaded, build the app by running `cargo build`. **If this does not work,** make sure you have a C++ compiler (such as MSVC or g++) installed. What compiler you install and how will depend on your system.
4. Start the app by running `cargo run`. You should see the app window open.

To update the program when using `git`, simply run `git pull` in the program directory. Without `git`, get the latest version by redoing step 2b of the installation and copying any sudoku files you have in the program directory over to the new one.

# Getting a Sudoku to solve

## Opening a file

Open a sudoku clue file by clicking the "Open file" button, and choosing a sudoku clue file.

### Sudoku clue file format

Sudoku clues are read from a `.txt`-file. The GitHub repository has example files in [data](https://github.com/SAT-STEP/SAT-STEP/tree/main/data) directory. `sample_sudoku.txt` has a complicated sudoku, and `sudoku1.txt` a simpler one.

Input files should look like this for example:
```
..4.5....
9..7346..
..3.21.49
.35.9.48.
.9.....3.
.76.1.92.
31.97.2..
..9182..3
....6.1..
```

## Manual input, editing and saving

It is possible to enter a sudoku manually with the "New - N" button or pressing the N-key. An indicator "IN" will appear on the top left of the grid. Select a cell by clicking on it, or move the selection with the arrow keys. Set a clue with the number keys, or clear a clue with backspace. You can also edit a sudoku you previously entered, or read from a file, using the same controls. This is done with the "Edit" button. You can save a solved or unsolved sudoku for later with "Save - S" or pressing the S-key.

# Selecting the encoding

The app allows you to choose between decimal and binary CNF encoding. You can also customize the decimal encoding with four checkboxes. [Learn more about the CNF encoding.](https://github.com/SAT-STEP/SAT-STEP/wiki/Encoding-the-sudoku-problem-in-CNF)

# Solving the sudoku

You can solve the sudoku by clicking the "Process - P" button or pressing the P-key. This should not take long at all, and works even for an empty sudoku grid. After the solving has finished, you should see the sudoku grid filled on the right, and a list of constraints learned by CaDiCal on the left.

# Inspecting the results

This is the heart of the program. There are several ways of learning about the solving process with the program.

## Literals

You can highlight so-called "fixed" literals by checking the "Highlight fixed literals" checkbox. These are values CaDiCal is certain about the value before the main solving process itself.

Unchecking "Show solved sudoku" will show the literals that CaDiCal has learned up to the page you are on in the constraint list as little numbers in the sudoku grid.

## Constraints list

The constraint list contains all constraints learned by CaDiCal. The constraints depend on the encoding used. Multiple variables on a single row means, that one or more of them has to be true (satisfied). An underlined variable means that the specific variable is satisfied by the solution.

Decimal variables consist of cell-value combinations, for example `5(1,1)` means number 5 in cell on row 1 column 1. A constraint that looks like `5(1,1) v ~2(1,1)` means, that in the row 1 column 1 there has to be either 5, or something else than 2. The ~ means a negation here.

Bit variables look like `B1(2,3)`, which means bit 1 (0 being the least significant bit) of cell on row 2 column 3 is true. The negation would mean the bit being false. The binary values map to the cell values such that `0000 = 1` and `1000 = 9`.

(Binary) equality variables look like `EQ1(2,3);(4,5)`, which means bit 1 of cell on row 2 column 3 has the same value as the same bit of cell on row 4 column 5. The negation would mean the bits being different.

## Little symbols

You can visualize the constraints as little symbols in the sudoku grid by clicking the constraint. The underlined symbols correspond to satisfied variables. Switching from "Learned constraint" to "Trail with conflict literals" will show the trail (variable values chosen) by CaDiCal which lead to learning the selected constraint. Now the underlined symbols are part of the conflict (contradiction) that CaDiCal detected.

## Filtering constraints

The amount of learned constraints varies greatly, from a few hundred to tens of thousands. The constraints can be filtered by a few different criteria to help focus on a smaller amount of constraints. Multiple filters can be used at the same time. Clicking the "Select" button next to the max constraint length text field, or pressing the Enter key, will apply the filtering.

### Filter by length

You can set a max length for the constraints.

### Filter by cell

You can click a sudoku cell, to only see the constraints where at least one of the conditions point to that cell. Clicking another cell changes the focused cell, and clicking the same one again clears the filter.

## Statistics

You can view various statistics about previously solved sudokus by clicking the "Statistics" button. There you can also export the history as a CSV file.