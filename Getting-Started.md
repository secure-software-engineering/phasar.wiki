
In the following we describe how PhASAR can be used to perform data-flow analyses.

### Choosing an existing analysis
PhASAR's built-in analyses can be selected using the -D or --analysis command-line option. 
Note: more than one analysis can be selected to be executed on the code under analysis. Example:

```
$ phasar -m module.ll -D IFDS_SolverTest 
$ phasar -m module.ll -D IFDS_UninitializedVariables
```

If no analysis is selected only the call-graph and other supported data structures are created. 
If a call using "-D None" fails, there is definitely an error within the code or project under 
analysis or within the PhASAR framework (which is obviously worse). In either way please report the errors
with the target code that triggers those errors.

Currently the following built-in analyses are available in PhASAR:

| DataFlowAnalysisType | Parameter |
|----------------------|-----------|
|DataFlowAnalysisType::IFDS_ConstAnalysis | "IFDS_ConstAnalysis"|
|DataFlowAnalysisType::IFDS_LinearConstantAnalysis | "IFDS_LinearConstantAnalysis"|
|DataFlowAnalysisType::IFDS_SolverTest | "IFDS_SolverTest"|
|DataFlowAnalysisType::IFDS_TaintAnalysis | "IFDS_TaintAnalysis"|
|DataFlowAnalysisType::IFDS_TypeAnalysis | "IFDS_TypeAnalysis"|
|DataFlowAnalysisType::IFDS_UninitializedVariables | "IFDS_UninitializedVariables"|
|DataFlowAnalysisType::IDE_LinearConstantAnalysis | "IDE_LinearConstantAnalysis"|
|DataFlowAnalysisType::IDE_SolverTest | "IDE_SolverTest"|
|DataFlowAnalysisType::IDE_TaintAnalysis | "IDE_TaintAnalysis"|
|DataFlowAnalysisType::IDE_TypeStateAnalysis | "IDE_TypeStateAnalysis"|
|DataFlowAnalysisType::Intra_Mono_FullConstantPropagation | "Intra_Mono_FullConstantPropagation"|
|DataFlowAnalysisType::Intra_Mono_SolverTest | "Intra_Mono_SolverTest"|
|DataFlowAnalysisType::Inter_Mono_SolverTest | "Inter_Mono_SolverTest"|
|DataFlowAnalysisType::Inter_Mono_TaintAnalysis | "Inter_Mono_TaintAnalysis"|
|DataFlowAnalysisType::Plugin | "Plugin"|
|DataFlowAnalysisType::None | "None"|


### Command line interface
PhASAR provides a stable command line interface (CLI). The help command displays all the parameters supported by PhASAR.
```
$ ./phasar --help 
```
outputs: 
```
Command-line options:
  -h [ --help ]                        Print help message
  --more_help                          Print more help
  --config arg                         Path to the configuration file, options
                                       can be specified as 'parameter = option'
  --silent                             Suppress any non-result output

Configuration file options:
  -f [ --function ] arg                Function under analysis (a mangled
                                       function name)
  -m [ --module ] arg                  Path to the module(s) under analysis
  -p [ --project ] arg                 Path to the project under analysis
  -E [ --entry_points ] arg            Set the entry point(s) to be used
  -O [ --output ] arg (=results.json)  Filename for the results
  -D [ --data_flow_analysis ] arg      Set the analysis to be run
  -P [ --pointer_analysis ] arg        Set the points-to analysis to be used
                                       (CFLSteens, CFLAnders)
  -C [ --callgraph_analysis ] arg      Set the call-graph algorithm to be used
                                       (CHA, RTA, DTA, VTA, OTF)
  -H [ --classhierachy_analysis ] arg  Class-hierarchy analysis
  -V [ --vtable_analysis ] arg         Virtual function table analysis
  -S [ --statistical_analysis ] arg    Statistics
  -W [ --wpa ] arg (=1)                Whole-program analysis mode (1 or 0)
  -M [ --mem2reg ] arg (=1)            Promote memory to register pass (1 or 0)
  -R [ --printedgerec ] arg (=0)       Print exploded-super-graph edge recorder
                                       (1 or 0)
  --analysis_plugin arg                Analysis plugin(s) (absolute path to the
                                       shared object file(s))
  --callgraph_plugin arg               ICFG plugin (absolute path to the shared
                                       object file)
  --project_id arg (=myphasarproject)  Project Id used for the database
  --graph_id arg (=123456)             Graph Id used by the visualization
                                       framework
```

### Running an analysis
The analysis on PhASAR runs on LLVM IR code rather than the source code. In order to run some analysis on your code, you need to translate it into LLVM IR code.

In order to translate a short C/C++ code into the LLVM IR, you can use the LLVM compiler tool chain. The following command calls the clang compiler to emit the LLVM IR code from c++ code.

`$ clang++ -emit-llvm -S main.cpp`

After running this command a file named main.ll can be found within the current directory.

The file to be analyzed by our framework can be specified using the -m flag. PhASAR starts the analysis at the very first instruction of the main() function by default.

An example call to an analysis is:

`$ phasar -m path/to/your/main.ll -D IFDS_SolverTest`

In the case of analyzing a complex project you can use WLLVM tool that is explained in "Analyzing a complex project" section.  

You can find some concrete examples of the whole process of running some analysis on some code, in more details, [here](https://github.com/secure-software-engineering/phasar/wiki/Example-uses).

### Analyzing a complex project
In PhASAR tool, analysis is done on LLVM bitcode files (It is created from human readable ``.ll`` code). In order to produce LLVM bitcode, firstly the project should be compiled. For more complex C/C++ project WLLVM tool, which provides tools for building whole-program LLVM bitcode files, can be used. 
In this tool a python-based compiler wrappers, at first invoke the compiler. Then, a bitcode compiler is called to produce LLVM bitcode file for each object file, which is stored in the object file allocated segment. After linking the object files, their contents are appended. After completion of the build process, WLLVM utility can be used to link all the bitcodes into one whole-program bitcode file.  

#### Install WLLVM

WLLVM is a pip package. You can just install it by either of these commands: 

```
$ pip install wllvm
$ sudo pip install wllvm
```

Then set ``LLVM_COMPILER`` environment variable to ``clang`` by the following command: 

```
export LLVM_COMPILER=clang
```

Two following examples show how WLLVM can be used to produce bitcode file for C++ projects:

First, download two example projects from [PhASAR website](https://phasar.org/download/). Then, do the following. 

Change: 
```
$ CXX = clang++
```
Into 

```
$ CXX = wllvm++
```
In Makefile of simple_makefile_project.

Change: 
```
$ set(CMAKE_C_COMPILER clang)
$ set(CMAKE_CXX_COMPILER clang++)
```
Into 
```
$ set(CMAKE_C_COMPILER wllvm)
$ set(CMAKE_CXX_COMPILER wllvm++)
```
In CMakeLists.txt file of simple_cmake_project.

The modification in any project should be done in the highest level of CMakeLists and Makefile files.

After compiling each project, run the ``extract-bc`` on `.exe` files of them:

``extract-bc main`` for simple_makefile_project and ``extract-bc myprogram`` for simple_cmakefile_project.

Above commands produce llvm bitcode files of the whole project. To create human readable ``.ll`` file of the produced ``.bc`` file, run the ``llvm-dis main.bc`` and ``llvm-dis mypogram.bc`` for simple_makefile_project and simple_cmakefile_project respectively. 

You can read more about WLLM on [WLLVM git](https://github.com/travitch/whole-program-llvm) and [WLLVM Project description](https://pypi.org/project/wllvm/). 

