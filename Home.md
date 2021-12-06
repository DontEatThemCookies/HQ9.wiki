# David Costell's HQ9+ Implementations Wiki

This repository is the home of my implementations of HQ9+, an esoteric joke programming language originally conceptualized by Cliff Biffle.

## HQ9+

The original HQ9+ specification popped up in 2001. It was not Turing-complete, and it had a mere 4 instructions.
It is also classified as a joke language. Over time, HQ9+ got recognized in the esoteric language community, with 
many implementations popping up, with interpreters written in C, Pascal, JavaScript, PHP and others, as well
as new variants. A ridiculous group of initialisms popped up, such as:

HQ9++, HQ9+-, HQ9+~, HQ9F+, CHIQRSX9+, HQ9+B

All of these variants had something new to offer, such as more instructions. You can find resources on HQ9+ and its variants below:

https://esolangs.org/wiki/HQ9%2B |
http://cliffle.com/esoterica/hq9plus/

## Implementations

As mentioned, it quickly gained implementations from people in the Esolang scene. A good example of showing just how many there are, [is right here.](https://rosettacode.org/mw/index.php?title=Execute_HQ9%2B&redirect=no) I'm certainly not the first one to make an implementation, and also not the first one to [put it in Github.](https://github.com/LucasLarson/HQ9) This is mainly a little project for me to work on the side, and personally I find it's an effective time-killer. Right now my only functional implementation is written in Python 3, but an implementation in Go is underway.

### PythonHQ9+

This is my first functional HQ9+ implementation. Designed with a "gets the job done" philosophy. No dependencies (so you're free from having to run pip install) and only a handful of imports. It's compliant with Biffle's HQ9+ specification, and there's two versions; a shell to execute user input, and an interpreter to execute file input. Python 3.x is needed for it to run, but I don't recommend going below Python 3.6. [PythonHQ9+](https://github.com/DontEatThemCookies/HQ9/tree/main/PythonHQ9%2B) | [PythonHQ9+ Readme](https://github.com/DontEatThemCookies/HQ9/blob/main/PythonHQ9%2B/pyhq9-readme.md)

### To-be-named implementation in Go

There is a planned second implementation of HQ9+ to be written in Go, a language known for its speed. More information will be released once ready.

## Changelog
[View the changelog here](https://github.com/DontEatThemCookies/HQ9/wiki/HQ9--Implementations-Changelog)

