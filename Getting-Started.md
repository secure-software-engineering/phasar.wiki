
In the following we will describe how Phasar can be used to perform data-flow analyses.

### Choosing an existing analysis
Phasar's built-in analyses can be selected using the -D or --analysis command-line option. 
Note: more than one analysis can be selected to be executed on the code under analysis. Example:

```
$ phasar -m module.ll -D ifds-solvertest
$ phasar -m module.ll -D ifds-uninit
```

If no analysis is selected only the call-graph and other support data structures are created. 
If a call using "-D none" fails, there is definitely an error within the code or project under 
analysis or within the framework (which is obviously worse). In any way please report these errors
and include your target code that triggers the error.

Currently the following built-in analyses are available in Phasar:

| DataFlowAnalysisType | Parameter |
|----------------------|-----------|
|DataFlowAnalysisType::IFDS_UninitializedVariables | "ifds-uninit"|
|DataFlowAnalysisType::IFDS_ConstAnalysis | "ifds-const"|
|DataFlowAnalysisType::IFDS_TaintAnalysis | "ifds-taint"|
|DataFlowAnalysisType::IFDS_TypeAnalysis | "ifds-type"|
|DataFlowAnalysisType::IDE_TaintAnalysis | "ide-taint"|
|DataFlowAnalysisType::IDE_TypeStateAnalysis | "ide-typestate"|
|DataFlowAnalysisType::IFDS_LinearConstantAnalysis | "ifds-lca"|
|DataFlowAnalysisType::IDE_LinearConstantAnalysis | "ide-lca"|
|DataFlowAnalysisType::IFDS_SolverTest | "ifds-solvertest"|
|DataFlowAnalysisType::IDE_SolverTest | "ide-solvertest"|
|DataFlowAnalysisType::MONO_Intra_FullConstantPropagation | "mono-intra-fullconstpropagation"|
|DataFlowAnalysisType::MONO_Intra_SolverTest | "mono-intra-solvertest"|
|DataFlowAnalysisType::MONO_Inter_SolverTest | "mono-inter-solvertest"|
|DataFlowAnalysisType::Plugin | "plugin"|
|DataFlowAnalysisType::None | "none"|


### Command line interface
Phasar provides a stable command line interface (CLI). The Phasar frameworks supports the parameter that are displayed
using -h | --help.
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
When you have chosen an analysis, you can run it on some code. The code on which the analysis runs is LLVM IR code.

