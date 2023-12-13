# Notable dependencies
### GUI library
This project uses [egui](https://github.com/emilk/egui) for the graphical user interface. This was chosen for the simplicity and support for the needed platforms (Linux, Mac and Windows).

egui [documentation](https://docs.rs/egui/latest/egui/)

### CaDiCal
[CaDiCal](https://github.com/arminbiere/cadical) is the SAT-solver at the core of this app. We use the [rust bindings](https://github.com/mmaroti/cadical-rs) for communication between CaDiCal and the app. Some changes were made to CaDiCal and it's rust bindings to allow us to extract more information about the solving process. This is why this repository includes the source code for these.

cadiral-rs [documentation](https://docs.rs/cadical/latest/cadical/)

### rfd (Rusty file dialogue)
[Rfd](https://github.com/PolyMeilex/rfd) is a library that handles the file dialogue on all three platforms. On linux there can be problems, if you are missing a needed package. More info about this can be found in rfd's documentation. Compiling a release version of rfd can take ages, which is the reason we suggest building the project without the `-r` flag.

rfd [documentation](https://docs.rs/rfd/latest/rfd/)

# Codebase structure

## Source-based documentation with `cargo`

You can use the `cargo` command `cargo doc --open --no-deps --document-private-items` to view documentation generated directly from the source code. This will be the most up-to-date documentation available! This document aims to provide a higher-level overview of the overall structure, intended as a supplement to the source-based documentation.

## Overview of each file
```
./src
├── app_state.rs		-  State info for the main app struct SATApp
├── cadical_wrapper.rs		-  Interfacing with CaDiCal
├── cnf
│   ├── binary_encoding.rs	-  Functions for binary based CNF encoding
│   └── decimal_encoding.rs	-  Functions for decimal based CNF encoding
├── cnf.rs			-  Code that the rest of the app can use for dealing with CNF variables
├── ctrl_obj.rs			-  Traits and structs for constraints. Displayed using controllable_list.rs
├── error.rs			-  Struct for errors
├── filtering.rs		-  Code for filtering the constraint list shown in the GUI
├── gui
│   ├── controllable_list.rs	-  GUI for listing 'controllable objects' (constraints)
│   ├── controls.rs		-  GUI code for all the separate controls on the left side (buttons, text_input, checkboxes, etc.)
│   ├── statistics.rs		-  GUI code for presenting sudoku statistics and allowing CVS file exporting
│   ├── sudoku_cell.rs		-  Struct and GUI code for an individual sudoku cell
│   └── sudoku_grid.rs		-  GUI code for the sudoku grid (not the individual cells)
├── gui.rs			-  High-level GUI code. Most of the actual GUI is done is sub-modules under src/gui/
├── lib.rs			-  Structs `ConstraintList` and `Trail` used in multiple places
├── main.rs			-  Boilerplate init code
├── statistics.rs		-  Struct for statistics of solving sudoku and exporting data to CSV file
├── sudoku.rs			-  Functions focused on the Sudoku puzzle itself
├── tests.rs			-  Tests for lib.rs
└── warning.rs			-  Struct for non-critical warnings to show to the user

2 directories, 20 files
```

## High-level structure
Due to the way GUI code is mostly implemented as methods of a single top-level `SATApp` struct, some things which might be structs or classes normally are simply data structures like vectors. For this reason, the following diagram combines multiple types of things. Without this, the overall structure would be less clear

```mermaid
classDiagram

    class sudoku
    <<mod>> sudoku
    sudoku --> EncodingType
    sudoku --> CadicalCallbackWrapper
    sudoku --> GenericError
    sudoku --> Solver

    class SudokuCell
    <<gui_struct>> SudokuCell
    SudokuCell --> AppState
    SudokuCell --> CnfVariable

    class sudoku_grid
    <<gui_mod>> sudoku_grid
    sudoku_grid --> SATApp
    sudoku_grid --> CnfVariable

    class SATApp
    <<struct>> SATApp
    SATApp *-- "81" SudokuCell
    SATApp *-- ConstraintList
    SATApp *-- Trail
    SATApp *-- CadicalCallbackWrapper
    SATApp *-- Solver
    SATApp *-- "*" CnfVariable
    SATApp *-- AppState
    SATApp *-- GenericError

    class AppState
    <<struct>> AppState
    AppState *-- ListFilter
    AppState *-- EncodingType
    AppState *-- Statistics
    AppState *-- Warning
    AppState --> ConstraintList
    AppState --> Trail
    AppState -- CnfVariable

    class controls
    <<gui_mod>> controls
    controls --> SATApp
    controls *-- Solver
    controls *-- EncodingType
    controls *-- CadicalCallbackWrapper
    controls *-- cnf
    controls *-- Statistics
    controls *-- sudoku
    controls *-- Trail

    class EncodingType
    <<enum>> EncodingType

    class CnfVariable
    <<enum>> CnfVariable
    CnfVariable --> EncodingType
    CnfVariable --* cnf

    class cnf
    <<mod>> cnf
    cnf *-- binary_encoding
    cnf *-- decimal_encoding

    class binary_encoding
    <<mod>> binary_encoding
    binary_encoding --> CadicalCallbackWrapper
    binary_encoding --> Solver

    class decimal_encoding
    <<mod>> decimal_encoding
    decimal_encoding --> CadicalCallbackWrapper
    decimal_encoding --> Solver

    class ctrl_obj
    <<mod>> ctrl_obj
    ctrl_obj -- ControllableObj
    ctrl_obj -- ConstraintList
    ctrl_obj --> AppState
    ctrl_obj --> CnfVariable
    ctrl_obj --> Trail

    class ControllableObj
    <<trait>> ControllableObj
    ControllableObj *-- AppState
    ControllableObj *-- CnfVariable

    class ConstraintList
    <<struct>> ConstraintList
    ConstraintList --> ControllableObj
    ConstraintList *-- CnfVariable
    ConstraintList *-- Trail

    class controllable_list
    <<gui_mod>> controllable_list
    controllable_list --> SATApp
    controllable_list *-- CnfVariable
    controllable_list *-- ControllableObj
    controllable_list *-- ConstraintList
    controllable_list *-- SudokuCell

    class ListFilter
    <<struct>> ListFilter
    ListFilter --> ConstraintList
    ListFilter --> Trail
    ListFilter --> EncodingType
    ListFilter --> CnfVariable

    class Trail
    <<struct>> Trail
    Trail --> CnfVariable
    Trail --> EncodingType

    class Statistics
    <<struct>> Statistics
    Statistics --> CadicalStats
    Statistics --> EncodingType

    class statistics
    <<gui_mod>> statistics
    statistics --> SATApp
    statistics *-- Statistics
    statistics *-- EncodingType
    statistics *-- Solver
    statistics -- sudoku

    class Warning
    <<struct>> Warning

    class GenericError
    <<struct>> GenericError

    class CaDiCal
    <<dependency>> CaDiCal

    class CadicalCallbackWrapper
    <<struct>> CadicalCallbackWrapper
    CadicalCallbackWrapper --> CaDiCal
    CadicalCallbackWrapper *-- ConstraintList
    CadicalCallbackWrapper *-- Trail

    class Solver
    <<struct>> Solver
    Solver --> CaDiCal

    class CadicalStats
    <<dependency>> CadicalStats
    CadicalStats --> CaDiCal

```

## Known issues
This section is a list of things we feel should have been done differently. These could be useful when considering further development of the project.
- Modifications to Cadical should have added with separate commits to a fork of Cadical. That way it would be easy to track modifications made by us.
- Main app struct `SATApp` should consist of multiple smaller structs. This kind of is the case, but the `AppState` -struct should be divided by cathegories, like filtering, solving, etc.