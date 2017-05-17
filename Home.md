# The Irken Language

Irken is a simplified, statically-typed dialect of Scheme. It uses an ML-like type system supporting parametric polymorphism (i.e., "let polymorphism"), algebraic datatypes, and row polymorphism (a form of structural types). With type inference and a pattern-matching syntax, it could be considered ML with a lisp/scheme syntax. For the motivation behind Irken, see [[History]].

If you prefer to jump right to the action, skip to the [[Simple Code Examples]]

We think Irken is cool because:

* **type-declarations are not required** -- like in Python, Ruby, Javascript, Clojure
* **type errors are reported at compile time**  -- like in Haskell, Java, C#, C++
* **objects are compatible because of their structure** -- like OCaml, Google Go
* **null values are not allowed** -- like in Haskell, ML, OCaml, Rust
* it has **exhaustive pattern matching** -- like Haskell, ML, OCaml, Rust
* it uses **heap allocated stack frames** -- like Scheme, Google Go, Stackless Python

The compiler and libraries are distributed under a simplified BSD License.

### Features

* Strongly Static Typed, with Global Type Inference
* Garbage Collected, currently with a [Cheney two-space copying collector](https://en.wikipedia.org/wiki/Cheney%27s_algorithm)
* Parametric types (Generics) and Row Polymorphism (Structural Typing), see [[Datatypes]]
* First Class [Continuations](https://en.wikipedia.org/wiki/Continuation), enabling many features, including very lightweight concurrency
* [[Exceptions]]
* No NULL pointer exceptions, see [[Type Recursion and null]]



### Syntax

Irken's syntax is nearly identical to Scheme's. The main differences are:

* postfix array-indexing (e.g., `(+ x[i] y[i]))`
* record literals and field access, e.g. `{field0=10 field1="foo" field2="bar"}`, `a.field1`
* colon (`:`) is a reserved character, it identifies variant constructors.
* pattern-matching expressions and function definitions, which use `->` 
* optional type declarations are valid on functions 

[A few other discrepancies will remain undocumented in the hope that they will someday be fixed]

### Restrictions

* Lists are monomorphic, all elements must be of the same type
* No function overloading or multi-methods. Each function has a single type signature. 
* No runtime dynamic casting. It's not possible for a function to take any type.
* No unified type system. Immediate types such as number, char, and string are not objects.
* (Currently) No runtime reflection information. Information can be built and saved by macros.
* (Currently) No REPL loop. All programs are compiled. 


Next: [[Simple Code Examples]]

***

#### References

* [Scheme on Wikipedia](https://en.wikipedia.org/wiki/Scheme_(programming_language))
* [R6RS - Revised 6 Report on the Algorithmic Language Scheme](http://www.r6rs.org/)
* [Racket PLAI Typed](https://www.eecs.northwestern.edu/~robby/courses/321-2011-winter/plai-typed/) - another type-inference based scheme variant
* [Shenlanguage](http://www.shenlanguage.org/) - an explicitly typed scheme variant

