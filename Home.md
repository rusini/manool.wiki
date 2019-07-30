Introduction to MANOOL
======================

MANOOL is a [homoiconic](https://en.wikipedia.org/wiki/Homoiconicity), [dynamic](https://en.wikipedia.org/wiki/Dynamic_programming_language), and [multi-paradigm](https://en.wikipedia.org/wiki/Programming_paradigm) [general-purpose](https://en.wikipedia.org/wiki/General-purpose_programming_language) [computer](https://en.wikipedia.org/wiki/Computer) [programming](https://en.wikipedia.org/wiki/Computer_programming) [language](https://en.wikipedia.org/wiki/Programming_language) with a [functional core](https://en.wikipedia.org/wiki/Functional_programming). The author's [implementation](https://en.wikipedia.org/wiki/Implementation) of MANOOL is made for [native-code](https://en.wikipedia.org/wiki/Native_(computing)) [run-time](https://en.wikipedia.org/wiki/Run_time_(program_lifecycle_phase)) [environments](https://en.wikipedia.org/wiki/Runtime_system), is written in _idiomatic_ [C⁠++11](https://en.wikipedia.org/wiki/C%2B%2B11) (with [GCC-specific](https://en.wikipedia.org/wiki/GNU_Compiler_Collection) extensions), and currently runs under several [Unix-like](https://en.wikipedia.org/wiki/Unix-like) [operating systems](https://en.wikipedia.org/wiki/Operating_system) (OSes) on a number of [CPU](https://en.wikipedia.org/wiki/Central_processing_unit) [instruction-set architectures](https://en.wikipedia.org/wiki/Instruction_set_architecture) (ISAs). The implementation is a [free and open-source](https://en.wikipedia.org/wiki/Free_and_open-source_software) (FOSS) [software](https://en.wikipedia.org/wiki/Software) [development tool](https://en.wikipedia.org/wiki/Programming_tool) published under the version 3 of the [GNU](https://en.wikipedia.org/wiki/GNU_Project) [General Public License](https://en.wikipedia.org/wiki/GNU_General_Public_License) (GPLv3).

## Purpose
MANOOL is characterized as a *general-purpose* language because there is *no* particular [problem domain](https://en.wikipedia.org/wiki/Problem_domain) fixed for it, and it is instead broadly applicable across several problem domains. However, it is meant to compare and compete directly with such programming languages as [Python](https://en.wikipedia.org/wiki/Python_(programming_language)), [PHP](https://en.wikipedia.org/wiki/PHP), [Ruby](https://en.wikipedia.org/wiki/Ruby_(programming_language)), [Perl](https://en.wikipedia.org/wiki/Perl), and [Tcl](https://en.wikipedia.org/wiki/Tcl) (i.e., so-called [scripting languages](https://en.wikipedia.org/wiki/Scripting_language)), or even [Scheme](https://en.wikipedia.org/wiki/Scheme_(programming_language)) and [Common Lisp](https://en.wikipedia.org/wiki/Common_Lisp), which somehow dooms its purpose.

In overall, MANOOL is a practical language: it is conceived as a tool useful in the professional field of programming rather than as a proof of concept for any new programming techniques or mechanisms, although incidentally its [syntax](https://en.wikipedia.org/wiki/Syntax_(programming_languages)) and [semantics](https://en.wikipedia.org/wiki/Semantics_(computer_science)) do have a combination of unusual features.

## Motivation
The project MANOOL emerged out of mere programming language enthusiasm and frustration with existing languages but is based on ideas and experience its author acquired during more than 20 years. Its design and implementation is the result of about 3.5 years of almost full-time work.

## Name
The name “MANOOL” is a [recursive acronym](https://en.wikipedia.org/wiki/Recursive_acronym) that stands for “MAnool is Not an [Object-Oriented Language](https://en.wikipedia.org/wiki/Object-oriented_programming)!”; it is just a [pun](https://en.wikipedia.org/wiki/Pun) on the renowned marketing hype of the past.

## Examples
The following [“Hello, world!” program](https://en.wikipedia.org/wiki/%22Hello,_World!%22_program) provides a basic idea of what [programs](https://en.wikipedia.org/wiki/Computer_program) in MANOOL may look like:
~~~text
{{extern "manool.org.18/std/0.2/all"} in WriteLine[Out; "Hello, world!"]}
~~~

And the following MANOOL [expression](https://en.wikipedia.org/wiki/Expression_(computer_science)) evaluates to a ([recursive](https://en.wikipedia.org/wiki/Recursion_(computer_science))) MANOOL [procedure](https://en.wikipedia.org/wiki/Subroutine) (a function in common terms) used to calculate the [factorial](https://en.wikipedia.org/wiki/Factorial) of an [integral](https://en.wikipedia.org/wiki/Integer) [argument](https://en.wikipedia.org/wiki/Parameter_(computer_programming)):
~~~text
{ let rec
  { Fact =
    { proc { N } as
    : if N == 0 then 1 else
      N * Fact[N - 1]
    }
  }
  in
  Fact
}
~~~

## Goals
MANOOL has explicitly stated design goals (ordered according to priority), which are
1. [implementation simplicity](https://en.wikipedia.org/wiki/Worse_is_better) (which is the sole most important consideration in the design);
2. [expressive power](https://en.wikipedia.org/wiki/Expressive_power_(computer_science)) (in practical sense), [usability](https://en.wikipedia.org/wiki/Usability), and general utility (value for consumers), attention to syntax and semantics details;
3. [correctness](https://en.wikipedia.org/wiki/Correctness_(computer_science)), [security](https://en.wikipedia.org/wiki/Secure_coding), and overall [quality](https://en.wikipedia.org/wiki/Software_quality) of implementation, [run-time](https://en.wikipedia.org/wiki/Run_time_(program_lifecycle_phase)) [reliability](https://en.wikipedia.org/wiki/Reliability_engineering);
4. [run-time performance](https://en.wikipedia.org/wiki/Benchmark_(computing)) and [scalability](https://en.wikipedia.org/wiki/Scalability); and
5. consistency, completeness, [orthogonality](https://en.wikipedia.org/wiki/Orthogonality_(programming)) of features, and language [elegance](https://en.wikipedia.org/wiki/Elegance), conceptual [economy](https://en.wikipedia.org/wiki/Occam%27s_razor) and purity.

The project MANOOL strives to satisfy *all* of the above goals (in that order) and do it *better* than existing alternatives would do!

Note that ease of debugging and programming defect prevention were deliberately left, however, among low-priority goals.

## Features

### Implementation Simplicity
The author's implementation fits in less than 10 K [lines](https://en.wikipedia.org/wiki/Source_lines_of_code) of [code](https://en.wikipedia.org/wiki/Computer_code) (KLoC) in C++11 plus less than 500 LoC in MANOOL, which covers the core language as well as the [standard library](https://en.wikipedia.org/wiki/Standard_library).

### Expressive Power
MANOOL is directly suitable for accurately expressing [algorithms](https://en.wikipedia.org/wiki/Algorithm) (up to [asymptotic computational complexity](https://en.wikipedia.org/wiki/Asymptotic_computational_complexity)) as complex as those that one might find in [computer-science](https://en.wikipedia.org/wiki/Computer_science) (CS) papers where mostly some form of [high-level](https://en.wikipedia.org/wiki/High-level_programming_language) [pseudocode](https://en.wikipedia.org/wiki/Pseudocode) is encountered.

### Run-Time Performance
According to simple synthetic [benchmarks](https://en.wikipedia.org/wiki/Benchmark_(computing)), the MANOOL implementation executes programs notably faster than some competitors and slightly faster or on a par with other its competitors.

### Run-Time Reliability
When needed, MANOOL programs can be instructed to recover even from [dynamic memory](https://en.wikipedia.org/wiki/Memory_management) (heap and stack) exhaustion.
