# Changelog

This changelog records versions, their initial release, and major feature changes.

## PythonHQ9+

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
* Version 1.1 - Initial release September 28, 2021 **(CURRENT)**
  * Full removal of RegEx from the interpreter, partial phaseout of RegEx from the shell.
  * **IMPORTANT:** Syntax change for the interpreter: "P+" is now "+" due to the removal of RegEx. It is now fully HQ9+ spec-compliant.
  * Other minor changes


