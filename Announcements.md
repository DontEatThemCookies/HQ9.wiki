## Implementation in Go underway - December 6, 2021

Another HQ9+ implementation in Go is now being worked on, codenamed Cheetah. Separate documentation will be written for it. Golang is another suitable language for my HQ9+ implementations project, because of its remarkable speed. More information to follow in the coming days.

## PythonHQ9+ v2 Phoenix Engine - November 30, 2021

The first Beta version of the Phoenix HQ9+ Engine [**has been released.**](https://github.com/DontEatThemCookies/HQ9/tree/main/Phoenix)

The official codename for the HQ9+ Engine is Phoenix. It features the following: 

* REPL (Read-Evaluate-Print-Loop) - Directly takes user input
* Interpreter - Directly interprets and executes instructions
* Transcompiler - Interprets an HQ9+ source file and transcompiles it to valid Python 3.

The current beta is still a proof-of-concept, but later production-ready versions will become available. As always, stay tuned for PythonHQ9+ version 2!

## PythonHQ9+ v2 Details - November 29, 2021

PythonHQ9+ version 2 is officially slated for a December-January release. Version 2 will CONSOLIDATE the Shell (REPL), Interpreter and Compiler into one program, the PyHQ9+ Engine. There will be two modes of operation:

* REPL Mode - Much similar to Python's own REPL, it allows for an easy environment to immediately execute HQ9+ code.
* Interpreter Mode - Takes file as input, and transcompiles HQ9+ source to a functional Python program.

Stay tuned for the PyHQ9+ Engine!

## The Future of PythonHQ9+ - October 24, 2021

PythonHQ9+ Version 2.0 will be a major update releasing not later than March 2022. This version will introduce major refactoring, reorganization and rewriting, as well as many squashed bugs, bringing optimization to the PyHQ9+ experience. 

Furthermore, there will be a deprecation system, in which major versions of PythonHQ9+ (e.g. v1.0, v1.1) and their sub-versions (e.g. v1.1b) that are deprecated will NO LONGER BE:

* Updated with features/functionality
* Eligible for issue/bug reporting
* Recommended to be used

Deprecated versions are still updated with critical security and bug fixes until they are DISCONTINUED, in which all forms of development are halted, and there will be no active maintainment whatsoever.

In line with this, the following deprecation timetable is released:

| Version      | Deprecation Date |
| ----------- | ----------- |
| v1.0   | January 1, 2022 |
| v1.1   | April 1, 2022      |
| v1.2   | September 1, 2022     |

**Update Amendment 1 - October 25, 2021** - Don't confuse deprecation with discontinuation.

***

<details>
<summary>Archived announcements</summary>

## State of PythonHQ9+ - October 15, 2021

Do not fear, PythonHQ9+ has **NOT BEEN ABANDONED.**

A few things will be addressed in this announcement.

PythonHQ9++ development has been temporarily deferred. For now, it shall rest.

The compiler's full release may take longer as expected. Just know that PyHQ9+ 1.2 will come with its full 1.0 release.

Stay tuned.

## Announcement on PyHQ9+ - September 27, 2021

Development has been moving RAPIDLY. Version 1.1 will soon be released, and I plan to phase out the usage of the RegEx module quite soon. Hopefully I get more ideas to optimize my code. 'Til then, stay tuned!

## Announcement on PyHQ9+ v1.1

Version 1.1's release is nearing, and here are some of the highlights:

* Optimized and cleaner code
* Partial replacement of the Regular Expressions module
* 100% HQ9+ specification compliance (Yes, the P+ on the interpreter will be replaced with a +)

The release will probably come in the next two days. As always, stay tuned!

## Announcement on PyHQ9+ and PyHQ9++ v1.1

Version 1.1 is now **released.** RegEx is completely phased out from the interpreter, and the shell no longer relies on it as much. As for PythonHQ9++, things got a bit complicated. PythonHQ9++ is still dependent on RegEx, but I've made the commands "+" and "++" no longer dependent to it, however this meant a syntax change. I couldn't find a way to implement "++" as it was without interfering with the "+", so "++" is now "P". There might be a fix soon, but no guarantees. As always, stay tuned for new announcements.

## Compiler - Sept. 30, 2021

The PyHQ9+ Compiler's first beta has been released. As of now, it is a proof of concept, and as such, you may expect less organized code. Furthermore, the 99 Bottles of Beer command has not yet been implemented. Work has begun on Beta 2 of the PyHQ9+ Compiler, and it will soon be fully documented and organized as with the shell and interpreter.

UPDATE: Beta 3 is now out. Has the 99 Bottles function now. Full release is nearing...

## On RegEx - Sept. 30, 2021

Removing RegEx from the shell (or rather, the REPL) has proven much more difficult as I thought it to be. Expect RegEx's complete deprecation in the next few updates. Until then, stay tuned.

## On the Compiler - October 5, 2021

Beta 4 will be taking longer to roll out, as I still have a few things to fix on it. As always, stay tuned.

## Compiler Release Candidate 1 - October 10, 2021

The compiler has been updated with a FILE INPUT MODE. This can be configurable through the optional cfg.ini file. Compiler will default to user input mode if there is no ini file/there was an error parsing the ini file.

## Documentation - October 11, 2021

The formal and official documentation for PyHQ9+ is here!

[Read it here](https://github.com/DontEatThemCookies/HQ9/wiki/Documentation)

</details>
