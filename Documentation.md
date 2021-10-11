# David Costell's HQ9 Implementations - Documentation

## PyHQ9+

PythonHQ9+ is an implementation of Cliff L. Biffle's original HQ9+ specification, with a guaranteed 98% conformity. Written in Python 3, it has been tested in both Windows and Linux (Ubuntu 20.04) and proven compatible with Python 3.6 and higher. This documentation will provide essential information on PythonHQ9's operation and proper usage. 


## Basics

The HQ9+ specification explicitly defines four instructions.
These are, in order of HQ9+'s name:
```
H - prints the string "Hello, World!"

Q - replicates itself as output. For example, an input of "Q" would return "QQ", and an input of "QQ" would return "QQQQ".

9 - prints the canonical lyrics to the song "99 Bottles of Beer."

+ - increases the value of the accumulator.
```

The accumulator is a variable initialized at the value 0. The specification does not detail any method or provision for the access of this variable, and in accordance with this, PythonHQ9+ defines the accumulator and allows it to be incremented, but its value cannot be directly accessible.

## Scripts

PythonHQ9+ comes in three different scripts. These are, in chronological order of development:

* Shell - takes user input and executes it, displaying its output (much similar to a terminal)
* Interpreter - takes input from a file (source code) and executing it, displaying its output.
* Compiler - takes input from the user or from a file, and compiles/translates HQ9+ code to a valid Python 3 file.

The compiler is still in the release candidate stage of development due to its complex nature, thus requiring additional time and effort for the publication of a carefully tested and fully functioning release.

This documentation will now go into detail regarding the usage of each of these scripts. As of the time of writing, these instructions are accurate in version 1.1b and up.

### Shell

Upon startup, you will see something similar to the prompt below:

```
PyHQ9+ - HQ9+ Implementation for Python 3.x
Case sensitivity: True
To exit, type exit()


```

Case sensitivity is decided by the optional "cfg.ini" file. If the cfg.ini file is not present, or if the config entries are invalid, the shell will always default to "Case sensitivity: True". This can be changed by creating a "cfg.ini" file or downloading the one present in the PythonHQ9+ folder. A sample config file is shown below. 

```
[pyhq9]
case-sensitivity = TRUE 
# the value can be either TRUE or FALSE, otherwise it is invalid
```

To enter input into the shell, simply type one of four valid instructions (see Basics).

```
Q
QQ

```
Entering any input that is not part of the four valid instructions will display no output.

There are also two other shell commands. They are:

* exit() - A self explanatory command to terminate the process.
* version() - A command to check the version of Python the shell is being run on.
```
version()
3.10.0 (tags/v3.10.0:b494f59, Oct  4 2021, 19:00:18) [MSC v.1929 64 bit (AMD64)]

# Sample output of version command
```

### Interpreter

The interpreter takes input from a file. TXT files are sufficient as input. A sample text file named "instructions.txt" will be used in this documentation. Its contents can be seen below:

```
HHQQQ+
```

Upon startup, the interpreter script displays the following:
```
PyHQ9+ Interpreter v1.1

Enter a path to a file/filename to be interpreted (e.g. input.txt or C:\input.txt)
You can also drag and drop the file to this window if your terminal supports it.
If you only input a filename, ensure the file is in the same folder as this interpreter.

```

In this step the interpreter is waiting for a valid path to a file/filename to use as input. In this documentation's scenario, we will assume "instructions.txt" is in the same folder as the interpreter and we will input its filename:

```
instructions.txt
```

Right afterwards, the interpreter will check for the existence of the file. If a user inputs an invalid filename/file path, the script outputs:

```
BEGIN EXECUTION
#######################################

The filename/filepath does not exist.
```

Continuing from the scenario, the interpreter checks for "instructions.txt"'s existence. After confirming the file exists, the interpreter begins executing it, resulting in the following output:

```
BEGIN EXECUTION
#######################################

Hello, World! Hello, World!
QQQQQQQQQ
Accumulator incremented by 1!

#######################################
END OF FILE

Interpreter ran successfully. Script execution time below:
0:00:00.009998

Input another filename, or type 'exit()' to exit.
```

You can create any .txt file as input and write HQ9+ commands in it, at any order.
As shown by the output above, there is also one more command in the interpreter, and that is the "exit()" command, which is again self explanatory.

### Compiler

WIP