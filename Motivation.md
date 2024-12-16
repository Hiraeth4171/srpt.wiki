# Motivation

***
Serpent is basically reinventing every wheel for literally no reason whatsoever other than not liking the functional-programming-style GUI creation, and wanting a sane middle ground between that and Electron, one that didn't mean I had to make all my projects in javascript or employee some sketchy workaround to that, or at least one where my code doesn't need a chrome tab to work, there are probably many great options for an in-between that are actually fully implemented and well thought out, but I like reinventing the wheel as a means of learning about how something works, so now you're here.

## An overview of how it works
Serpent compiles `.srpt` files (custom language) into `.sdom` files which are an easy to embed binary representation of the structure and style defined by the `.srpt` file, Serpent can then either render those `.sdom` files directly or package them with your code into your own executables, the actual retrieval of the packaged `.sdom` and the rendering of what it details is done by a statically linked library.

_from here on it's all still a WIP_

Serpent can be instructed to bake-in other assets and whatnot
--TO BE CONTINUED--