Aside from the Walnut `.txt` format, Walnut supports exporting to:
* [BA](https://languageinclusion.org/doku.php?id=tools) (.ba format) : interpreted as a finite automaton, not a Buchi automaton
  * This can be exported via the `export` command or the `[export]` metacommand.
* [Graphviz](https://graphviz.org/) (.gv) format
  * Automata from `eval`/`def` commands are written both as `.txt` and `.gv` files, however you can also export directly via the `export` command.
  * Walnut's automata drawings are stored in `.gv` files. These can be opened directly via Graphviz, but can also be converted to other file formats. For example, to convert a file `automaton.gv` to a JPEG, type the following in the terminal:
`dot −Tjpg automaton.gv −o automaton.jpeg`
* [Maple](https://www.maplesoft.com/) (.mpl) format
  * These are written as the results of matrix evaluations. See the `eval`/`def` command.

