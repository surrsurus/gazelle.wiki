# Getting started

## Setting up the interpreter
Firstly, you'll need to download the deercode interpreter. You can download the stable releases [here](https://github.com/surrsurus/deercode/releases).

*If you don't have python installed, you'll need that too!* Download python 3.5 [here](https://www.python.org/downloads/). This tutorial assumes you have a basic familiarity with the IDLE or familiarity with running programs from the terminal.

When you extract the zip, in the root directory should be a `di` file. That is the deercode interpreter. You can open it up in the IDLE and run it with F5 (Windows) or chmod it and run it from the terminal (Unix) as `./di` (assuming you are in the deercode directory). This should open up the basic REPL or Read, Evail, Print Loop. That's the interpreter!

## Your first deercode code!

From here you can execute commands, try `(deer Hello Deer!)` to write your first deercode program! From there you can experiment, but for the most part deercode commands are written in the format `(functionName arg_one arg_two ... arg_n)`. *deercode doesn't like commas!* (Deers are naturally bad at grammar).

## Running .deer files

By running `./di file_path` deercode can interpret files with the .deer extension. Actually, it can interpret all files as long as it has valid deercode! see the `examples` folder for some basic programs. Try to write your own! Deercode very much could use a better stdlib, and we would appreciate it if people could expand it. Feel free to submit your deercode files as a pull request!

## Documentation

Want to see what deercode offers? View the docs [here](https://github.com/surrsurus/deercode/wiki/Documentation)!
