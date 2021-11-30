# David Costell's HQ9 Implementations - Documentation

As of the moment, only PythonHQ9+ documentation is available. This may change when different implementations are released in the future.
This documentation will only be valid for v1.x versions. New documentation will be written for v2.

## PyHQ9+

PythonHQ9+ is an implementation of Cliff L. Biffle's original HQ9+ specification, with a guaranteed 98% conformity. Written in Python 3, it has been tested in both Windows and Linux (Ubuntu 20.04) and proven compatible with Python 3.6 and higher. This documentation will provide essential information on PythonHQ9's operation and proper usage. Furthermore, the author of this documentation has made it as exhaustive as needed, but the possibility always remains that unforeseen outcomes may occur.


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

You can create any .txt file as input and enter HQ9+ instructions in it, at any order. Take note however, that the execution is ordered based on HQ9+'s original order of commands, which is H, Q, 9 and +.

As shown by the output above, there is also one more command in the interpreter, and that is the "exit()" command, which is again self explanatory.

### Compiler

The compiler can take either input from the user or input from a file. This is configurable through the use of the "cfg.ini" file. Once again, you may create a "cfg.ini" file with the text shown below, or if you have already written one for the shell, append the text shown below to the end of it:

```
[compiler]
inputype = USER
# the value can either be USER or FILE, otherwise it is invalid.
```

When a "cfg.ini" file is not present, or if the ini contains an invalid value, the compiler will always default to User Input Mode.

```
USER INPUT MODE
```
When the compiler is configured to use the User Input Mode, the following will be displayed:
```
PyHQ9+ Compiler
Compiles HQ9+ into Python 3 code.
Input the necessary info to begin compilation.
NOTE: The output file will be written to the same directory as this compiler.

User Input Mode

Name the file (e.g. myhq9program):
```
Enter any name into the prompt. There is no need to include ".py", as that is automatically appended by the compiler.

Afterwards, you will be prompted to enter instructions:
```
Input commands [valid: H, Q, 9, +]:
```
Simply write instructions as you would on an input file for the interpreter. This documentation will assume a scenario where the user has input the instructions "HQQH++".

After being prompted for instructions, the compiler will now begin its process of translating your HQ9+ instructions into Python code. You will see an output being displayed similar to the text below:

```
BEGIN COMPILE
#######################################
END COMPILE
The code has compiled successfully.
File compiled as: example.py
0:00:00.019995
```

If there were any errors during compile, it would show up as something similar to the below text:
```
BEGIN COMPILE
#######################################
An error occurred while attempting compile!
Specific error: File already exists with the same name - <class 'FileExistsError'>
```

The output file of the compiler is placed in the same directory as the compiler. Using the example filename and instructions from this documentation's scenario, opening "example.py" would show:

```py
#!/usr/bin/env python3 
# Compiled by the PyHQ9+ Compiler (Python 3) - 2021-10-11 18:40:44.393940 
A = 'HQQH++' 
acm = 0 # Accumulator 
 
H = A.count('H') # Hello World 
print(H*'Hello, World! ') 
 
q1 = A.count('Q') # Quine function 
q2 = q1 * q1 
print(q2*'Q') 
 
acmc = A.count('+') # Accumulator 
for _ in range(acmc): 
    acm = acm + 1 
    print('Accumulator has been incremented!') 
 
input('Press any key to continue...')
```

Upon running this code, we would get the output below:

```
Hello, World! Hello, World! 
QQQQ
Accumulator has been incremented!
Accumulator has been incremented!
Press any key to continue...
```

As with the interpreter, you can input as much HQ9+ instructions as desired at any order, however the execution is ordered based on the original order of HQ9+'s instructions (H, Q, 9 and +).

```
FILE INPUT MODE
```
When the compiler is configured to use the File Input Mode, the following will be displayed:
```
PyHQ9+ Compiler
Compiles HQ9+ into Python 3 code.
Input the necessary info to begin compilation.
NOTE: The output file will be written to the same directory as this compiler.

File Input Mode

Specify the input filename or file path:
```
In a process very similar to the interpreter, the compiler prompts you to enter a valid filename or file path as input. This documentation will assume a scenario where a file named "compilethis.txt" with instructions "HQQ++" is in the same directory as the compiler.

After being prompted for the input filename, you will then be prompted as shown below:
```
Specify the output file's name:
```
This prompt is asking you what to name the output file after compilation has finished.
In this scenario we will assume the output file name has been defined as "compilethat". There is no need to add a ".py" extension, as this will be automatically appended by the compiler.

After those prompts, the compiler will begin translating the HQ9+ instructions inside of the input file. You should see something similar to the text below:

```
BEGIN COMPILE
#######################################
END COMPILE
The code has compiled successfully.
File compiled as compilethat.py
0:00:00.020000
```

The output file of the compiler is placed in the same directory as the compiler. Using the example filename and instructions from this documentation's scenario, opening "compilethat.py" would show:

```py
#!/usr/bin/env python3 
# Compiled by the PyHQ9+ Compiler (Python 3) - 2021-10-11 18:46:36.680360 
A = "HQQ++" 
acm = 0 # Accumulator 
 
H = A.count('H') # Hello World 
print(H*'Hello, World! ') 
 
q1 = A.count('Q') # Quine function 
q2 = q1 * q1 
print(q2*'Q') 
 
acmc = A.count('+') # Accumulator 
for _ in range(acmc): 
    acm = acm + 1 
    print('Accumulator has been incremented!') 
 
input('Press any key to continue...')
```

Upon running this code, we would get the output below:

```
Hello, World! 
QQQQ
Accumulator has been incremented!
Accumulator has been incremented!
Press any key to continue...
```

As with the interpreter, you can input as much HQ9+ instructions as desired at any order, however the execution is ordered based on the original order of HQ9+'s instructions (H, Q, 9 and +).

## Dependencies

PythonHQ9+ requires **no** external packages, and all modules it uses are already included in Python's standard library. A full list of each script's modules can be seen below:

```
Shell:
re (RegEx, soon to be phased out)
sleep (from module time)
configparser
os.path
sys


Interpreter:
datetime
sleep (from module time)


Compiler:
os
sys
configparser
datetime
inspect
sleep (from module time)
```

## Version

Python 3.6 and higher is required for PythonHQ9+ to properly execute.


## Miscellaneous

As of v1.1b, the scripts have the following sizes and lines:

Shell: 
5,295 bytes
142 lines

Interpreter:
3,927 bytes
113 lines

Compiler:
10,208 bytes
267 lines

## Epilogue

Hopefully this documentation gave you an understanding on how to use PythonHQ9+ properly and effectively.
This documentation will always be updated whenever the need arises, typically whenever there are major updates bringing to PythonHQ9+ major changes. If you have any questions or concerns, you are always able to send me an e-mail.


This documentation was written by:
David Costell
davidcostell44@gmail.com

Version 1 - 10/11/2021