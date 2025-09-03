# PBP Tools

This directory contains the bare minimum for using the PBP toolset.

## Tool Development

To find the tool development repo, look in https://github.com/guitarvydas/pbp-dev.

## Usage
In the following, I use `<...>` for example purposes. `<...>.ohm` is the grammar and `<...>.rwr` is the rewrite. See `make.bash` in the [arith demo](https://github.com/guitarvydas/arith) for an example of use.

See [DETAILS.md](DETAILS.md) for more details.

### Cloning The Tools 

cd to your project directory
`$ git clone 

### das2json
`node pbp/das/das2json.mjs <...>.drawio` converts `<...>.drawio` to `<...>.drawio.json` (where `<...>` is just a placeholder name)

The `.drawio` file contains graphML with lots of details about the graphical representation of the diagram (reduced to a text file). 

`das2json.mjs` culls out only the semantically interesting information and converts it to JSON.

This tool is nothing very special. `.drawio` format is a variant of XML. `das2json` inhales the XML and discards all of the graphical stuff, then exhales the result as JSON. This could all be done using an XML parser library (in fact, that is how the first version of `das2json` was implemented).

### Kernel
`kernel.py`, `kernel.lisp`, `kernel.js` are versions of the PBP kernel libraries that implement _mevent_ sending between parts (essentially message-passing, where _mevents_ are `{port, payload}` pairs.

Use the appropriate version of the kernel library by importing it or copying it into your code.

The highlights are 
- the defintion of the `mevent` class
- the algorithm for `container_handler`
- the definition of the `eh` class that is used by Part instances to implement the runtime shape of Parts (input queue, output queue, name, entry point, etc.)

Parts are defined by _templates_. The _templates_ are uniquely instantiated at startup time (runtime), hence, more than one part derived from the same _template_ can be used (distinguished by graphical positions on the diagrams). A _template_ for Container Parts consists of JSON and defines a list of child parts and their templates, and, a list of 1:1 connections between Parts and/or between Parts and the Container. A _template_ for Leaf Parts is a structure that contains a pointer to the `handler()` code for the part (written in the target language of choice), along with several other less-interesting functions.

Leaf Parts are instantiated by calling their `install` entry point. 

Container Parts are instantiated by the kernel, which reads their JSON graph and does the appropriate thing.

All templates for all Part (Container or Leaf) must be registered with the kernel.

This is very similar to defining a _class_ then calling _new_ to create instances of that class. All Parts inherit from the `eh` class which generalizes their Part-like behaviour with an input queue (only one), an output queue (only one) and a mevent-handler method, along with other niggly details that the kernel uses.

### Drawware
Make a diagram using [drawio](https://app.diagrams.net).

For Container Parts, make a diagram in a tab in drawio, then use the drawio tabname as the Part name(s) in diagrams that use that Part. Container Parts are boiled down to JSON from `.drawio` (graphML) form by `das2json`.

For Leaf Parts, use 

For shell-out Leaf Parts, use `:$ ...` as the Part name(s). For example `:$ pbp/t2t.bash . ./pbp <...>.ohm <...>py.rwr empty.js -`.

The output queue of the top level part, `main` is dumped on the console as a JSON array, containing mevents in the form `{"..._tag_..." : "..._payload_..."}`.

### Stock Parts

### Python usage
#### Leaf Parts
#### main.py
#### Makefile command
#### Raw Manual Usage - Text Only
#### bash script
(in the following, `<...>` is just a placeholder name, replace it with your own code)
```
#!/bin/bash
set -e
set -o pipefail
npm install
node pbp/das/das2json.mjs <...>.drawio
rm -f out.*
python3 main.py . ex1.math main <...>.drawio.json | node pbp/kernel/decodeoutput.mjs
cat out.md
mv out.py ex1.py

SIZE="$(wc -c < out.md)"
if [ "$SIZE" -gt 2 ]; then
    echo '** Messages **'
    cat out.md
else
    echo '** transpiled to Python **'
    cat ex1.py
fi
```
### T2T - Text To Text Transpilation on the Command Line
To use only T2T, uses ./pbp/t2t.bash on the command line, like
0. `pbp/t2t.bash . ./pbp <...>.ohm <...>py.rwr empty.js -`. 
args:
1. The first argument to the script is `.` which is the relative directory path to the current project. 
2. The second argument `./pbp` is the relative path to the PBP tools. 
3. The 3rd argument is the custom grammar in OhmJS format (this is the grammar that comes stock with OhmJS). 
4. The 4th argument is the rewrite specification `<...>py.rwr`. 
5. The fifth argument is the name of a javascript support file (empty in this case - we don't need support functions for this simple example). 
6. And the last argument is either a the source filename or `-` whieh signifies that the source code is sent into the Part via stdin redirection. 
