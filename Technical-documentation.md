## Dependencies
### GUI library
This project uses [egui](https://github.com/emilk/egui) for the graphical user interface. This was chosen for the simplicity and support for the needed platforms (Linux, Mac and Windows).

egui [documentation](https://docs.rs/egui/latest/egui/)

### CaDiCal
[CaDiCal](https://github.com/arminbiere/cadical) is the SAT-solver at the core of this app. We use the [rust bindings](https://github.com/mmaroti/cadical-rs) for communication between CaDiCal and the app. 

cadiral-rs [documentation](https://docs.rs/cadical/latest/cadical/)

### rfd (Rusty file dialogue)
[Rfd](https://github.com/PolyMeilex/rfd) is a library that handles the file dialogue on all three platforms. On linux there can occur problems, if you are missing a needed package. More info about this can be found in rfd's documentation. Compiling a release version of rfd can take ages, which is the reason we suggest building the project without the `-r` flag.

rfd [documentation](https://docs.rs/rfd/latest/rfd/)

## Code filestructure
```
.
├── app_state.rs
├── cadical_wrapper.rs
├── cnf_converter.rs
├── error.rs
├── filtering.rs
├── gui
│   ├── constraint_list.rs
│   └── sudoku_grid.rs
├── gui.rs
├── lib.rs
├── main.rs
└── tests.rs
```

## App logic
### Solving sudoku
Code related to solving the sudoku is divided in the following files:
- lib.rs contains the functions used by the button in GUI for reading and solving the sudoku
- cnf_converter.rs contains functions for parsing the sudoku into a form used by CaDiCal

### Constraints
- lib.rs contains ConstraintList struct, that is a Rc to prevent CaDiCal from dropping learned constraints after solving the sudoku
- cadical_wrapper.rs contains the callback wrapper used to get the constraints learned by CaDiCal
#### Filtering constraints
- app_state.rs has some wrappers used from the GUI for filtering constraints
- filtering.rs contains the `ListFilter` struct

## GUI code
The GUI code is currently divided in three files:
- gui.rs contains the main app struct `SATApp` with the code needed for the gui to work
- app_state.rs contains `AppState` struct for variables needed for the GUI to prevent the main app struct from having too many fields
- gui/sudoku_grid.rs contains the right half of the GUI, which includes the sudoku grid and filtering by clicking a cell
- gui/constraint_list.rs has the left half or the GUI, which includes the buttons, most of the filtering controls, and the list of learned constraints
