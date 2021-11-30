# David Costell's PythonHQ9+ v2 Documentation (Phoenix Engine)
As of the moment, only PythonHQ9+ documentation is available. This may change when different implementations are released in the future.

The following documentation will focus on PythonHQ9+ version 2, particularly the Phoenix HQ9+ Engine. 

## Introduction
PythonHQ9+ is an implementation of Cliff L. Biffle's original HQ9+ specification. This documentation details version 2 of the implementation, providing information on the intended usage of the new version. Furthermore, there was a need for separate documentation because PythonHQ9+ v2 varies greatly from its predecessors.

The following documentation will provide essential information on the new Phoenix HQ9+ Engine. The author has undertaken any and all measures to make the documentation as exhaustive as possible, but the possibility still remains that scenarios may occur in which this documentation does not cover in detail.

## Basics

The HQ9+ specification explicitly defines four instructions.
These are, in order of HQ9+'s name:
```
H - prints the string "Hello, World!"

Q - replicates itself as output (a quine).

9 - prints the canonical lyrics to the song "99 Bottles of Beer."

+ - increases the value of the accumulator.
```
Some sample outputs:
```
>>> H
Hello, World!
>>> QQQ
QQQ
QQQ
QQQ
>>> 9
99 bottles of beer on the wall, 99 bottles of beer
Take one down, pass it around, 98 bottles of beer on the wall . . .
>>> +
# The accumulator is indeed incremented but no notification of the action will be sent
```

The accumulator is a variable initialized at the value 0. The specification does not detail any method or provision for the access of this variable, and in accordance with this, PythonHQ9+ defines the accumulator and allows it to be incremented, but its value cannot be accessed in any way except for the aforementioned incrementing function.

## Engine

Coming Soon

### REPL
Coming Soon
### Interpreter
Coming Soon
### Transcompiler
Coming Soon

## Dependencies

There are no external dependencies required whatsoever. Only a single module is imported by the Phoenix Engine.
```
sys
```

## Epilogue

Coming Soon
