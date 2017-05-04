# The Irken Language

Irken is a simplified, statically-typed dialect of Scheme. It uses an ML-like type system supporting parametric polymorphism (i.e., "let polymorphism") and algebraic datatypes. With type inference and a pattern-matching syntax, it could be considered ML with a lisp/scheme syntax.

### Syntax

### Irken's syntax is nearly identical to Scheme's. The main differences are:

* postfix array-indexing (e.g., "(+ x[i] y[i]))"
* record literals (e.g., {field0=10 field1="foo" field2="bar"}).
* colon (":") is a reserved character (it identifies constructors).
* pattern-matching expressions (which use "->") and function definitions.

[A few other discrepancies will remain undocumented in the hope that they will someday be fixed]