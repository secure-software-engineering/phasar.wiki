# Welcome to the PhASAR wiki!

What is PhASAR?
--------
PhASAR is a LLVM-based static analysis framework written in C++. It allows users
to specify arbitrary data-flow problems which are then solved in a 
fully-automated manner on the specified LLVM IR target code. Computing points-to
information, call-graph(s), etc. is done by the framework, thus you can focus on
what matters.

How do I get started with PhASAR ?
---------------------------------
Moreover than the documentation on PhASAR wiki page, you probably would like to read 
this README and then have a look on the material provided on https://phasar.org/
as well. Please also have a look on PhASAR's project directory and notice the project directory
examples/ as well as the custom tool tools/myphasartool.cpp.

Purpose of this tool
--------------------
PhASAR provides a static analysis framework that has been implemented on top of LLVM.
PhASAR has been developed with the goal to make static analysis easier, more accessible.
Furthermore, it tries to establish a novel platform to evaluate new concepts and ideas
in the area of program analysis.