Let us start with an easy example of analyzing some code. First let us consider some C/C++ code that a user would like to analyze. Let us assume there is a file called main.cpp with the following contents:
```C++
int main() {
    int i = 1;
    int j = 2;
    int k = i + j;
    return 0;
}
```
Since all analysis solvers are working on the LLVM IR we probably want to see the corresponding LLVM IR. (By the way: the LLVM Language Reference Manual can be found [here](http://llvm.org/docs/LangRef.html)). It makes much sense to make oneself familiar with the intermediate representation that all infrastructure is based on!

The above C/C++ code can be translated into the LLVM IR using programs of the LLVM compiler tool chain. In our case we call the clang compiler and ask it to emit the LLVM IR code.

`$ clang++ -emit-llvm -S main.cpp`

After running this command a file named main.ll can be found within the current directory. The main.ll should contain code similar to:
```C++
; ModuleID = 'main.cpp'
source_filename = "main.cpp"
target datalayout = "e-m:e-i64:64-f80:128-n8:16:32:64-S128"
target triple = "x86_64-unknown-linux-gnu"

; Function Attrs: noinline norecurse nounwind optnone uwtable
define i32 @main() #0 {
  %1 = alloca i32, align 4
  %2 = alloca i32, align 4
  %3 = alloca i32, align 4
  %4 = alloca i32, align 4
  store i32 0, i32* %1, align 4
  store i32 1, i32* %2, align 4
  store i32 2, i32* %3, align 4
  %5 = load i32, i32* %2, align 4
  %6 = load i32, i32* %3, align 4
  %7 = add nsw i32 %5, %6
  store i32 %7, i32* %4, align 4
  ret i32 0
}

attributes #0 = { noinline norecurse nounwind optnone uwtable "correctly-rounded-divide-sqrt-fp-math"="false" "disable-tail-calls"="false" "less-precise-fpmad"="false" "no-frame-pointer-elim"="true" "no-frame-pointer-elim-non-leaf" "no-infs-fp-math"="false" "no-jump-tables"="false" "no-nans-fp-math"="false" "no-signed-zeros-fp-math"="false" "no-trapping-math"="false" "stack-protector-buffer-size"="8" "target-cpu"="x86-64" "target-features"="+fxsr,+mmx,+sse,+sse2,+x87" "unsafe-fp-math"="false" "use-soft-float"="false" }

!llvm.module.flags = !{!0}
!llvm.ident = !{!1}

!0 = !{i32 1, !"wchar_size", i32 4}
!1 = !{!"clang version 5.0.1 (tags/RELEASE_501/final 332326)"}
```

It is important to recognize that all of our analysis run on the IR rather than the originally source code. The file to be analyzed by our framework can be specified using the -m flag. As default behavior Phasar starts the analysis at the very first instruction of the main() function.

An example call would be:

`$ phasar -m path/to/your/main.ll -D ifds-solvertest`

to run an IFDS solver test on the IR code contained in main.ll.

The LLVM infrastructure supports many different passes that can be run on the intermediate representation in order to optimize or simplify it. "The compiler front-end typically generates very stupid code" that becomes high quality code when applying various compiler passes to it. One very important pass that might be used is the so called memory to register pass (mem2reg). LLVM follows a register based design (unlike stack-based Java byte code). Conceptually LLVM assumes that it has an infinite amount of registers that it can use. (It is up to the code generator, to produce code that uses the amount of registers available for the target platform.) As you can see in our code example above we use some stack variables i, j, ... and so on. They translate into the LLVM IR as the result of alloca instructions which allocate the desired amount of stack memory. The mem2reg pass now tries to make use of the infinite amount of register in a way that it tries to eliminate as much 'memory cells' as possible and places values into registers instead. Due to complex pointer arithmetic LLVM is most of the time not able to eliminate all alloca instructions. Reducing the amount of memory cells makes analysis-writing much more easy. But it is important that one understand the conceptual step that mem2reg performs. Phasar runs the mem2reg pass automatically as default behavior on the code under analysis. For beginners and debug reasons this behavior of Phasar can be changed to not running mem2reg by using the --mem2reg option.

TODO!!!
Let us have a look what the mem2reg pass does to our IR code from above. We run the pass by using the opt tool provided by the compiler tool chain.

`$ opt -mem2reg -S main.ll`

The output of that command should look similar to

```C++
; ModuleID = 'simple.ll'
source_filename = "simple.cpp"
target datalayout = "e-m:e-i64:64-f80:128-n8:16:32:64-S128"
target triple = "x86_64-pc-linux-gnu"

; Function Attrs: norecurse nounwind uwtable
define i32 @main() #0 {
  %1 = add nsw i32 undef, 4
  %2 = add nsw i32 %1, 5
  ret i32 0
}

attributes #0 = { norecurse nounwind uwtable "disable-tail-calls"="false" "less-precise-fpmad"="false" "no-frame-pointer-elim"="true" "no-frame-pointer-elim-non-leaf" "no-infs-fp-math"="false" "no-jump-tables"="false" "no-nans-fp-math"="false" "no-signed-zeros-fp-math"="false" "stack-protector-buffer-size"="8" "target-cpu"="x86-64" "target-features"="+fxsr,+mmx,+sse,+sse2,+x87" "unsafe-fp-math"="false" "use-soft-float"="false" }

!llvm.ident = !{!0}

!0 = !{!"clang version 3.9.1-4ubuntu3~16.04.1 (tags/RELEASE_391/rc2)"}
```

As expected LLVM is able to place all values into registers and can completely replace all of the alloca instructions. Phasar does not care if you provide LLVM IR or optimized IR code when using it with the -m command-line option. But of course it makes sense to compile your source code into LLVM IR using the production flags in order to ensure that Phasar analyzes the code "as your machine sees it".

### Analyzing a complex project
In PhASAR tool analyse are done on LLVM bitcode files. To produce LLVM bitcode, the project should be firstly compiled. For more complex C/C++ project WLLVM tool, which provides tools for building whole-program LLVM bitcode files, can be used. 
In this tool a python-based compiler wrappers, at first invoke the compiler. Then, a bitcode compiler is called to produce LLVM bitcode file, which is stored in the object file allocated segment, for each object file. After linking the object files, their contents are appended. After completion of the build process, WLLVM utility can be used to link all the bitcodes into one whole-program bitcode file.  

#### Install WLLVM

WLLVM is a pip package. You can just install it by either of these commands: 

```
$ pip install wllvm
$ sudo pip install wllvm
```

Then set ``LLVM_COMPILER`` environment variable to ``clang`` by the follwong command: 

```
export LLVM_COMPILER=clang
```

Two following examples show how WLLVM can be used to produce bitcode file for C++ projects:

First, download two example projects from [PhASAR website](https://phasar.org/download/). Then, do the following. 

Change: 
```
$ CXX = ++clang
```
Into 

```
$ CXX = ++wllvm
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

The modification in any project should be done in the highest level of CMakeLists and Makefile.

After compiling each project run the ``extract-bc`` on exe files of each project:

``extract-bc main`` for simple_makefile_project and ``extract-bc myprogram`` for simple_cmakefile_project.

Above commands produce llvm bitcode files of the whole project. To create human readable ``.ll`` file of the produced ``.bc`` file, run the ``llvm-dis main.bc`` and ``llvm-dis mypogram.bc`` for simple_makefile_project and simple_cmakefile_project respectively. 

You can read more about WLLM on [WLLVM git](https://github.com/travitch/whole-program-llvm) and [WLLVM Project description](https://pypi.org/project/wllvm/). 

