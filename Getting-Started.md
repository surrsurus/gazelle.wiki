Gazelle is extremely simple to get up and running. Here's how.

## Installing Python

Firstly, you'll need to download Python 2.7. While earlier versions of Python do work, 2.7 is the intended target. Python 3 will not work, too. Download Python [here](https://www.python.org/downloads/).

### Running Gazelle

#### Windows

To run the repl, you can run `win-repl.bat` in the root directory of Gazelle. You could also run `python gazelle.py`.

#### Linux/OSX

To run the repl on linux/OSX, you can run `linux-repl.bat` in the root directory of Gazelle. You could also run `python2 gazelle.py`.

### Basic Usage

The Gazelle REPL provides all the basic utility you need to begin toying with it.

In addition, files can be ran by using a file path as your argument such as `python gazelle.py ./example/one.gel` and files can be run in succession such as `python gazelle.py ./euler/one.gel ./euler/two.gel`

### Running the Tests

To run the tests, pass the argument `test` to `gazelle.py`. On windows this would be `python gazelle.py test` and on Linux/OSX it would be `python2 gazelle.py test`

### Code Examples

Take a look at the [getting started guide](https://github.com/surrsurus/gazelle/wiki/Getting-Started) and our [documentation](https://github.com/surrsurus/gazelle/wiki/Documentation) to learn how to code with Gazelle. You can view example programs in the [examples folder](https://github.com/surrsurus/gazelle/tree/master/example) packaged with Gazelle.

## Your first Gazelle Program

From here you can execute commands, try `(display "Hello World")` to write your first Gazelle program! From there you can experiment, but for the most part Gazelle commands are written in the format `(procedure expression)`. View a list of the built-in procedures [here](https://github.com/surrsurus/gazelle/wiki/Documentation).

## Documentation 

Want to see what gazelle offers? View the docs [here](https://github.com/surrsurus/gazelle/wiki/Documentation).