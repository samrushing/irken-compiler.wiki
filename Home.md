# The Irken Language

Irken is a simplified, statically-typed dialect of Scheme. It uses an ML-like type system supporting parametric polymorphism (i.e., "let polymorphism"), algebraic datatypes, and row types (structural types). With type inference and a pattern-matching syntax, it could be considered ML with a lisp/scheme syntax.

Through these mechanisms, Irken attempts to provide the brevity of dynamic typed languages like Python, Ruby, and Clojure; while also offering the compile time checking, performance, and type-documentation of static typed languages like Haskell, Java, C#, C++, and Google Go.

The compiler and libraries are distributed under a simplified BSD License.

### Features

* Strongly Static Typed, with Global Type Inference
* Garbage Collected, currently with a [Cheney two-space copying collector](https://en.wikipedia.org/wiki/Cheney%27s_algorithm)
* Parametric types (Generics) and Row Polymorphism (Structural Typing), see [[Datatypes]]
* First Class [Continuations](https://en.wikipedia.org/wiki/Continuation), enabling many features, including very lightweight concurrency
* Exceptions, [built from Continuations](https://github.com/samrushing/irken-compiler/blob/master/lib/core.scm#L430)

### Syntax

Irken's syntax is nearly identical to Scheme's. The main differences are:

* postfix array-indexing (e.g., `(+ x[i] y[i]))`
* record literals and field access, e.g. `{field0=10 field1="foo" field2="bar"}`, `a.field1`
* colon (`:`) is a reserved character, it identifies constructors.
* pattern-matching expressions and function definitions, which use `->` 

[A few other discrepancies will remain undocumented in the hope that they will someday be fixed]

### Tradeoffs

* Lists are monomorphic, all elements must be of the same type
* No function overloading, multi-methods, or type-classes. Each function has a single type signature. Though it is possible to make polymorphic interfaces using records.  
* No unified base type, though [[Pattern matching]] provides unified equality testing.
* No dynamic or runtime casting. It's not possible for a function to take anytype.
* Like C, there is no runtime reflection information. Though information can be built and saved by macros.
* Currently no REPL loop. All programs are compiled. 

