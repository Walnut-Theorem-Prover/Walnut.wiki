Aside from the Walnut `.txt` format, Walnut supports exporting to:
* [BA](https://languageinclusion.org/doku.php?id=tools) : (.ba) format
  * Interpreted as a finite automaton, not a Buchi automaton
  * This can be exported via the `export` command or the `[export]` metacommand.
* [Graphviz](https://graphviz.org/) : (.gv) format
  * Automata from `eval`/`def` commands are written both as `.txt` and `.gv` files, however you can also export directly via the `export` command.
  * Walnut's automata drawings are stored in `.gv` files. These can be opened directly via Graphviz, but can also be converted to other file formats. For example, to convert a file `automaton.gv` to a JPEG, type the following in the terminal:
`dot −Tjpg automaton.gv −o automaton.jpeg`

The following are all written as the results of matrix evaluations. See the `eval`/`def` command.

* [Maple](https://www.maplesoft.com/) : (.mpl) format
* [Mathematica](https://www.wolfram.com/mathematica/) : (.wl) format
* [Matlab](https://www.mathworks.com/products/matlab.html) or [GNU Octave](https://octave.org/) : (.m) format
* [Sage](https://www.sagemath.org/) : (.sage) format


