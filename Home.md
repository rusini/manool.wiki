*My name is Alex Protasov (AKA [rusini](https://github.com/rusini)) and I have designed and implemented a brand-new programming language called MANOOL...*

-----

![MANOOL Logo](https://sourceforge.net/p/manool/icon?1481056607) Introduction to MANOOL
=======================================================================================

MANOOL is a [homoiconic](https://en.wikipedia.org/wiki/Homoiconicity), [dynamic](https://en.wikipedia.org/wiki/Dynamic_programming_language), and [multi-paradigm](https://en.wikipedia.org/wiki/Programming_paradigm) [general-purpose](https://en.wikipedia.org/wiki/General-purpose_programming_language) [computer](https://en.wikipedia.org/wiki/Computer) [programming](https://en.wikipedia.org/wiki/Computer_programming) [language](https://en.wikipedia.org/wiki/Programming_language) with a [functional core](https://en.wikipedia.org/wiki/Functional_programming). The author's [implementation](https://en.wikipedia.org/wiki/Programming_language_implementation) of MANOOL is made for [native-code](https://en.wikipedia.org/wiki/Native_code) [run-time](https://en.wikipedia.org/wiki/Run_time_(program_lifecycle_phase)) [environments](https://en.wikipedia.org/wiki/Runtime_environment), is written in _idiomatic_ [C⁠++11](https://en.wikipedia.org/wiki/C%2B%2B11) (with [GCC-specific](https://en.wikipedia.org/wiki/GNU_Compiler_Collection) extensions), and currently runs under several [Unix-like](https://en.wikipedia.org/wiki/Unix-like) [operating systems](https://en.wikipedia.org/wiki/Operating_system) (OSes) on a number of [CPU](https://en.wikipedia.org/wiki/Central_processing_unit) [instruction-set architectures](https://en.wikipedia.org/wiki/Instruction_set_architecture) (ISAs). The implementation is a [free and open-source](https://en.wikipedia.org/wiki/Free_and_open-source_software) (FOSS) [software](https://en.wikipedia.org/wiki/Software) [development](https://en.wikipedia.org/wiki/Software_development) [tool](https://en.wikipedia.org/wiki/Development_tool) published under the version 3 of the [GNU](https://en.wikipedia.org/wiki/GNU_Project) [General Public License](https://en.wikipedia.org/wiki/GNU_General_Public_License) (GPLv3).

## Purpose

MANOOL is characterized as a _general-purpose_ language because it is _not_ specific to a particular [problem domain](https://en.wikipedia.org/wiki/Problem_domain), and it is instead broadly applicable across several problem domains. However, it is meant to compare and compete directly with such programming languages as [Python](https://en.wikipedia.org/wiki/Python_(programming_language)), [PHP](https://en.wikipedia.org/wiki/PHP), [Ruby](https://en.wikipedia.org/wiki/Ruby_(programming_language)), [Perl](https://en.wikipedia.org/wiki/Perl), and [Tcl](https://en.wikipedia.org/wiki/Tcl) (i.e., so-called [scripting languages](https://en.wikipedia.org/wiki/Scripting_language)), or even [Scheme](https://en.wikipedia.org/wiki/Scheme_(programming_language)) and [Common Lisp](https://en.wikipedia.org/wiki/Common_Lisp), which somehow dooms its purpose.

In overall, MANOOL is a practical language: it is conceived as a tool useful in the professional field of programming rather than as a [proof of concept](https://en.wikipedia.org/wiki/Proof_of_concept) for any new programming techniques or mechanisms, although incidentally its [syntax](https://en.wikipedia.org/wiki/Syntax_(programming_languages)) and [semantics](https://en.wikipedia.org/wiki/Semantics_(computer_science)) do have a combination of unusual features.

## Motivation

The project MANOOL emerged out of mere programming language enthusiasm and frustration with existing languages but is based on ideas and experience its author acquired throughout more than 25 years. Its design and implementation is the result of about 3.5 years of almost full-time work.

## Name

The name &ldquo;MANOOL&rdquo; is a [recursive acronym](https://en.wikipedia.org/wiki/Recursive_acronym) that stands for &ldquo;MAnool is Not an [Object-Oriented Language](https://en.wikipedia.org/wiki/Object-oriented_language)!&rdquo;; it is just a [pun](https://en.wikipedia.org/wiki/Pun) on the renowned marketing hype of the past.

## Examples

The following [&ldquo;Hello, world!&rdquo; program](https://en.wikipedia.org/wiki/%22Hello,_World!%22_program) provides a basic idea of what [programs](https://en.wikipedia.org/wiki/Computer_program) in MANOOL may look like:
~~~text
{{extern "manool.org.18/std/0.2/all"} in WriteLine[Out; "Hello, world!"]}
~~~

And the following MANOOL [expression](https://en.wikipedia.org/wiki/Expression_(computer_science)) evaluates to a ([recursive](https://en.wikipedia.org/wiki/Recursion_(computer_science))) MANOOL [procedure](https://en.wikipedia.org/wiki/Procedure_(computer_science)) (a function in more conventional terminology) used to calculate the [factorial](https://en.wikipedia.org/wiki/Factorial) of an [integral](https://en.wikipedia.org/wiki/Integer) [argument](https://en.wikipedia.org/wiki/Argument_(computer_programming)):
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

It is worth to observe that while [source code](https://en.wikipedia.org/wiki/Source_code) in MANOOL may look at first sight unfamiliar or even awkward, there are really good reasons behind it since the syntax of MANOOL is a result of many design compromises. However, as in the case of [Smalltalk](https://en.wikipedia.org/wiki/Smalltalk), the syntax of MANOOL is actually so simple that it could be &ldquo;described on a postcard&rdquo;.

## Goals

MANOOL has _explicitly_ stated design goals (ordered according to priority), which are
1. [implementation simplicity](https://en.wikipedia.org/wiki/Worse_is_better) (which is the sole most important consideration in the design);
2. [expressive power](https://en.wikipedia.org/wiki/Expressive_power_(computer_science)) (in practical sense), [usability](https://en.wikipedia.org/wiki/Usability), and general utility (value for consumers); attention to syntax and semantics details;
3. [correctness](https://en.wikipedia.org/wiki/Correctness_(computer_science)), [security](https://en.wikipedia.org/wiki/Secure_coding), and overall [quality](https://en.wikipedia.org/wiki/Software_quality) of implementation; [run-time reliability](https://en.wikipedia.org/wiki/Reliability_engineering);
4. [run-time performance](https://en.wikipedia.org/wiki/Benchmark_(computing)) and [scalability](https://en.wikipedia.org/wiki/Scalability); and
5. consistency, completeness, [orthogonality](https://en.wikipedia.org/wiki/Orthogonality_(programming)) of features and language [elegance](https://en.wikipedia.org/wiki/Elegance); [conceptual economy](https://en.wikipedia.org/wiki/Occam%27s_razor) and purity.

The project MANOOL strives to satisfy _all_ of the above goals (in that order) and do it _better_ than existing alternatives would do!

Note that quality of [diagnostics](https://en.wikipedia.org/wiki/Diagnostics) and [coding defect](https://en.wikipedia.org/wiki/Software_defect) prevention were deliberately left, however, among low-priority goals.

## Results

### Implementation Simplicity
The MANOOL [translator](https://en.wikipedia.org/wiki/Translator_(computing)) fits in less than 10 K [lines of code](https://en.wikipedia.org/wiki/Source_lines_of_code) (KLOC) in C++11 plus less than 500 LOC in MANOOL, which covers the core language as well as the [standard](https://en.wikipedia.org/wiki/Standard_library) [library](https://en.wikipedia.org/wiki/Library_(computing)).

### Expressive Power
MANOOL is directly suitable for accurately expressing [algorithms](https://en.wikipedia.org/wiki/Algorithm) (_up to_ [asymptotic computational complexity](https://en.wikipedia.org/wiki/Asymptotic_computational_complexity)) as complex as those that one might find in [computer-science](https://en.wikipedia.org/wiki/Computer_science) (CS) papers where mostly some form of [high-level](https://en.wikipedia.org/wiki/High-level_programming_language) [pseudocode](https://en.wikipedia.org/wiki/Pseudocode) is encountered.

### Run-Time Performance
According to simple synthetic [benchmarks](https://en.wikipedia.org/wiki/Benchmark_(computing)), the MANOOL implementation executes programs notably faster than some competitors and slightly faster or on a par with other competitors.

### Run-Time Reliability
When needed, MANOOL programs can be instructed to recover even from [dynamic memory](https://en.wikipedia.org/wiki/Dynamic_memory) (heap and stack) exhaustion.

### Other Features
* very compact (or even [minimalist](https://en.wikipedia.org/wiki/Minimalism_(computing))) core language (up to a point where a [meta-circular specification](https://en.wikipedia.org/wiki/Meta-circular_evaluator) might be appropriate)
* convenient standard library (but completely _optional_ to use)
* computational primitives based on [Church's](https://en.wikipedia.org/wiki/Alonzo_Church) [&lambda;-calculus](https://en.wikipedia.org/wiki/Lambda_calculus) (in the spirit of [Landin's](https://en.wikipedia.org/wiki/Peter_Landin) [ISWIM](https://en.wikipedia.org/wiki/ISWIM) prototype language/[ML](https://en.wikipedia.org/wiki/ML_(programming_language))-like languages)
* [name bindings](https://en.wikipedia.org/wiki/Name_binding) with [static (lexical) scope](https://en.wikipedia.org/wiki/Static_scope)
* _explicit_ [variable capture](https://en.wikipedia.org/wiki/Closure_(computer_programming)) and classification of name bindings into [compile-](https://en.wikipedia.org/wiki/Compile_time) and run-time
* mainly [eager (strict) evaluation strategy](https://en.wikipedia.org/wiki/Eager_evaluation) (from the perspective of &lambda;-calculus) with possible [side effects](https://en.wikipedia.org/wiki/Side_effect_(computer_science))
* [compile-time evaluation](https://en.wikipedia.org/wiki/General_constant_expressions)
* [metaprogramming](https://en.wikipedia.org/wiki/Metaprogramming): [Lisp](https://en.wikipedia.org/wiki/Lisp_(programming_language))-like [syntactic macros](https://en.wikipedia.org/wiki/Macro_(computer_science)) with optional [macro hygiene](https://en.wikipedia.org/wiki/Hygienic_macro)
* (optionally) [self-modifying code](https://en.wikipedia.org/wiki/Self-modifying_code)
* [block-structured](https://en.wikipedia.org/wiki/Block_(programming)) and [expression-oriented](https://en.wikipedia.org/wiki/Expression-oriented_programming_language) (from the perspective of [procedural](https://en.wikipedia.org/wiki/Procedural_programming) [imperative programming](https://en.wikipedia.org/wiki/Imperative_programming))
* [dynamic](https://en.wikipedia.org/wiki/Latent_typing) (latent) but [strong](https://en.wikipedia.org/wiki/Strong_typing) [data typing](https://en.wikipedia.org/wiki/Data_type) [discipline](https://en.wikipedia.org/wiki/Type_system)
* [ad hoc](https://en.wikipedia.org/wiki/Ad_hoc_polymorphism) [polymorphism](https://en.wikipedia.org/wiki/Polymorphism_(computer_science)): run-time [function](https://en.wikipedia.org/wiki/Function_overloading)/[operator](https://en.wikipedia.org/wiki/Operator_overloading) overload resolution (via [dynamic single-dispatch](https://en.wikipedia.org/wiki/Dynamic_dispatch))
* _observably_ (modulo timings) [non-referential](https://en.wikipedia.org/wiki/Reference_(computer_science)) (by-value) data model encouraging (but not requiring) to use (observably) [immutable](https://en.wikipedia.org/wiki/Immutable_object) [objects](https://en.wikipedia.org/wiki/Object_(computer_science)) using [automatic reference counting](https://en.wikipedia.org/wiki/Reference_counting) (ARC) and [transparent copy-on-write](https://en.wikipedia.org/wiki/Copy-on-write) (COW) implementation techniques
* [move semantics](https://en.wikipedia.org/wiki/C%2B%2B11) and [syntactic sugar](https://en.wikipedia.org/wiki/Syntactic_sugar) that _emulates_ [in-place](https://en.wikipedia.org/wiki/Persistent_data_structure) partial [updates](https://en.wikipedia.org/wiki/Assignment_(computer_science))
* [very high-level](https://en.wikipedia.org/wiki/Very_high-level_programming_language) [composite](https://en.wikipedia.org/wiki/Composite_data_type) [abstract data types](https://en.wikipedia.org/wiki/Abstract_data_type) (ADTs): [set-theoretic operations](https://en.wikipedia.org/wiki/Set_theoretic_programming) and [comprehensions](https://en.wikipedia.org/wiki/List_comprehension) inspired by the [math notation](https://en.wikipedia.org/wiki/Set-builder_notation) and [SETL](https://en.wikipedia.org/wiki/SETL)
* values of _any_ types (as long as the former are [totally ordered](https://en.wikipedia.org/wiki/Total_order)) can be used as set elements and map keys
* [modular programming](https://en.wikipedia.org/wiki/Modular_programming): [namespaces](https://en.wikipedia.org/wiki/Namespace), name binding visibility control, multiple [source files](https://en.wikipedia.org/wiki/Source_file)
* user-defined abstract data types: [data encapsulation](https://en.wikipedia.org/wiki/Encapsulation_(computer_programming)) (with visibility control)
* [exception handling](https://en.wikipedia.org/wiki/Exception_handling) (with stack unwinding)
* [decimal](https://en.wikipedia.org/wiki/Decimal_floating_point) [floating-point arithmetic](https://en.wikipedia.org/wiki/Floating-point_arithmetic) ([out-of-the-box](https://en.wikipedia.org/wiki/Out_of_the_box_(feature)))
* [multithreading-aware](https://en.wikipedia.org/wiki/Thread_(computing)) implementation, free from [global interpreter lock](https://en.wikipedia.org/wiki/Global_interpreter_lock) (GIL)
* simple [plug-in](https://en.wikipedia.org/wiki/Plug-in_(computing)) [application programming interface](https://en.wikipedia.org/wiki/Application_programming_interface) (API)

## Influences

The following programming languages have driven major inspiration for MANOOL (in alphabetical order):
* [Ada](https://en.wikipedia.org/wiki/Ada_(programming_language)), [APL](https://en.wikipedia.org/wiki/APL_(programming_language))
* [C++](https://en.wikipedia.org/wiki/C%2B%2B), [Clojure](https://en.wikipedia.org/wiki/Clojure), [CLU](https://en.wikipedia.org/wiki/CLU_(programming_language)), [Common Lisp](https://en.wikipedia.org/wiki/Common_Lisp)
* [Forth](https://en.wikipedia.org/wiki/Forth_(programming_language))
* [Haskell](https://en.wikipedia.org/wiki/Haskell_(programming_language))
* [ISWIM](https://en.wikipedia.org/wiki/ISWIM)
* [Kernel](https://en.wikipedia.org/wiki/Kernel_(programming_language)) (<http://klisp.org>)
* [Modula-2](https://en.wikipedia.org/wiki/Modula-2)
* [Oberon](https://en.wikipedia.org/wiki/Oberon_(programming_language))
* [Pascal](https://en.wikipedia.org/wiki/Pascal_(programming_language)), [Perl](https://en.wikipedia.org/wiki/Perl), [Python](https://en.wikipedia.org/wiki/Python_(programming_language))
* [Scheme](https://en.wikipedia.org/wiki/Scheme_(programming_language)), [Self](https://en.wikipedia.org/wiki/Self_(programming_language)), [SETL2](https://en.wikipedia.org/wiki/SETL), [Smalltalk](https://en.wikipedia.org/wiki/Smalltalk), [Standard ML](https://en.wikipedia.org/wiki/Standard_ML)
* [Tcl](https://en.wikipedia.org/wiki/Tcl)

And the following programming languages are noteworthy anti-influences:
* [C#](https://en.wikipedia.org/wiki/C_Sharp_(programming_language)), [Java](https://en.wikipedia.org/wiki/Java_(programming_language)), [JavaScript](https://en.wikipedia.org/wiki/JavaScript), [PHP](https://en.wikipedia.org/wiki/PHP)

-----

See Also
========

[**[[Examples|Examples 01]]**]&mdash;tutorial

**[Online Evaluator](http://manool.org/eval.html)**&mdash;to execute short programs in MANOOL and examine results without actually installing or compiling anything yourself

**[Source Code Repository](https://github.com/rusini/manool)**&mdash;browse, download, or clone

**[Beta Releases](https://github.com/rusini/manool/releases)**&mdash;to download pre-compiled binaries

**<http://manool.org>**&mdash;official domain (currently redirects to this wiki)

**<info@manool.org>**&mdash;contact email address
