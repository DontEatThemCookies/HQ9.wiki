# Changelog

This changelog records versions, their initial release, and major feature changes.

## PythonHQ9+
* Version 2.0 - Initial release December 9, 2021
  * Beta 1 of the Phoenix Engine (November 30, 2021)
    * Initial release
  * Beta 2 of the Phoenix Engine (December 4, 2021)
    * Changed the command line syntax
  * Version 1 of the Phoenix Engine (December 9, 2021)
    * Timed the interpreter and transcompiler
    * Selective instruction writing (e.g. if there is only one instruction, the transcompiler will only write that one instruction)
    * Output filename specified must now end with ".py"
    * Other changes
  * Version 1.1 of the Phoenix Engine (January 1, 2022)
    * Fixed case sensitivity issues
    * Removed input() calls at the end of program execution (interpreter/transcompiler)
    * Transcompiler now uses writelines() instead of write() for each individual line
    * ~~This will be the finalized version that will ship with the GitHub release of PyHQ9+ 2.0~~
  * Version 1.2 of the Phoenix Engine (January 27, 2022)
    * Code cleanup/optimization (e.g. changed inefficient methods)
    * REPL command such as "exit" and "version" no longer require parentheses "()"
    * GitHub release of PyHQ9+ 2.0 will contain this Engine version (sorry, v1.1!)
***

* Version 1.0 - Initial release September 25, 2021
  * - Version 1.0a - Initial release September 25, 2021
      * .ini configuration implemented for the shell
      * script execution timer and more implemented for the interpreter
  * - Version 1.0b - Initial release September 26, 2021
      * adjusted some timing in the 99 Bottles song for the shell
      * added command to exit in the shell "exit()"
      * Fixed buggy script execution timer in interpreter (through a very tiny timing delay)
      * Spacing adjustments 
      * Other minor changes
  * - Version 1.0c - Initial release September 27, 2021 
      * added version() command in shell in order to check for Python version
      * **IMPORTANT:** changed "P" to "P+" for the interpreter. This is a compromise between the RegEx error and HQ9+ specification compliance.
* Version 1.1 - Initial release September 28, 2021 
  * Full removal of RegEx from the interpreter, partial phaseout of RegEx from the shell.
  * **IMPORTANT:** Syntax change for the interpreter: "P+" is now "+" due to the removal of RegEx. It is now fully HQ9+ spec-compliant.
  * Other minor changes
* Version 1.1a - Initial release September 30, 2021 **(CURRENT)**
  * Changes to the 99 Bottles of Beer function
    * Simplified in the shell
    * Modified in the interpreter
  * HQ9+ Compiler (Pre-Release)
    * Beta 1: Initial release, incomplete (had no 99 Beers function)
    * Beta 2: Added the 99 Beers function and some other changes
    * Beta 3: Added excepts to catch OSError when someone tries to input a filename with special chars
    * Release Candidate 1: Added file input mode (configurable through cfg.ini)

## Cheetah (HQ9+ in Go)
* Beta 1 - released 12/6/2021
  * Initial release
* Beta 2 - released 12/7/2021
  * Added input validator
  * Minor changes

