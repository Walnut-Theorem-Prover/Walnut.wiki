### Prerequisites
Walnut 7 requires JDK 17 or higher.
### Building Walnut (or using releases)
Run `build.sh` to build. You can run all of the tests by running `build.sh -t`.
### Running Walnut
`walnut.sh` is used to run Walnut.
```
Usage: walnut [--session-dir=<SESSION_DIR>] [--home-dir=<HOME_DIR>] <filename>
If Session directory is specified, use instead of generated Session directory.
If Home directory is specified, use instead of current directory.
If filename is specified, read commands from file. Similar to `load` command.
```
### Sessions
### Commands
### Metacommands (added in Walnut 7)
* `export` : Export intermediate automata to files
* [`strategy`](https://github.com/Walnut-Theorem-Prover/Walnut/wiki/%60strategy%60-metacommand) : Choose NFA determinization strategy