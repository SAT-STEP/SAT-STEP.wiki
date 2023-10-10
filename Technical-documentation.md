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